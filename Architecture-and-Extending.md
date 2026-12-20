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
        disk-files[disk files]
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

- **Prompt transformers (`gptel-prompt-transform-functions`)**: synchronise the VFS, resolve inline `@skill-name` mentions, compile hidden directives, apply PTC-only transformations, and prune duplicate tool call history before transmission.
- **Finite-state machine handlers (`gptel-fsm-handlers`)**: manage turn lifecycle transitions (`macher-agent-unit`), capture user prompts, attach base64 visual media, enforce single-resolution callback protection, drain queued wire-push wakes, and flush VFS diffs on terminal states.
- **Tool scoping (`gptel-pre-tool-call-functions`)**: `macher-agent-enforce-tool-scope` blocks any tool invocation outside the active skill/preset allow-list.
- **Buffer-local agent identity**: `gptel-model`, `gptel-backend`, `gptel-system-prompt`, and `gptel-tools` are scoped buffer-locally so every agent buffer runs independently.
- **Shadow wire replay (`macher-agent-wire`)**: persists lossless `INIT` → `WAIT` request payloads across turns in the active Emacs session independently of display settings (`gptel-include-tool-results`, `gptel-include-reasoning`).

### Integration with `macher`

- Persistent `macher-agent-context` objects hold live Copy-on-Write VFS state until explicitly cleared, merged, or reconciled against out-of-band disk changes; ephemeral upstream `macher-context` proxies are constructed on demand when delegating to `macher` file tools or building diffs.
- `macher` file tools are wrapped to bind the active persistent VFS context (or replaced by VFS Elisp shims when `macher-agent-vfs-elisp-shims-mode` is enabled; see [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory)).
- File edits and authorised Emacs buffer edits stage separately in the VFS layer stack and present unified diffs for review before touching disk.
- Active workspaces register in `macher-agent-active-workspaces` keyed by project root; subagents clone isolated child contexts that merge back on submission.

---

## Plug-in Model and Pipeline Registry

Core behaviour and optional runtime plugins (`macher-agent-wire`, `macher-agent-zero-mem`, `macher-agent-sandbox`, `macher-agent-vfs`) extend the harness by registering functions into `macher-agent-pipeline-registry` (while `macher-agent-skills` registers its bundled skills and CLI scripts directory via `macher-agent-register-skill-directory`). Steps execute in **ascending integer priority order** (lower numbers run first). Inspect `C-h v macher-agent-pipeline-registry` at any time to see every registered step and its priority.

### Core pipelines

| Pipeline | Built-in priorities | Responsibility |
| --- | --- | --- |
| `context-clone` | `10`–`20` | Isolates or resets plugin state in `:plugins` when cloning a `macher-agent-context` for a subagent or branched chat (`macher-agent-clone-context`). |
| `preset-composition` | `5`–`40` | Post-processes composed preset payloads (wrapping Macher tools, injecting PTC tools) after static skill/preset merging. |
| `transmission` | `10`–`100` | Hydrates buffer/model settings (`10`–`20`), wraps/shims VFS tools (`25`), extracts command redirects (`30`), injects dynamic/Zero-Mem/PTC tools & directives (`40`–`98`), and compiles directives into the outgoing system prompt (`100`). |
| `artifact-compose` | Extension point | Transforms raw subagent submission payloads (`(:payload ... :child-context ... :metadata ...)`) before wrapping into an `ARTIFACT_UPDATE` envelope. |
| `payload-merge` | `10` | Merges child VFS diffs back into the parent orchestrator context on task completion. |

### Registering and unregistering steps

Use `macher-agent-register-pipeline-step` and `macher-agent-unregister-pipeline-step` (host Emacs Lisp):

