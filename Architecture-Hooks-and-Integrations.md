# Part 4: Architecture, hooks, and integrations

```mermaid
graph TD
    gptel --> macher
    macher --> macher-agent

    subgraph world [World]
        direction LR
        block
        emacs-buffer[buffer]
    end

    subgraph macher-context [Macher Context]
        files
        buffer
        media
    end

    subgraph elisp-sandbox [Elisp Sandbox]
        direction LR
        evaluator[safe evaluator]
        primitives[programmatic tool calling]
    end

    gptel --> |gated| world
    macher --> files
    macher-context --> |diff/ediff/vdiff mode| world
    macher-agent --> buffer
    macher-agent --> media
    macher-context -->|macher-agent<br /> continuations and tools| macher-context 
    macher-agent --> |sandboxed execution| elisp-sandbox
```

## Translating Claude Code commands to Macher

### Problem statement
Terminal-based artificial intelligence coding assistants such as Claude Code rely on slash commands (such as `/compact`, `/plan`, `/init`, `/btw`, `/rewind`, `/goal`, and `/statusline`) to manage conversation context, trigger specialised workflows, inject thoughts mid-session, revert changes, and display status information. In an Emacs-native environment powered by `gptel`, `macher`, and `macher-agent`, these interaction patterns are translated into idiomatic Emacs Lisp functions, interactive commands (`M-x`), mode hooks, user interface header-line features, or modular skills.

### Command mapping matrix

