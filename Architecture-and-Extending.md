# Architecture and Extending

How `macher-agent` integrates with `gptel` and `macher`, extends behaviour through the pipeline registry and lifecycle hooks, routes point-to-point A2A callbacks, and logs harness issues.

---

## System Overview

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

---

## Integration Boundaries

### Integration with `gptel`

- **Prompt transformers (`gptel-prompt-transform-functions`)**: synchronise the VFS, resolve inline `@skill-name` mentions, compile hidden directives, apply PTC-only / remote-tool transformations, and prune duplicate tool call history before transmission.
- **Finite-state machine handlers (`gptel-fsm-handlers`)**: manage turn lifecycle transitions (`macher-agent-unit`), capture user prompts, attach base64 visual media, enforce single-resolution callback protection, drain queued wire-push wakes, and flush VFS diffs on terminal states.
- **Tool scoping (`gptel-pre-tool-call-functions`)**: `macher-agent-enforce-tool-scope` blocks any tool invocation outside the active skill/preset allow-list.
- **Buffer-local agent identity**: `gptel-model`, `gptel-backend`, `gptel-system-prompt`, and `gptel-tools` are scoped buffer-locally so every agent buffer runs independently.
- **Shadow wire replay (`macher-agent-wire`)**: persists lossless `INIT` → `WAIT` request payloads across turns in the active Emacs session independently of display settings (`gptel-include-tool-results`, `gptel-include-reasoning`).

### Integration with `macher`

- Persistent `macher-context` objects remain live until explicitly cleared, merged, or invalidated by an out-of-band disk change.
- `macher` file tools are wrapped to bind the active persistent VFS context (or replaced by VFS Elisp shims when `macher-agent-vfs-elisp-shims-mode` is enabled).
- File edits and authorised Emacs buffer edits stage separately in the VFS layer stack and present unified diffs for review before touching disk.
- Active workspaces register in `macher-agent-active-workspaces` keyed by project root; subagents clone isolated child contexts that merge back on submission.

---

## Plug-in Model and Pipeline Registry

Core behaviour and optional packages (`macher-agent-wire`, `macher-agent-zero-mem`, `macher-agent-sandbox`, `macher-agent-vfs`, `macher-agent-skills`) extend the harness by registering functions into `macher-agent-pipeline-registry`. Steps execute in **ascending integer priority order** (lower numbers run first).

### Core pipelines

| Pipeline | Responsibility |
| --- | --- |
| `context-resolution` | Resolves the active `macher-agent-context` polymorphically from inputs, buffers, payloads, FSMs, or directories. |
| `preset-composition` | Merges skill definitions, allowed tools, model overrides, and PTC primitives into unified preset payloads. |
| `transmission` | Hydrates model settings, compiles hidden directives, injects Zero-Mem / PTC directives, and prepares the outgoing request for `gptel-send`. |
| `artifact-compose` | Packages completed subagent outputs and VFS diffs upon task submission. |
| `payload-merge` | Merges child VFS diffs back into the parent orchestrator context. |

### Registering and unregistering steps

Use `macher-agent-register-pipeline-step` and `macher-agent-unregister-pipeline-step`:

```elisp
;; Example 1: Inject a mandatory directive during transmission (priority 75)
(defun my-custom-prompt-guard (state)
  "Enforce project safety constraints in system directives."
  (push "MANDATORY: Verify all unit tests compile before finishing."
        (macher-agent-transmission-state-directives state))
  state)

(macher-agent-register-pipeline-step 'transmission #'my-custom-prompt-guard 75)

;; Remove it later if needed:
(macher-agent-unregister-pipeline-step 'transmission #'my-custom-prompt-guard)

;; Example 2: Resolve context from a custom buffer-local variable (priority 12)
(defun my-custom-buffer-context-step (state)
  "Resolve context from specialised buffer-local properties."
  (if (and (plist-get state :resolved) (null (plist-get state :input)))
      state
    (let ((input (plist-get state :input)))
      (if (and (bufferp input) (buffer-local-value 'my-custom-context-var input))
          (plist-put state :resolved (buffer-local-value 'my-custom-context-var input))
        state))))

(macher-agent-register-pipeline-step 'context-resolution #'my-custom-buffer-context-step 12)
```

---

## Lifecycle Hooks

| Event | `gptel` hook | `macher-agent` hook / mechanism |
| --- | --- | --- |
| **Session start** | `gptel-mode-hook` | `macher-agent-mode` workspace initialisation |
| **User prompt submit** | `gptel-prompt-transform-functions` | `macher-agent-sync-prompt-transformer` |
| **Pre-tool use** | `gptel-pre-tool-call-functions` | `macher-agent-enforce-tool-scope` |
| **Stop / subagent stop** | `gptel-post-response-functions` | `macher-agent-task-flush-hook` |
| **VFS mutation** | — | `macher-agent-context-mutated-hook` |
| **VFS flush** | — | `macher-agent-vfs-flush-hook` |
| **Subagent reap** | — | `macher-agent-actor-reap-hook` |

