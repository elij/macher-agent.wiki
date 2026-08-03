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
    macher-context -->|macher-agent<br /> continuations + tools| macher-context 
    macher-agent --> |sandboxed execution| elisp-sandbox

```

## Translating Claude Code commands to Macher

### Problem statement
Terminal-based AI coding assistants such as Claude Code rely on slash commands (such as `/compact`, `/plan`, `/init`, `/btw`, `/rewind`, `/goal`, and `/statusline`) to manage conversation context, trigger specialised workflows, inject thoughts mid-session, revert changes, and display status information. In an Emacs-native environment powered by `gptel`, `macher`, and `macher-agent`, these interaction patterns are translated into idiomatic Emacs Lisp functions, interactive commands (`M-x`), mode hooks, UI header-line features, or modular skills. Understanding this translation allows users and developers to maintain equivalent or enhanced control over agent workflows directly within Emacs.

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
  In Claude Code, slash commands like `/compact` (pruning conversation history), `/plan` (generating execution blueprints), `/init` (initialising workspace configuration files), and `/goal` (defining target objectives) execute built-in CLI routines. In `macher-agent`, these capabilities are structured as modular skill definitions inside the `macher-agent-skills` repository. Agents inspect or dynamically load skill packages containing system prompts, tool rules, and workflow guidelines to perform these operations natively without requiring dedicated slash-command parsers in the terminal.

- **Mid-flight thought injection (`/btw`)**:
  The `/btw` command allows users to submit supplementary context or guidance without interrupting an active agent execution loop. In Macher, this functionality is provided by `M-x macher-agent-inject-thought`. Invoking this interactive command prompts the user for input and queues it within a pending thought buffer. When the agent completes its current tool execution, the queued thought is prepended to the next prompt turn, steering agent behaviour dynamically.

- **Context rewind and state reversion (`/rewind`)**:
  Reverting conversation history or file modifications maps to three distinct Emacs mechanisms. Conversation history branching is handled via `M-x gptel-org-branching-context` or `M-x macher-agent-branch-chat`, creating parallel conversation trees without overwriting prior turns. For reversing workspace file edits, `M-x diff-apply-hunk` can be executed on reverse diff hunks to revert individual changes staged in the Virtual File System or written to disk.

- **Status line display (`/statusline`)**:
  Terminal status bars displaying model configuration, token consumption, and background execution state map directly to the `gptel` UI header-line. The header-line renders real-time updates regarding active models, subagent status, and processing state at the top of the interaction window.

## Instrumenting the tool lifecycle hooks

### Problem statement
Autonomous agent tools execute within complex file, buffer, and process environments. Without structured hooks into the execution lifecycle, monitoring tool activity, auditing permissions, capturing execution failures, or triggering side effects requires modifying core execution functions. Tool lifecycle hooks provide event-driven interception points across pre-execution validation, interactive permission approval, post-execution success handling, and post-execution error recovery.

### Lifecycle hook mapping matrix

| Claude Code event | gptel integration | Macher Virtual File System concept | Macher agent tool hook |
| --- | --- | --- | --- |
| **`SessionStart`** | `gptel-mode-hook` | `macher-init-session-hook` | N/A (Handled at workspace init) |
| **`UserPromptSubmit`** | `gptel-pre-response-functions` | `macher-before-send-hook` | N/A (Handled at request dispatch) |
| **`PreToolUse`** | Intercept via tool wrapper | `macher-pre-execute-tool-hook` | **`macher-agent-pre-tool-use-hook`** |
| **`PermissionRequest`** | Interactive custom wrappers | `macher-diff-review-hook` | **`macher-agent-permission-request-hook`** |
| **`PostToolUse`** | Callback return structure | `macher-post-execute-tool-hook` | **`macher-agent-post-tool-use-hook`** |
| **`PostToolUseFailure`** | Callback error handling | `macher-error-recovery-hook` | **`macher-agent-post-tool-use-failure-hook`** |
| **`Stop` / `SubagentStop`** | `gptel-post-response-functions` | `macher-post-response-hook` | N/A (Handled at completion) |

### Lifecycle hook implementation examples

The following Elisp code examples demonstrate how to instrument tool execution using `macher-agent-permission-request-hook` and `macher-agent-post-tool-use-hook`.

#### Interactive permission approval hook

The `macher-agent-permission-request-hook` runs before a tool is executed. Hook functions receive the tool symbol (`TOOL-NAME`) and argument plist (`PAYLOAD`). Returning `nil` aborts execution and reports a permission failure, whereas returning a non-nil value allows execution to proceed.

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

The `macher-agent-post-tool-use-hook` runs after a tool executes successfully. Hook functions receive the tool symbol (`TOOL-NAME`), argument plist (`PAYLOAD`), and the tool output string (`OUTPUT`). This can be used to log agent activity, update external status indicators, or trigger automated follow-up processing.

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

## Tool call caching and context pruning

### Problem statement
Long-running agent sessions frequently suffer from context rot and excessive token expenditure caused by repeated identical tool calls and context growth. In `macher-agent`, context inflation is mitigated at two levels: duplicate tool call deduplication and overall context size limits. Configuring these thresholds prevents redundant payload generation, saves tokens, and ensures prompt size stays strictly within model context windows.

### Context management settings

| Custom variable | Default value | Purpose |
| --- | --- | --- |
| **`macher-agent-max-duplicate-tools`** | `2` | Maximum number of identical tool invocations retained in conversation history before pruning duplicate outputs. |
| **`macher-agent-max-context-chars`** | `2000000` | Soft cap on total character length across conversation context history before auto-snip/truncation routines kick in. |

### Explanation of pruning mechanisms

#### Tool call deduplication (`macher-agent-max-duplicate-tools`)
When an agent loops through repetitive tasks, historical turns often accumulate identical tool executions with identical argument payloads. Setting `macher-agent-max-duplicate-tools` caps how many repeated tool outputs are preserved in the `gptel` message history. Once the threshold is reached, older identical tool call pairs are pruned or snipped, retaining only the most recent execution results needed for task completion. These filters operate exclusively on the sent payload not the active buffer.

#### Context character clipping (`macher-agent-max-context-chars`)

To protect against context overflow crashes when reading large files or running high-output shell commands, `macher-agent-max-context-chars` establishes a ceiling on total context history. Prior to network transmission via `gptel`, the context engine inspects buffer history and safely truncates or summarises older intermediate tool outputs if the overall prompt size exceeds this boundary.

### Configuration example

You can customise these parameters globally in your Emacs configuration or on a per-workspace basis:

```elisp
(setq macher-agent-max-duplicate-tools 2)
(setq macher-agent-max-context-chars 2000000)
```

## Evaluations

Evaluations can be run interactively in a buffer, or headlessly in pipelines using Emacs batch mode (emacs --batch).

### LLM-as-a-Judge (Metric Evaluators)

Using an LLM to score the output of another LLM based on a rubric.

In this recipe, we simulate a dataset of outputs and use parallel sub-agents to score them against a rubric.

```elisp
(defun macher-evals-run-metric-evaluator (dataset rubric)
  "LLM-as-a-judge metric across a dataset in parallel."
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
    
    ;; Agent spawning not included in example
    ;; The orchestrator blocks until all judges submit their scores.
    (macher-agent-execute-parallel tasks
      (lambda (scores)
        (let* ((int-scores (mapcar (lambda (s)
                                     (string-to-number (plist-get s :data)))
                                   scores))
               (avg (/ (apply #'+ int-scores) (float (length int-scores)))))
          (message "Eval Run Complete! Average Score: %.2f / 10" avg)
          avg)))))

;; Example Usage:
(macher-evals-run-metric-evaluator 
 '((:output "The server crashed because of a null pointer.")
   (:output "I don't know why it crashed."))
 "Must be technically accurate, concise, and helpful.")
```