```elisp
;; Example 1: Inject a mandatory directive during transmission (priority 80,
;; after boot-directive at 70 and before directive compilation at 100)
(defun my-custom-prompt-guard (state)
  "Enforce project safety constraints in system directives."
  (push "MANDATORY: Verify all unit tests compile before finishing."
        (macher-agent-transmission-state-directives state))
  state)

(macher-agent-register-pipeline-step 'transmission #'my-custom-prompt-guard 80)

;; Remove it later if needed:
(macher-agent-unregister-pipeline-step 'transmission #'my-custom-prompt-guard)

;; Example 2: Reset custom plugin state when cloning a context for a subagent or branch (priority 30)
(defun my-custom-context-clone-step (new-ctx)
  "Clear buffer-specific custom plugin cache in NEW-CTX on context clone."
  (when (macher-agent-context-p new-ctx)
    (let ((plugins (copy-sequence (macher-agent-context-plugins new-ctx))))
      (setf (macher-agent-context-plugins new-ctx)
            (plist-put plugins :my-cache nil))))
  new-ctx)

(macher-agent-register-pipeline-step 'context-clone #'my-custom-context-clone-step 30)
```

---

## Lifecycle Hooks

| Event | `gptel` hook | `macher-agent` hook / mechanism | Arguments |
| --- | --- | --- | --- |
| **Session start** | `gptel-mode-hook` | `macher-agent-mode` workspace initialisation | — |
| **User prompt submit** | `gptel-prompt-transform-functions` | `macher-agent-sync-prompt-transformer` | `(async-fn fsm)` |
| **Pre-tool use** | `gptel-pre-tool-call-functions` | `macher-agent-enforce-tool-scope` | `(tool &optional fsm ...)` |
| **Turn end (buffer)** | FSM `DONE`/`ERRS`/`ABRT` | `macher-agent-buffer-flush-hook` | `(target-buf fsm-state)` |
| **Stop / subagent stop** | `gptel-post-response-functions` | `macher-agent-task-flush-hook` (runs on FSM `DONE`/`ERRS`/`ABRT` unless parked) | `(context)` |
| **VFS mutation** | — | `macher-agent-context-mutated-hook` | `(norm-path context)` (`norm-path` may be `nil` on full auto-sync) |
| **VFS flush** | — | `macher-agent-vfs-flush-hook` | `(context)` |
| **Subagent reap** | — | `macher-agent-actor-reap-hook` | `(actor-ids)` (list of buffer name & task ID) |

### Hook examples

```elisp
;; Host Emacs Lisp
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

;; 2. Audit every VFS mutation (receives NORM-PATH and CONTEXT; NORM-PATH may be nil on full sync)
(defun my-macher-context-mutation-logger (norm-path _context)
  "Log VFS modifications to an audit buffer."
  (let ((audit-buf (get-buffer-create "*macher-audit-log*")))
    (with-current-buffer audit-buf
      (goto-char (point-max))
      (insert (format "[%s] VFS MUTATION: %s\n"
                      (format-time-string "%Y-%m-%d %H:%M:%S")
                      (or norm-path "<full-sync>"))))))

(add-hook 'macher-agent-context-mutated-hook #'my-macher-context-mutation-logger)
```

