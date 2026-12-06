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
Terminal-based artificial intelligence coding assistants rely on slash commands to steer execution. These commands manage conversation context, trigger workflows, inject thoughts, and revert changes.

In Emacs, `gptel`, `macher`, and `macher-agent` translate these patterns into idiomatic Emacs Lisp. Commands map to interactive functions (`M-x`), mode hooks, header-line features, or modular skills.

### Command mapping matrix

|Claude Code command|gptel, Macher, and macher-agent implementation                                      |
|-------------------|------------------------------------------------------------------------------------|
|`/compact`         |`packages/macher-agent-wire` (`commands/compact.md`)                                |
|`/plan`            |`packages/macher-agent-skills` (`skills/macher-agent-plan/SKILL.md`)                |
|`/btw`             |`M-x gptel-send`                                                                    |
|`/rewind`          |`gptel-org-branching-context`, `M-x macher-agent-branch-chat`, `M-x diff-apply-hunk`|
|`/statusline`      |gptel UI header-line                                                                |

### Explanation of key mappings

- **Skill-based workflows (`/compact`, `/plan`)**:
  In Claude Code, slash commands execute built-in routines.
  In `macher-agent`, these capabilities are modular skills and commands in `packages/macher-agent-skills`.
  Agents load skill packages containing prompts, tool rules, and workflow guidelines. This design avoids dedicated slash-command parsers.

- **Context rewind and state reversion (`/rewind`)**:
  Reverting conversation history or file modifications maps to three distinct Emacs mechanisms.
  Branching conversation history uses `gptel-org-branching-context` or `M-x macher-agent-branch-chat`. This creates parallel conversation trees without overwriting prior turns.
  Reversing workspace file edits uses `M-x diff-apply-hunk` on reverse diff hunks. This reverts individual changes staged in the Virtual File System or written to disk.

- **Status line display (`/statusline`)**:
  Terminal status bars displaying model configuration, token consumption, and background execution state map directly to the `gptel` user interface header-line. The header-line renders real-time updates regarding active models, subagent status, and processing state at the top of the interaction window.

## Package installation and buffer initialisation

### Problem statement
Operating autonomous agent harnesses across diverse Emacs buffers requires explicit separation between global framework hooks and buffer-local execution state. Relying on implicit global activation can introduce side effects in standard text buffers or fail to isolate tool scope across distinct workspaces.

### Global installation and buffer-local minor mode
The standard setup pattern for `macher-agent` separates global framework registration from buffer-local session management:

1. **Global installation (`macher-agent-install`)**:
   Invoking `(macher-agent-install)` initialises default pipeline steps and runs registered plugin installers (`macher-agent-wire`, `macher-agent-zero-mem`, `macher-agent-sandbox`, `macher-agent-vfs`, and `macher-agent-skills`). It registers global hooks including `macher-agent-fsm-hijack-transform` in `gptel-prompt-transform-functions`. It also binds state restoration in `hack-local-variables-hook`, pre-tool logging in `gptel-pre-tool-call-functions`, and `macher-agent-mutation-dispatcher` in `macher-agent-context-mutated-hook`.

2. **Buffer-local activation (`macher-agent-mode`)**:
   Activating `macher-agent-mode` buffer-locally initialises the workspace session. It wraps `macher` tools with persistent Virtual File System execution contexts. It registers prompt transformation functions (`macher-agent-sync-prompt-transformer`) in `gptel-prompt-transform-functions`. It also binds tool scoping hooks (`macher-agent-enforce-tool-scope`) in `gptel-pre-tool-call-functions`.

```elisp
(use-package macher-agent
  :vc (:url "https://github.com/elij/macher-agent"
       :lisp-dir "packages/macher-agent")
  :after (gptel macher)
  :config
  (macher-agent-install)
  (add-hook 'gptel-mode-hook
            (lambda ()
              (if gptel-mode
                  (macher-agent-mode 1)
                (macher-agent-mode -1)))))
```