| Claude Code command | gptel, Macher, and macher-agent implementation |
| --- | --- |
| `/compact` | [macher-agent-skills](https://github.com/elij/macher-agent-skills) |
| `/plan` | [macher-agent-skills](https://github.com/elij/macher-agent-skills) |
| `/init` | [macher-agent-skills](https://github.com/elij/macher-agent-skills) |
| `/btw` | `M-x macher-agent-inject-thought` |
| `/rewind` | `M-x gptel-org-branching-context`, `M-x macher-agent-branch-chat`, `M-x diff-apply-hunk` (to already applied hunk) |
| `/goal` | [macher-agent-skills](https://github.com/elij/macher-agent-skills) |
| `/statusline` | gptel UI header-line |

### Explanation of key mappings

- **Skill-based workflows (`/compact`, `/plan`, `/init`, `/goal`)**:
  In Claude Code, slash commands execute built-in command-line routines. In `macher-agent`, these capabilities are structured as modular skill definitions inside the `macher-agent-skills` repository. Agents inspect or dynamically load skill packages containing system prompts, tool rules, and workflow guidelines to perform these operations natively without requiring dedicated slash-command parsers.

- **Mid-flight thought injection (`/btw`)**:
  The `/btw` command allows users to submit supplementary context or guidance without interrupting an active agent execution loop. In Macher, this functionality is provided by `M-x macher-agent-inject-thought`. Invoking this interactive command prompts the user for input and queues it within a pending thought buffer through `macher-agent-add-pending-instruction`. When the agent completes its current tool execution, the queued thought is prepended to the next prompt turn through `macher-agent-pipe--drain-thought-queue`, steering agent behaviour dynamically.

- **Context rewind and state reversion (`/rewind`)**:
  Reverting conversation history or file modifications maps to three distinct Emacs mechanisms. Conversation history branching is handled through `M-x gptel-org-branching-context` or `M-x macher-agent-branch-chat`, creating parallel conversation trees without overwriting prior turns. For reversing workspace file edits, `M-x diff-apply-hunk` can be executed on reverse diff hunks to revert individual changes staged in the Virtual File System or written to disk.

- **Status line display (`/statusline`)**:
  Terminal status bars displaying model configuration, token consumption, and background execution state map directly to the `gptel` user interface header-line. The header-line renders real-time updates regarding active models, subagent status, and processing state at the top of the interaction window.

## Package installation and buffer initialisation

### Problem statement
Operating autonomous agent harnesses across diverse Emacs buffers requires explicit separation between global framework hooks and buffer-local execution state. Relying on implicit global activation can introduce side effects in standard text buffers or fail to isolate tool scope across distinct workspaces.

### Global installation and buffer-local minor mode
The standard setup pattern for `macher-agent` separates global framework registration from buffer-local session management:

1. **Global installation (`macher-agent-install`)**:
   Invoking `(macher-agent-install)` installs global advices on `gptel` finite-state machine transitions, wraps `macher` tools with persistent agent execution contexts, installs default pipeline steps for context resolution, sandboxing, memory, and transmission, and registers workspace lifecycle functions.

2. **Buffer-local activation (`macher-agent-mode`)**:
   Activating `macher-agent-mode` buffer-locally initialises the workspace state, registers prompt transformation functions (`macher-agent-sync-prompt-transformer` and `macher-agent--transform-inject-context`), and binds tool scoping hooks (`macher-agent--enforce-tool-scope`).

```elisp
(use-package macher-agent
  :after (gptel macher)
  :hook (gptel-mode . macher-agent-mode)
  :config
  (macher-agent-install))
```

Attaching `macher-agent-mode` to `gptel-mode-hook` ensures that every interactive `gptel` conversation buffer is automatically configured for agent session management upon activation.

## Plug-in model and pipeline registry

### Pipeline registry architecture
The `macher-agent` framework provides an extensible pipeline registry mechanism. Pipeline steps are functions stored in `macher-agent-pipeline-registry` and executed sequentially in ascending order of integer priority (lower values execute first).

The core pipelines include:
- `context-resolution`: Resolves the active workspace context polymorphically from inputs, buffers, payloads, state machines, or workspace directories.
- `preset-composition`: Aggregates skill definitions, allowed tools, model parameters, and programmatic tool calling primitives into unified payloads.
- `transmission`: Prepares model parameters, compiles prompt directives, manages dynamic context or memory injection, and prepares network requests for `gptel-send`.
- `artifact-compose`: Assembles completed task artefacts with Virtual File System diffs upon subagent submission.
- `payload-merge`: Merges subagent Virtual File System diffs into the parent orchestrator context.

### Registering and unregistering pipeline steps

Custom extensions register pipeline steps using `macher-agent-register-pipeline-step` and remove them using `macher-agent-unregister-pipeline-step`:

```elisp
;; Register a custom transmission step at priority 75
(defun my-custom-prompt-guard (state orig-buf presets skills redirect)
  "Enforce project safety constraints in system directives."
  (push "MANDATORY: Verify all unit tests compile before committing edits."
        (macher-agent-transmission-state-directives state))
  state)

(macher-agent-register-pipeline-step
 'transmission
 #'my-custom-prompt-guard
 75)

;; Unregister the custom step if needed
(macher-agent-unregister-pipeline-step
 'transmission
 #'my-custom-prompt-guard)
```

## Instrumenting the tool lifecycle hooks

### Problem statement
Autonomous agent tools execute within complex file, buffer, and process environments. Without structured hooks into the execution lifecycle, monitoring tool activity, auditing permissions, capturing execution failures, or triggering side effects requires modifying core execution functions. Tool lifecycle hooks provide event-driven interception points across pre-execution validation, interactive permission approval, post-execution success handling, and post-execution error recovery.

### Lifecycle hook mapping matrix

| Event type | gptel integration | Macher Virtual File System concept | Macher agent tool hook |
| --- | --- | --- | --- |
| **`SessionStart`** | `gptel-mode-hook` | `macher-init-session-hook` | N/A (Handled at workspace initialisation) |
| **`UserPromptSubmit`** | `gptel-pre-response-functions` | `macher-before-send-hook` | N/A (Handled at request dispatch) |
| **`PreToolUse`** | Intercept through tool wrapper | `macher-pre-execute-tool-hook` | **`macher-agent-pre-tool-use-hook`** |
| **`PermissionRequest`** | Interactive custom wrappers | `macher-diff-review-hook` | **`macher-agent-permission-request-hook`** |
| **`PostToolUse`** | Callback return structure | `macher-post-execute-tool-hook` | **`macher-agent-post-tool-use-hook`** |
| **`PostToolUseFailure`** | Callback error handling | `macher-error-recovery-hook` | **`macher-agent-post-tool-use-failure-hook`** |
| **`Stop` / `SubagentStop`** | `gptel-post-response-functions` | `macher-post-response-hook` | **`macher-agent-task-flush-hook`** |

### Lifecycle hook implementation examples

The following Emacs Lisp code examples demonstrate how to instrument tool execution using `macher-agent-permission-request-hook` and `macher-agent-post-tool-use-hook`.

#### Interactive permission approval hook

The `macher-agent-permission-request-hook` runs before a tool is executed. Hook functions receive the tool symbol (`TOOL-NAME`) and argument property list (`PAYLOAD`). Returning `nil` aborts execution and reports a permission failure, whereas returning a non-nil value allows execution to proceed:

```elisp
(defun my-macher-permission-gate-hook (tool-name payload)
  "Prompt user for confirmation when executing sensitive workspace tools.
TOOL-NAME is the symbol of the tool being executed.
PAYLOAD is a plist containing the arguments passed to the tool.
Returns non-nil to permit execution, or nil to deny."
  (if (memq tool-name '(delete_file_in_workspace write_file_in_workspace))
      (let ((path (plist-get payload :path)))
        (y-or-n-p (format "Allow agent to execute '%s' on file '%s'? "
                          tool-name path)))
    t))

(add-hook 'macher-agent-permission-request-hook #'my-macher-permission-gate-hook)
```

#### Post-execution audit logging hook

The `macher-agent-post-tool-use-hook` runs after a tool executes successfully. Hook functions receive the tool symbol (`TOOL-NAME`), argument property list (`PAYLOAD`), and the tool output string (`OUTPUT`):

```elisp
(defun my-macher-audit-log-hook (tool-name payload output)
  "Log successful tool executions to a dedicated audit buffer.
TOOL-NAME is the symbol of the executed tool.
PAYLOAD is a plist of tool arguments.
OUTPUT is the result string returned by the tool."
  (let ((audit-buf (get-buffer-create "*macher-audit-log*")))
    (with-current-buffer audit-buf
      (goto-char (point-max))
      (insert (format "[%s] TOOL: %s | ARGS: %s | RESULT LENGTH: %d chars\n"
                      (format-time-string "%Y-%m-%d %H:%M:%S")
                      tool-name
                      payload
                      (length output))))))

(add-hook 'macher-agent-post-tool-use-hook #'my-macher-audit-log-hook)
```

## Point-to-point Agent-to-Agent architecture

### Direct callback routing
Communication between subagents, specialist bots, and orchestrators uses direct point-to-point Agent-to-Agent (A2A) callback bindings through `macher-agent-a2a-dispatch`.

When a subagent or task is dispatched, a lexical callback closure is registered directly in `macher-agent--pending-callbacks`. When an agent completes a task by invoking `submit_task_result`, the completion payload routes directly to the registered callback. Virtual File System resource locks use `wait_for_vfs_semaphore`, which registers closure callbacks in `macher-agent--pending-callbacks` and invokes `macher-agent--vfs-a2a-callback` with an `ACQUIRE_LOCK` payload. Locks are tracked in `macher-agent--vfs-lock-table` and executed directly.

### Resident specialist bot coordination
Persistent specialist bots run in named resident buffers. When a resident bot completes its current processing cycle, it suspends execution by calling `wait_for_message`, which registers its buffer name in `macher-agent--pending-callbacks`. Other agents dispatch instructions to the bot using `send_message`. The A2A pipeline step `macher-agent-a2a-pipe--route-instructions` detects the waiting callback, wakes the suspended bot with the message payload, and executes the turn without tearing down or reaping the specialist buffer.

### Hidden directives pipeline
Subagent initialisation and payload construction are handled by a chained reducer pipeline (`macher-agent-a2a-pipeline-functions`). Hidden directives are managed dynamically through a generic directive accumulator:
- `macher-agent-sandbox-append-ptc-directive`: Appends Programmatic Tool Calling (PTC) prompt hints to `:hidden-directives` when PTC primitives are active.
- `macher-agent-pipe--append-boot-directive`: Injects boot directives into `:hidden-directives` on initial requests.
- `macher-agent-pipe--compile-directives`: Accumulates all directive strings in the transmission state, joins them with double newlines (`\n\n`), and appends them to the compiled prompt.

Task submission instructions ("CRITICAL DIRECTIVE: You MUST use the `submit_task_result` tool...") are embedded directly in the tool description of `submit_task_result.el` rather than being hardcoded in the pipeline code.

### First-request boot directives
Skills defined in `SKILL.md` files can declare a `boot-directive` property in their frontmatter header. During skill initialisation through `macher-agent-initialize-skills`, the `boot-directive` is extracted and persisted into `gptel--known-presets`. When a preset is applied to a subagent buffer, `boot-directive` is stored in the buffer-local variable `macher-agent--boot-directive`.

During transmission payload compilation, `macher-agent-pipe--append-boot-directive` inspects the target buffer to determine if the request is initial by checking whether any text property with key `gptel` and value `response` exists (using `(text-property-any (point-min) (point-max) 'gptel 'response)`). If absent, the boot directive is injected for that initial request only, preventing duplicate boot prompt overhead on subsequent turns.

## Safe handlers for hallucinated tool calls

### Problem statement
Language models occasionally generate tool call responses referencing non-existent, hallucinated, or unrecognised tool names (for example, generating a tool call for `search_web` when only `search_in_workspace` is registered). Unhandled hallucinated tool calls cause execution handlers to fail with type errors or nil dereferences when attempting to access tool properties.

### Phantom tool injection advice
To ensure resilience against hallucinated tool calls, advice wrappers intercept tool execution:
1. `gptel--handle-pre-tool`: Advised by `macher-agent--patch-hallucinated-tool-calls`. Intercepts incoming tool use calls in the active request state machine info property list. If a tool name is not found in the authorised `:tools` list, a phantom `gptel-tool` structure is dynamically constructed and prepended to `:tools`.
2. `gptel--handle-tool-use`: Advised by `macher-agent--patch-hallucinated-tool-calls`. When the state machine executes tool calls, any phantom tool structure returns a safe error string (for example, `"Error: Tool 'hallucinated_name' is not available."`) back to the model without crashing the execution loop.
3. `gptel--display-tool-results`: Advised by `macher-agent--patch-display-tool-results`. Inspects tool results lists prior to buffer rendering. If any entry contains an unrecognised tool specification, it matches the call against state machine `:tool-use` records and injects a phantom tool structure, guaranteeing that buffer rendering completes safely.

## Tool call caching and context pruning

### Problem statement
Long-running agent sessions frequently suffer from context rot and excessive token expenditure caused by repeated identical tool calls and context growth. In `macher-agent`, context inflation is mitigated at two levels: duplicate tool call deduplication and overall context size limits. Configuring these thresholds prevents redundant payload generation, saves tokens, and ensures prompt size stays strictly within model context windows.

### Context management settings

| Custom variable | Default value | Purpose |
| --- | --- | --- |
| **`macher-agent-max-duplicate-tools`** | `2` | Maximum number of identical tool invocations retained in conversation history before pruning duplicate outputs. |
| **`macher-agent-max-context-chars`** | `'((nil . 2000000))` | Association list mapping model symbols (or `nil` fallback) to integer character limits for context history. |

### Explanation of pruning mechanisms

#### Tool call deduplication (`macher-agent-max-duplicate-tools`)
When an agent loops through repetitive tasks, historical turns often accumulate identical tool executions with identical argument payloads. Setting `macher-agent-max-duplicate-tools` caps how many repeated tool outputs are preserved in the `gptel` message history. Once the threshold is reached, older identical tool call pairs are pruned or snipped, retaining only the most recent execution results needed for task completion. These filters operate exclusively on the sent payload and not the active buffer.

#### Context character clipping (`macher-agent-max-context-chars`)

To protect against context overflow crashes when reading large files or running high-output shell commands, `macher-agent-max-context-chars` establishes model-specific character limits. The variable is structured as an association list mapping model symbols (or `nil` as a fallback) to integer character limits.

The resolution helper `macher-agent--get-max-context-chars` determines the applicable character limit for the current model by inspecting `gptel-model`, resolving backend model aliases through `macher-agent-resolve-backend-and-model`, and looking up the matching entry in `macher-agent-max-context-chars`. If no explicit model entry matches, it falls back to the `nil` key value. Prior to network transmission, `macher-agent-memory-pipe--truncate-buffer` uses this resolved limit to truncate older intermediate tool outputs safely at turn boundaries.

### Configuration example

You can customise these parameters globally in your Emacs configuration or on a per-workspace basis:

```elisp
(setq macher-agent-max-duplicate-tools 2)
(setq macher-agent-max-context-chars
      '((gpt-4o . 500000)
        (claude-3-5-sonnet . 1000000)
        (nil . 2000000)))
```

## Evaluations

Evaluations can be run interactively in a buffer, or headlessly in pipelines using Emacs batch mode (`emacs --batch`).

### Language model as a judge (metric evaluators)

Using a language model to score the output of another model based on an evaluation rubric:

```elisp
(defun macher-evals-run-metric-evaluator (dataset rubric)
  "Run language model as a judge metric across a dataset in parallel."
  (let ((tasks (cl-loop for item in dataset
                        for idx from 1
                        collect `(:buffer_name ,(format "*eval-worker-%d*" idx)
                                  :instructions ,(format "Score this output out of 10 based on the rubric. 
                                                          Rubric: %s
                                                          Output: %s
                                                          Reply ONLY with the integer score." 
                                                         rubric (plist-get item :output))
                                  :presets ("eval-judge") ; A SKILL.md defining the judge persona
                                  :suppress_patch t))))
    
    (macher-agent-execute-parallel tasks
      (lambda (scores)
        (let* ((int-scores (mapcar (lambda (s)
                                     (string-to-number (plist-get s :data)))
                                   scores))
               (avg (/ (apply #'+ int-scores) (float (length int-scores)))))
          (message "Evaluation Run Complete! Average Score: %.2f / 10" avg)
          avg)))))

;; Example usage:
(macher-evals-run-metric-evaluator 
 '((:output "The server crashed because of a null pointer.")
   (:output "I do not know why it crashed."))
 "Must be technically accurate, concise, and helpful.")
```