### Hook examples

```elisp
;; 1. Audit completed tasks (receives active CONTEXT)
(defun my-macher-task-flush-logger (context)
  "Log task flush events for CONTEXT."
  (let ((root (and context (macher-agent-context-project-root context)))
        (audit-buf (get-buffer-create "*macher-audit-log*")))
    (with-current-buffer audit-buf
      (goto-char (point-max))
      (insert (format "[%s] TASK FLUSH: workspace '%s'\n"
                      (format-time-string "%Y-%m-%d %H:%M:%S")
                      root)))))

(add-hook 'macher-agent-task-flush-hook #'my-macher-task-flush-logger)

;; 2. Audit every VFS mutation (receives NORM-PATH and CONTEXT)
(defun my-macher-context-mutation-logger (norm-path _context)
  "Log VFS modifications to an audit buffer."
  (let ((audit-buf (get-buffer-create "*macher-audit-log*")))
    (with-current-buffer audit-buf
      (goto-char (point-max))
      (insert (format "[%s] VFS MUTATION: %s\n"
                      (format-time-string "%Y-%m-%d %H:%M:%S")
                      norm-path)))))

(add-hook 'macher-agent-context-mutated-hook #'my-macher-context-mutation-logger)
```

`macher-agent-actor-reap-hook` receives a list of reaped actor identifiers (buffer name and task ID), which is used by window/posframe cleanup recipes in [Triggers, UI, and Lifecycle](https://github.com/elij/macher-agent/wiki/Triggers-UI-and-Lifecycle#subagent-ui-pop-ups-window-hooks).

---

## Point-to-Point A2A Architecture

### Unified unit lifecycle and cancellation scopes

- **`macher-agent-unit`**: tracks each buffer's control state, lifecycle (`'task`, `'parent-turn`, `'session`), active FSM, stop arbitration (`:submit` vs `:replace-all`), and queued wire-push wakes. Ephemeral units dispose synchronously on turn settlement ahead of the 0-second buffer-kill timer so parent callbacks never race with buffer teardown.
- **`macher-agent-cancel-scope`**: forms a hierarchical cancellation tree spanning a turn, nested PTC execution slices, hydrated CLI `rsync`/subprocess stages, and child subagent tasks. Aborting any parent scope (`gptel-abort`, buffer kill, or PTC budget exhaustion) cleanly tears down every descendant resource and ignores late OS process sentinels.

### Direct callback routing and locks

- **Task callbacks (`macher-agent-task-callbacks`)**: `macher-agent-a2a-dispatch` binds a single-resolution lexical callback closure per task ID. Calling `submit_task_result` merges the child VFS delta and routes the result straight to the parent batch aggregator (which returns inline within 10s or enqueues a wire-push wake on async handoff).
- **Peer wake callbacks (`macher-agent-wake-callbacks`)**: `wait_for_message` registers a bounded wake closure (`macher-agent-wait-message-timeout`, default `120.0`s) keyed by buffer name. `send_message` queues the payload and schedules a deferred event-loop wake without recursing on the sender's call stack.
- **VFS locks and watchers (`macher-agent-locks-table`, `macher-agent-locks-queues`, `macher-agent-locks-watchers`)**: `wait_for_vfs_semaphore` registers a watcher on the target VFS path and wakes automatically when another agent mutates that path.

### Hidden directives & first-request boot directives

Transmission directives are composed dynamically in a hidden scratch buffer rather than inserted into the visible chat buffer:

- `macher-agent-sandbox-append-ptc-to-transmission` / `macher-agent-sandbox-apply-ptc-only-to-transmission` inject PTC hints.
- `macher-agent-pipe--append-boot-directive` checks `macher-agent-has-prior-response-function` (falling back to `(text-property-any (point-min) (point-max) 'gptel 'response)`). If the skill declared `boot-directive` in its `SKILL.md` frontmatter and the buffer has no prior response yet, it injects the directive on the first turn only.
- `macher-agent-pipe--compile-directives` joins accumulated directives and appends them to the compiled system prompt.

---

## Harness Issue Logging (`log_harness_issue`)

`macher-agent` includes an opt-in metatool, `log_harness_issue`, for agents or evaluators to record suspected harness bugs (for example, tool schema mismatches, lost syncs, or unexpected state transitions) without auto-injecting itself into normal sessions.

To enable it, add `log_harness_issue` to a skill's `allowed-tools` or your buffer's `gptel-tools`, and optionally customise the destination Markdown file:

```elisp
(setq macher-agent-harness-issue-log-file
      (expand-file-name "macher-agent-harness-issues.md" user-emacs-directory))
```

Each invocation appends a timestamped Markdown entry (with `summary`, `details`, optional `category` and `severity`) to `macher-agent-harness-issue-log-file` and records a structured plist under `:harness-issues` in the active context's `:plugins` slot.