Enabling or disabling `macher-agent-mode` explicitly from `gptel-mode-hook` (rather than passing `macher-agent-mode` directly, which toggles without an argument and defers `:config` in `use-package`) ensures every interactive `gptel` conversation buffer stays synchronised with `macher-agent-mode`.

## Plug-in model and pipeline registry

### Pipeline registry architecture
The `macher-agent` framework provides an extensible pipeline registry mechanism. Pipeline steps are functions stored in `macher-agent-pipeline-registry`. They execute sequentially in ascending order of integer priority, where lower values execute first.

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
(defun my-custom-prompt-guard (state)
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
Autonomous agent tools and subagents execute within file, buffer, and process environments. Without structured lifecycle hooks, monitoring operations or reacting to Virtual File System modifications requires invasive changes. Lifecycle hooks provide clean, event-driven interception points across context mutations and task completion.

### Lifecycle hook mapping matrix

| Event type | gptel integration | Macher agent integration |
| --- | --- | --- |
| **`SessionStart`** | `gptel-mode-hook` | Workspace initialisation |
| **`UserPromptSubmit`** | `gptel-prompt-transform-functions` | Prompt transformers (`macher-agent-sync-prompt-transformer`) |
| **`PreToolUse`** | `gptel-pre-tool-call-functions` | Scope enforcement (`macher-agent-enforce-tool-scope`) |
| **`Stop` / `SubagentStop`** | `gptel-post-response-functions` | Flush execution (`macher-agent-task-flush-hook`) |
| **`ContextMutation`** | None | `macher-agent-context-mutated-hook` |
| **`VFSFlush`** | None | `macher-agent-vfs-flush-hook` |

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

The `macher-agent-context-mutated-hook` runs whenever the Virtual File System context is modified. Hook functions receive the normalised file path or buffer name string (`NORM-PATH`) and the active context (`CONTEXT`):

```elisp
(defun my-macher-context-mutation-logger (norm-path _context)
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

When a task is dispatched, a lexical callback closure registers directly in `macher-agent-pending-callbacks`.
When an agent invokes `submit_task_result`, the completion payload routes directly to that callback.
Virtual File System change coordination uses `wait_for_vfs_semaphore`. It registers a change notification listener closure in `macher-agent-pending-callbacks` and `macher-agent-vfs-callbacks` for the monitored path.
When that resource is created or modified in the Virtual File System, the notification triggers. It executes the registered callback with the updated content preview.

### Resident specialist bot coordination
Persistent specialist bots run in named resident buffers.
When a bot completes its cycle, it suspends execution by calling `wait_for_message`. This registers its buffer name in `macher-agent-pending-callbacks`.
Other agents dispatch instructions to the bot using `send_message`.
The A2A pipeline step `macher-agent-a2a-pipe--route-instructions` detects the waiting callback. It wakes the suspended bot with the message payload. The bot executes the turn without tearing down or reaping the buffer.

### Hidden directives pipeline
Subagent initialisation and payload construction use a chained reducer pipeline (`macher-agent-a2a-pipeline-functions`).
Hidden directives are managed dynamically through pipeline steps:
- `macher-agent-sandbox-append-ptc-to-transmission`: Appends Programmatic Tool Calling (PTC) prompt hints to directives when PTC primitives are active.
- `macher-agent-pipe--append-boot-directive`: Injects boot directives into directives on initial requests.
- `macher-agent-pipe--compile-directives`: Accumulates all directive strings in the transmission state. It joins them with double newlines and appends them to the compiled prompt.

Task submission instructions are embedded directly in the tool description of `submit_task_result.el`. They are not hardcoded inside pipeline functions.

### First-request boot directives
Skills defined in `SKILL.md` files can declare a `boot-directive` property in their frontmatter header.
During skill initialisation through `macher-agent-initialize-skills`, the `boot-directive` is extracted and persisted into `gptel--known-presets`.
When a preset applies to a subagent buffer, `boot-directive` is stored in the buffer-local variable `macher-agent-boot-directive`.
During transmission payload compilation, `macher-agent-pipe--append-boot-directive` inspects the target buffer. It tests `macher-agent-has-prior-response-function` (falling back to `(text-property-any (point-min) (point-max) 'gptel 'response)`).
If absent, the boot directive is injected for that initial request only. This prevents duplicate boot prompt overhead on subsequent turns.

## Tool call caching and context pruning

### Problem statement
Long-running agent sessions frequently suffer from context rot and excessive token expenditure caused by repeated identical tool calls and context growth.
In `macher-agent`, context inflation is mitigated through duplicate tool call deduplication, per-model `:context-window` character clipping, and agent-driven context editing (`inspect_context` and `edit_context`) backed by API-reported token usage.

### Context management settings

| Custom variable or model property | Default value | Purpose |
| --- | --- | --- |
| `macher-agent-max-duplicate-tools` | `2` | Maximum number of identical tool invocations retained in conversation history before pruning duplicate outputs. |
| `:context-window` (model symbol property) | Provider metadata | Model context window in thousands of tokens (for example `200` for 200,000 tokens or `32.768` for local 32k models). |
| `macher-agent-chars-per-token` | `4` | Approximate characters per token used to convert a model's `:context-window` into a character snip limit. |
| `macher-agent-default-snip-chars` | `2000000` | Fallback character snip limit used only when the active model symbol has no positive numeric `:context-window` property. |

### Explanation of pruning mechanisms

#### Tool call deduplication (`macher-agent-max-duplicate-tools`)
When an agent loops through repetitive tasks, historical turns often accumulate identical tool executions with identical argument payloads.
Setting `macher-agent-max-duplicate-tools` caps how many repeated tool outputs are preserved in the `gptel` message history.
Once the threshold is reached, older identical tool call pairs are pruned. This retains only the most recent execution results needed for task completion.
These filters operate exclusively on the sent payload and not the active buffer.

#### Context clipping from per-model `:context-window`
Rather than maintaining a separate character-limit table, `macher-agent` derives snip boundaries directly from `gptel`'s per-model `:context-window` property (in thousands of tokens).
`macher-agent-get-context-window-tokens` resolves the model's token window, and `macher-agent-get-context-window-chars` multiplies it by `macher-agent-chars-per-token` (falling back to `macher-agent-default-snip-chars` only when `:context-window` is unset).
Prior to network transmission, `macher-agent-wire` and `macher-agent-zero-mem` use this character limit to advance the wire truncation horizon at turn boundaries while leaving the user-facing chat buffer intact.

#### API-reported utilisation and self-compaction
When `macher-agent-wire` is active, it captures single-call API token feedback (`:input`, `:cached`, and `:output`) on `TPRE` and `DONE` transitions and compares the total against `macher-agent-get-context-window-tokens`.
The agent receives an ephemeral context signal (`[context: used/window tokens (pct%), N turns, M chars in tool steps]`) and can prune tool outputs, compact turn ranges, or replace the entire buffer using `inspect_context`, `edit_context`, and `/compact`.

### Configuration example

Built-in `gptel` models already carry `:context-window` metadata. For custom or local models, attach `:context-window` directly to the model definition:

```elisp
(setq macher-agent-max-duplicate-tools 2)
(gptel-make-openai "llama-swap"
  :models '((qwen-35b :capabilities (tool-use json) :context-window 32.768)))
```

## Evaluations

Evaluations can run interactively in a buffer, or headlessly in pipelines using Emacs batch mode (`emacs --batch`).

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
       (let* ((scores-list (if (vectorp scores) (append scores nil) scores))
              (int-scores (mapcar (lambda (s)
                                    (let ((raw (cond
                                                ((and (fboundp 'macher-agent-transit-payload-p)
                                                      (macher-agent-transit-payload-p s))
                                                 (macher-agent-transit-payload-payload s))
                                                ((listp s)
                                                 (or (plist-get s :payload)
                                                     (plist-get s :data)
                                                     (plist-get s :message)))
                                                (t s))))
                                      (string-to-number (if (stringp raw) raw (format "%s" (or raw "0"))))))
                                  scores-list))
              (avg (/ (apply #'+ int-scores) (float (max 1 (length int-scores))))))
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
