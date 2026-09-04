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
| `/rewind` | `gptel-org-branching-context`, `M-x macher-agent-branch-chat`, `M-x diff-apply-hunk` (to already applied hunk) |
| `/goal` | [macher-agent-skills](https://github.com/elij/macher-agent-skills) |
| `/statusline` | gptel UI header-line |

### Explanation of key mappings

- **Skill-based workflows (`/compact`, `/plan`, `/init`, `/goal`)**:
  In Claude Code, slash commands execute built-in command-line routines. In `macher-agent`, these capabilities are structured as modular skill definitions inside the `macher-agent-skills` repository. Agents inspect or dynamically load skill packages containing system prompts, tool rules, and workflow guidelines to perform these operations natively without requiring dedicated slash-command parsers.

- **Mid-flight thought injection (`/btw`)**:
  The `/btw` command allows users to submit supplementary context or guidance without interrupting an active agent execution loop. In Macher, this functionality is provided by `M-x macher-agent-inject-thought`. Invoking this interactive command prompts the user for input and queues it within a pending thought buffer through `macher-agent-add-pending-instruction`. When the agent completes its current tool execution, the queued thought is prepended to the next prompt turn through `macher-agent-pipe--drain-thought-queue`, steering agent behaviour dynamically.

- **Context rewind and state reversion (`/rewind`)**:
  Reverting conversation history or file modifications maps to three distinct Emacs mechanisms. Conversation history branching is handled through setting `gptel-org-branching-context` to non-nil or invoking `M-x macher-agent-branch-chat`, creating parallel conversation trees without overwriting prior turns. For reversing workspace file edits, `M-x diff-apply-hunk` can be executed on reverse diff hunks to revert individual changes staged in the Virtual File System or written to disk.

- **Status line display (`/statusline`)**:
  Terminal status bars displaying model configuration, token consumption, and background execution state map directly to the `gptel` user interface header-line. The header-line renders real-time updates regarding active models, subagent status, and processing state at the top of the interaction window.

## Package installation and buffer initialisation

### Problem statement
Operating autonomous agent harnesses across diverse Emacs buffers requires explicit separation between global framework hooks and buffer-local execution state. Relying on implicit global activation can introduce side effects in standard text buffers or fail to isolate tool scope across distinct workspaces.

### Global installation and buffer-local minor mode
The standard setup pattern for `macher-agent` separates global framework registration from buffer-local session management:

1. **Global installation (`macher-agent-install`)**:
   Invoking `(macher-agent-install)` initialises default pipeline steps and dynamic loaders across context resolution, sandboxing, zero-token memory, the Virtual File System, and transmission. It registers global hooks including `macher-agent--fsm-hijack-transform` in `gptel-prompt-transform-functions`, local variable state restoration in `hack-local-variables-hook`, pre-tool logging in `gptel-pre-tool-call-functions`, and `macher-agent--mutation-dispatcher` in `macher-agent-context-mutated-hook`.

2. **Buffer-local activation (`macher-agent-mode`)**:
   Activating `macher-agent-mode` buffer-locally initialises the workspace session, wraps `macher` tools with persistent Virtual File System execution contexts, registers prompt transformation functions (`macher-agent-sync-prompt-transformer` and transformers in `macher-agent-prompt-transformers`, such as `macher-agent-transformer-deduplicate-tools`) in `gptel-prompt-transform-functions`, and binds tool scoping hooks (`macher-agent--enforce-tool-scope`) in `gptel-pre-tool-call-functions`.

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
Autonomous agent tools and subagents execute within file, buffer, and process environments. Without structured hooks into the execution lifecycle, monitoring agent operations, persisting interaction memory, reacting to Virtual File System modifications, or flushing state upon task completion requires invasive modifications to core functions. Lifecycle hooks provide clean, event-driven interception points across tool validation, context mutations, and task completion.

### Lifecycle hook mapping matrix

| Event type | gptel integration | Macher agent integration |
| --- | --- | --- |
| **`SessionStart`** | `gptel-mode-hook` | Workspace initialisation |
| **`UserPromptSubmit`** | `gptel-prompt-transform-functions` | Prompt transformers (`macher-agent-sync-prompt-transformer`) |
| **`PreToolUse`** | `gptel-pre-tool-call-functions` | Scope enforcement (`macher-agent--enforce-tool-scope`) |
| **`Stop` / `SubagentStop`** | `gptel-post-response-functions` | Flush execution (`macher-agent-task-flush-hook`) |
| **`ContextMutation`** | N/A | `macher-agent-context-mutated-hook` |
| **`VFSFlush`** | N/A | `macher-agent-vfs-flush-hook` |

### Lifecycle hook implementation examples

The following Emacs Lisp code examples demonstrate how to instrument agent sessions using active lifecycle hooks: `macher-agent-task-flush-hook` and `macher-agent-context-mutated-hook`.

#### Task flush hook

The `macher-agent-task-flush-hook` runs when a task completes and context data is flushed. Hook functions receive the active context object (`CONTEXT`):

```elisp
(defun my-macher-task-flush-logger (context)
  "Log task flush events and persist completion metadata for CONTEXT."
  (let ((root (and context (macher-agent-context-project-root context)))
        (audit-buf (get-buffer-create "*macher-audit-log*")))
    (with-current-buffer audit-buf
      (goto-char (point-max))
      (insert (format "[%s] TASK FLUSH: workspace '%s'\n"
                      (format-time-string "%Y-%m-%d %H:%M:%S")
                      root)))))

(add-hook 'macher-agent-task-flush-hook #'my-macher-task-flush-logger)
```

#### Context mutation notification hook

The `macher-agent-context-mutated-hook` runs whenever the Virtual File System context is modified. Hook functions receive the normalised file path or buffer name string (`NORM-PATH`):

```elisp
(defun my-macher-context-mutation-logger (norm-path)
  "Log Virtual File System modifications to an audit buffer.
NORM-PATH is the normalised path of the modified file or buffer."
  (let ((audit-buf (get-buffer-create "*macher-audit-log*")))
    (with-current-buffer audit-buf
      (goto-char (point-max))
      (insert (format "[%s] VFS MUTATION: %s\n"
                      (format-time-string "%Y-%m-%d %H:%M:%S")
                      norm-path)))))

(add-hook 'macher-agent-context-mutated-hook #'my-macher-context-mutation-logger)
```

## Point-to-point Agent-to-Agent architecture

### Direct callback routing
Communication between subagents, specialist bots, and orchestrators uses direct point-to-point Agent-to-Agent (A2A) callback bindings through `macher-agent-a2a-dispatch`.

When a subagent or task is dispatched, a lexical callback closure is registered directly in `macher-agent--pending-callbacks`. When an agent completes a task by invoking `submit_task_result`, the completion payload routes directly to the registered callback. Virtual File System change coordination uses `wait_for_vfs_semaphore`, which registers a change notification listener closure in `macher-agent--pending-callbacks` for the monitored path. When the monitored file or buffer is created or modified within the Virtual File System, the notification listener triggers and executes the registered callback with the updated resource content.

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

The resolution helper `macher-agent--get-max-context-chars` determines the applicable character limit for the current model by inspecting `gptel-model` and looking up the matching entry in `macher-agent-max-context-chars`. If no explicit model entry matches, it falls back to the `nil` key value. Prior to network transmission, `macher-agent-memory-pipe--truncate-buffer` uses this resolved limit to truncate older intermediate tool outputs safely at turn boundaries.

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
(defun macher-evals-run-metric-evaluator (dataset rubric callback)
  "Run language model as a judge metric across a dataset in parallel."
  (let ((payloads
         (cl-loop for item in dataset
                  for idx from 1
                  collect (macher-agent-make-a2a-payload
                           :type 'SEND_MESSAGE
                           :task-id (format "eval-task-%d" idx)
                           :payload (list :instructions
                                          (format "Score this output out of 10 based on the rubric.\nRubric: %s\nOutput: %s\nReply ONLY with the integer score."
                                                  rubric (plist-get item :output)))
                           :metadata (list :buffer_name (format "*eval-worker-%d*" idx)
                                           :presets '("eval-judge")
                                           :suppress-patch t
                                           :background t)))))
    (macher-agent-a2a-dispatch
     payloads
     (lambda (scores)
       (let* ((int-scores (mapcar (lambda (s)
                                    (string-to-number (or (plist-get s :payload)
                                                          (plist-get s :message)
                                                          "0")))
                                  scores))
              (avg (/ (apply #'+ int-scores) (float (length int-scores)))))
         (message "Evaluation run complete. Average score: %.2f / 10" avg)
         (when (functionp callback)
           (funcall callback avg)))))))

;; Example usage:
(macher-evals-run-metric-evaluator 
 '((:output "The server crashed because of a null pointer.")
   (:output "I do not know why it crashed."))
 "Must be technically accurate, concise, and helpful."
 (lambda (avg) (message "Result: %f" avg)))
```