`macher-agent-actor-reap-hook` receives a list of reaped actor identifiers (buffer name and task ID), which is used by window/posframe cleanup recipes in [Triggers, UI, and Lifecycle](https://github.com/elij/macher-agent/wiki/Triggers-UI-and-Lifecycle#subagent-ui-pop-ups-window-hooks).

---

## Point-to-Point A2A Architecture

For practical delegation and peer-messaging recipes built on these primitives, see [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration) and [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows).

### Unified unit lifecycle and cancellation scopes

- **`macher-agent-unit`**: tracks each buffer's control state, lifecycle (`'task`, `'parent-turn`, `'session`), active delegated batch and detached CLIs, stop arbitration (`:submit` when a subagent calls `submit_task_result` vs `:replace-all` when `edit_context` replaces the conversation), queued/in-flight wire-push wakes, and lifecycle timers. (The active `gptel` FSM is tracked separately in buffer-local `macher-agent-active-fsm` and on `macher-agent-cancel-scope`.) Ephemeral units dispose synchronously on turn settlement ahead of the 0-second buffer-kill timer so parent callbacks never race with buffer teardown.
- **`macher-agent-cancel-scope`**: forms a hierarchical cancellation tree spanning a turn, nested PTC execution slices, stateless server-tool requests, hydrated CLI `rsync`/subprocess stages, and child subagent tasks. Aborting any parent scope (`gptel-abort`, buffer kill, or PTC budget exhaustion) cleanly tears down every descendant resource and ignores late OS process sentinels.

### Direct callback routing and locks

- **Task callbacks (`macher-agent-task-callbacks`)**: `macher-agent-a2a-dispatch` binds a single-resolution lexical callback closure per task ID. Calling `submit_task_result` merges the child VFS delta and routes the result straight to the parent batch aggregator (which returns inline within 10s or enqueues a wire-push wake on async handoff). If the caller still owns running detached CLIs, an active child batch, or undelivered queued pushes, `submit_task_result` refuses with an `"ERROR:"` guard instead of tearing down in-flight background work.
- **Peer wake callbacks & deterministic batch liveness (`macher-agent-wake-callbacks`)**: `wait_for_message` registers a bounded wake closure (`macher-agent-wait-message-timeout`, default `120.0`s) keyed by buffer name and rejects empty-inbox waits while the caller's own background operations are still pending. While any sibling in the same delegated batch satisfies `macher-agent--unit-actively-working-p` (running turn, detached CLIs, active child batch, pending/in-flight pushes, submit recovery, or non-empty message queue), the wait timer automatically re-arms rather than firing prematurely. When a peer starts waiting or exits, `macher-agent--schedule-batch-deadlock-check` (`macher-agent-deadlock-check-delay`, default `0.15`s) inspects the batch and immediately wakes blocked waiting peers with `"ERROR: Peer deadlock detected ..."` if zero siblings remain actively working. `send_message` resolves exact live targets (or uniquely matching live batch siblings by case-insensitive name, bare `*`-stripped stem, or `-w<N>` wave suffix via `macher-agent--resolve-peer-target`), preserves sender attribution across both immediate 0-second event-loop wakes and queued FIFO delivery (`macher-agent-message-queue` / `macher-agent-message-senders`), and performs revision-guarded VFS synchronisation.
- **VFS locks and watchers (`macher-agent-locks-table`, `macher-agent-locks-queues`, `macher-agent-locks-watchers`)**: `wait_for_vfs_semaphore` registers a watcher on the target VFS path and wakes automatically when another agent mutates that path.

### Hidden directives & first-request boot directives

Transmission directives are compiled dynamically in memory via `macher-agent-transmission-state` and applied to `gptel`'s transient prompt buffer and FSM `:system` slot rather than inserted into the visible chat buffer:

- `macher-agent-pipe--inject-system-directives` injects mandatory behavioural directives (such as `submit_task_result` completion, truncated-history `search_conversation_history`, and `PEER ROSTER` naming live batch siblings for P2P-capable subagents).
- `macher-agent-sandbox-append-ptc-to-transmission` / `macher-agent-sandbox-apply-ptc-only-to-transmission` inject PTC hints (and collapse tools to `ptc_execution` in PTC-only mode).
- `macher-agent-pipe--append-boot-directive` checks `macher-agent-has-prior-response-function` (falling back to `(text-property-any (point-min) (point-max) 'gptel 'response)`) as well as `macher-agent-force-boot-directive`. If the skill declared `boot-directive` in its `SKILL.md` frontmatter, it injects the directive once on the first turn (or once on the next turn after switching skills mid-session via `use_skill` / `macher-agent-use-skill`).
- `macher-agent-pipe--compile-directives` joins accumulated directives and appends them to the compiled system prompt.

---

## Harness Issue Logging (`log_harness_issue`)

`macher-agent` includes an opt-in metatool, `log_harness_issue`, for agents or evaluators to record suspected harness bugs (for example, tool schema mismatches, lost syncs, or unexpected state transitions) without auto-injecting itself into normal sessions.

To enable it, add `log_harness_issue` to a skill's `allowed-tools` or your buffer's `gptel-tools`, and optionally customise the destination Markdown file (see also [Configuration reference](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration#configuration-reference-defcustom)):

```elisp
;; Host Emacs Lisp (default path):
(setq macher-agent-harness-issue-log-file
      (expand-file-name "macher-agent-harness-issues.md" user-emacs-directory))
```

Each invocation appends a timestamped Markdown entry (with `summary`, `details`, optional `category` defaulting to `"other"` and `severity` defaulting to `"medium"`) to `macher-agent-harness-issue-log-file` and records a structured plist under `:harness-issues` in the active context's `:plugins` slot.
