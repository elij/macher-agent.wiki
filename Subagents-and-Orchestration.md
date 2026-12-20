# Subagents and Orchestration

Every agent buffer in `macher-agent` runs as a `macher-agent-unit` with an isolated Copy-on-Write (CoW) VFS clone (when `macher-agent-vfs` is installed; see [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory)) and one of three lifetimes:

- **`"task"`** (`'task` in Elisp; default for delegated workers): one-shot; disposed and reaped automatically on completion or failure.
- **`"parent-turn"`** (`'parent-turn` in Elisp): sticky/reusable across multiple rounds with preserved conversation and VFS; automatically reaped when the parent finishes its turn.
- **`'session`** (Elisp-only, set via `macher-agent-unit-set-lifecycle`): persistent buffer (user chat buffers and long-lived specialist bots); survives across turns until explicitly closed.

> **Tool `:lifetime` vs Elisp lifecycle**: Delegation tools (`delegate_tasks_to_subagents` and `execute_subagents`) accept `:lifetime` values `"task"` or `"parent-turn"` only (`"session"` is ignored by tool schemas). To create a persistent `'session` specialist buffer, use `macher-agent-unit-set-lifecycle` from Host Emacs Lisp (see [Section 8](#8-persistent-specialist-bots-and-bot-mode)).

> **How to read code snippets on this page**:
> - **Agent-side (`ptc_execution`)** blocks run *inside* the sandboxed Programmatic Tool Calling evaluator (hyphenated tool names, vector arguments — see [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows)). Do not evaluate them directly in `*scratch*`.
> - **Host Emacs Lisp** blocks run directly in your Emacs session (e.g. `init.el` or `*scratch*`).
> - Preset names such as `"elisp-reviewer"`, `"code-writer"`, `"schema-worker"`, and `"sql-specialist"` are illustrative user-defined presets (not bundled skills; see [Skills and Custom Tools](https://github.com/elij/macher-agent/wiki/Skills-and-Custom-Tools)).

## Orchestration tools at a glance

| Tool | Model | VFS behaviour |
| --- | --- | --- |
| `delegate_tasks_to_subagents` | Single active batch per caller; 10s sync-then-async wire push (no polling) | Clones parent VFS; merges child diffs back on submission |
| `execute_subagents` | Fire-and-forget independent background subagents; returns immediately | Clones parent VFS; merges child diffs on completion if parent is live |
| `spawn_subagent` | Creates a named subagent buffer with optional presets | Clones parent VFS |
| `submit_task_result` | Completes a delegated task and delivers output back to caller (rejects calls while own detached CLIs, active child batches, or queued pushes are still pending) | Triggers VFS merge back to parent |
| `send_message` | Non-blocking P2P delivery to a live peer buffer (auto-resolves minor case/whitespace/asterisk/wave-suffix discrepancies within a live batch; attributes sender) | Revision-guarded sync of sender VFS edits to recipient |
| `wait_for_message` | Suspends until a peer message arrives (`macher-agent-wait-message-timeout`, default `120.0`s, auto-deferred while a batch sibling is actively working; debounced deadlock detection via `macher-agent-deadlock-check-delay`, `0.15`s; rejects empty-inbox waits while own background operations are pending) | Receives peer-synced VFS |
| `wait_for_vfs_semaphore` | Suspends until a workspace file/buffer is created or modified (no built-in timeout; requires `macher-agent-vfs`) | Returns updated content text in tool output (does **not** sync writer's VFS layer into waiter's clone) |

---

## 1. Fork-join parallel execution (`delegate_tasks_to_subagents`)

Split independent subtasks across concurrent workers and collect all results back into the orchestrator.

- If all workers finish within `macher-agent-async-handoff-timeout` (`10.0`s), results return **inline**.
- If the batch takes longer, the tool returns `[ASYNC HANDOFF]`; the orchestrator can perform unrelated work or finish its turn in plain text (`parked`), and the merged results are pushed back automatically via a wire-only continuation turn (preserving active inline `@skills`).
- Only one delegated batch may run (or have an undelivered queued `:batch` push) per caller at a time.

> **What you see while `@plan` or `@swarm` runs**:
> - After 10 seconds, streaming pauses and your `gptel` header-line displays a `parked` / waiting status. **Do not manually send "continue"** — the batch is still running in the background and will resume automatically when workers finish.
> - "Wire-only continuation" means only the automatic wake prompt stays off your visible chat buffer (when `macher-agent-wire` is installed); the orchestrator's final answer still streams into your chat buffer normally.
> - Press `M-x gptel-abort` at any time to cancel the parked turn and all active child subagents.
> - Subagent buffers run silently in the background by default; to watch them live in splits or floating pop-ups, configure `macher-agent-display-subagent-fn` in [Triggers, UI, and Lifecycle](https://github.com/elij/macher-agent/wiki/Triggers-UI-and-Lifecycle#subagent-ui-pop-ups-window-hooks).

**Agent-side (`ptc_execution`):**

```elisp
;; Pass a vector of task plists with snake_case :buffer_name
(delegate-tasks-to-subagents
 (vector
  (list :buffer_name "*audit-auth*"
        :presets (vector "elisp-reviewer")
        :instructions "Analyse security implementation in auth.el.")
  (list :buffer_name "*audit-db*"
        :presets (vector "elisp-reviewer")
        :instructions "Analyse query performance in database.el.")))
```

```mermaid
graph TD
    user --> |task| orchestrator
    orchestrator --> executor1
    orchestrator --> executor2
    orchestrator --> executor3
    executor1 --> orchestrator
    executor2 --> orchestrator
    executor3 --> orchestrator
    orchestrator --> |answer| user
```

### Programmatic dispatch from Emacs Lisp

**Host Emacs Lisp** (evaluate from a workspace buffer — or pass a `macher-agent-context` as the third argument to `macher-agent-a2a-dispatch` — so children inherit the workspace VFS):

```elisp
(let ((payloads
       (list (macher-agent-make-a2a-payload
              :transit-type :root-to-subagent
              :type 'TASK_DELEGATION
              :task-id (macher-agent-generate-uuid)
              :payload (list :instructions "Process section 1")
              :metadata (list :buffer_name "*task-1*" :suppress-patch t))
             (macher-agent-make-a2a-payload
              :transit-type :root-to-subagent
              :type 'TASK_DELEGATION
              :task-id (macher-agent-generate-uuid)
              :payload (list :instructions "Process section 2")
              :metadata (list :buffer_name "*task-2*" :suppress-patch t)))))
  (macher-agent-a2a-dispatch
   payloads
   (lambda (results)
     (let ((texts
            (if (stringp results)
                (list results)
              (mapcar (lambda (r)
                        (cond
                         ((stringp r) r)
                         ((listp r)
                          (let ((p (plist-get r :payload)))
                            (format "%s"
                                    (or (plist-get r :error)
                                        (if (and (listp p) (plist-get p :payload))
                                            (plist-get p :payload)
                                          p)
                                        (plist-get r :data)
                                        r))))
                         (t (format "%s" r))))
                      (append results nil)))))
       (message "All parallel tasks completed:\n%s"
                (string-join texts "\n\n"))))))
```

---

## 2. Fire-and-forget background workers (`execute_subagents`)

Use `execute_subagents` when you want independent background work (log indexing, background audit, side-effect tasks) that should **not** block the caller, occupy the caller's single delegated batch slot (`active-batch`), park the caller, or push a continuation turn back:

**Agent-side (`ptc_execution`):**

```elisp
(execute-subagents
 (vector
  (list :buffer_name "*bg-linter*"
        :presets (vector "elisp-reviewer")
        :instructions "Audit workspace files and record any findings in linter-notes.md.")
  (list :buffer_name "*bg-indexer*"
        :presets (vector "elisp-reviewer")
        :instructions "Summarise public entry points into INDEX.md.")))
```

Background workers run with `:background t` (no window focus steal and no mandatory `submit_task_result` routing frame), survive the caller's normal turn completion (`DONE`), merge VFS edits on completion if the caller is still live, and self-dispose when their `"task"` lifetime finishes.

---

## 3. Swarm paradigm (`@swarm`)

For multi-file tasks where parallel workers must coordinate against a shared verification suite, invoke `@swarm` (requires `macher-agent-skills`, `macher-agent-sandbox`, and `macher-agent-vfs`; `### ` below is `gptel`'s Markdown prompt prefix):

```markdown
### @swarm Implement the parser and formatter updates across two modules and verify the project's test suite passes
```

`@swarm` runs a **monitor-free peer-to-peer topology** — workers and a single verifier coordinate directly over the 4-verb protocol (`READY`, `DEFECT`, `APPROVED`, `ABORT`), while the harness itself provides deterministic liveness, deadlock detection, and async-pending guards in place of a polling monitor:

1. **Phase 1 — Preset discovery & JIT skill creation (`*skill-creator*`)**: `@swarm` holds zero file tools (`delegate_tasks_to_subagents` only). It first delegates to `*skill-creator*` to discover any matching project verification/domain preset and author a standalone composable just-in-time (JIT) swarm worker skill (`WORKER_PRESETS`) alongside `VERIFIER_PRESETS` (composing the discovered verification preset with `swarm-verifier`), applying any user-requested `model:` or `backend:` overrides (using a thin composable override skill for the verifier when needed).
   - **Strict worker vs verifier tool separation**: workers receive only minimal file tools plus `send_message`, `wait_for_message`, and `submit_task_result` — **never** project-wide test, build, lint, or verification runner tools — so workers cannot trigger false failures against isolated sibling sandboxes or stomp sibling files. Project-wide verification presets stay exclusively on `*verifier*`.
2. **Phase 2 — Single-batch Wave 1 (workers + `*verifier*`)**: dispatches all workers (`*worker-1*`, `*worker-2*`, ...) and `*verifier*` together in one `delegate_tasks_to_subagents` batch (one wave per turn, immediately parking in plain text on `[ASYNC HANDOFF]`). Every P2P-capable batch member automatically receives a `PEER ROSTER` directive listing its own buffer name and exact live batch siblings.
3. **Peer execution and 4-verb verification**:
   - Workers edit only their assigned files (optionally exchanging brief producer-to-consumer interface handoffs with a named sibling worker when instructed), send `READY <task-id>` to `*verifier*` (which syncs dirty VFS entries into `*verifier*`'s layer), confirm delivery did not return `"ERROR:"`, and suspend on `wait_for_message`.
   - `*verifier*` collects `READY` messages, runs the project's real verification tool (parking cleanly on `[ASYNC HANDOFF]` for long-running checks), and replies with targeted `DEFECT` messages to the responsible worker(s) — holding all `APPROVED` until the full verification suite passes with zero failures — or broadcasts `APPROVED` to every worker before calling `submit_task_result` with `PASSED: ...`.
   - Workers inspect sender attribution (`from *verifier*` vs a sibling handoff) and call `submit_task_result` only on `APPROVED` or `ABORT` from `*verifier*`, or on a harness deadlock/buffer error.
4. **Deterministic harness liveness and fail-fast guards**:
   - **Timeout deferral for long-running checks**: while any sibling in the batch is actively working (running a turn, executing a detached async CLI check, awaiting a child batch, draining queued pushes, or holding unread peer messages), waiting peers automatically re-arm `macher-agent-wait-message-timeout` (`120.0`s) instead of timing out prematurely.
   - **Debounced deadlock detection**: `macher-agent-deadlock-check-delay` (default `0.15`s) checks the batch whenever a peer starts waiting or exits; if zero siblings are actively working while live peers remain blocked on empty inboxes, all waiting peers are woken immediately with `"ERROR: Peer deadlock detected ..."` (naming exited siblings) so the wave fails fast.
   - **Async-pending guards**: both `submit_task_result` and empty-inbox `wait_for_message` return an immediate `"ERROR:"` if the caller still owns running detached CLIs, an active child batch, or undelivered queued pushes, preventing premature exits or self-deadlocks during background verification runs.
5. **Phase 3 — Bounded Wave 2 escalation**: if Wave 1 `*verifier*` reports `FAILED`, `@swarm` may escalate at most once (strict 2-wave cap): first invoking `*skill-creator-escalate*` in a separate turn (preserving the full worker protocol and verification preset plus any upgraded `model:` override), then launching Wave 2 in one batch with fresh buffer names (`*worker-1-w2*`, ..., `*verifier-w2*`) and the Wave 1 defects.

---

## 4. Hub-and-spoke (hierarchical delegation)

For large tasks that would saturate a single root context, delegate broad domains to intermediate manager subagents, which in turn delegate leaf subtasks and submit concise summaries upward (ancestor cycle detection prevents circular delegation back to a parent or ancestor buffer):

**Agent-side (`ptc_execution`):**

```elisp
;; Root delegates to domain managers
(delegate-tasks-to-subagents
 (vector
  (list :buffer_name "*frontend-manager*"
        :presets (vector "plan")
        :instructions "Coordinate navigation and layout updates across ui/ and report a summary.")
  (list :buffer_name "*backend-manager*"
        :presets (vector "plan")
        :instructions "Coordinate API and migration updates across server/ and report a summary.")))
```

---

## 5. Parallel waves with VFS semaphores

When a Wave 2 worker depends on a file produced by a Wave 1 worker, both can launch concurrently while the Wave 2 worker suspends on the target path with `wait_for_vfs_semaphore`.

> **VFS layer note**: `wait_for_vfs_semaphore` unlocks as soon as any worker writes that path in VFS and delivers the updated content text directly inside its tool return string (`=== NEW CONTENT ===`). It does **not** copy the writer's staged VFS entry into a sibling worker's isolated CoW VFS layer (use `send_message` / `wait_for_message` when peer VFS overlays must be synced), and it has no built-in timeout.

**Agent-side (`ptc_execution` — orchestrator launching Wave 1 & Wave 2):**

```elisp
;; Launch Wave 1 producer in background, then delegate Wave 2 consumer
(progn
  (execute-subagents
   (vector (list :buffer_name "*schema-builder*"
                 :presets (vector "schema-worker")
                 :instructions "Generate api/schema.json.")))
  (delegate-tasks-to-subagents
   (vector (list :buffer_name "*client-generator*"
                 :presets (vector "code-writer")
                 :instructions "Wait for api/schema.json via wait_for_vfs_semaphore, then generate client types from the returned schema."))))
```

**Agent-side (`ptc_execution` — inside `*client-generator*`):**

```elisp
;; Suspends until api/schema.json is created or modified in VFS; returns the new content text
(wait-for-vfs-semaphore "api/schema.json")
```

---

## 6. Do-while feedback loop (critic-refiner)

Pair a sticky producer (`:lifetime "parent-turn"`) with a read-only critic across rounds until approved.

> **Important**: Never place two `(delegate-tasks-to-subagents ...)` calls sequentially inside a single `ptc_execution` script. If the first batch exceeds 10s (`[ASYNC HANDOFF]`), the second call immediately fails with a single-active-batch error. Run each step in its own turn after the previous batch completes.

**Agent-side (`ptc_execution` — Turn 1, producer refines):**

```elisp
(delegate-tasks-to-subagents
 (vector (list :buffer_name "*producer*"
               :presets (vector "code-writer")
               :lifetime "parent-turn"
               :instructions "Refine auth.el addressing the critic's feedback.")))
```

**Agent-side (`ptc_execution` — Turn 2, after `*producer*` completes, critic reviews):**

```elisp
(delegate-tasks-to-subagents
 (vector (list :buffer_name "*critic*"
               :presets (vector "elisp-reviewer")
               :lifetime "parent-turn"
               :instructions "Review auth.el against the acceptance criteria; reply APPROVED or list defects.")))
```

### Programmatic refinement loop from Emacs Lisp

**Host Emacs Lisp** (drives a single sticky `'parent-turn` buffer across iterations and cleans it up when finished, since standalone Elisp dispatch has no parent turn end to sweep `'parent-turn` children automatically):

```elisp
(defun my-extract-a2a-text (results)
  "Extract the first result string from A2A dispatch RESULTS."
  (if (stringp results)
      results
    (let ((item (if (vectorp results) (aref results 0) (car results))))
      (cond
       ((stringp item) item)
       ((listp item)
        (or (plist-get item :error)
            (let ((p (plist-get item :payload)))
              (if (and (listp p) (plist-get p :payload))
                  (format "%s" (plist-get p :payload))
                (when p (format "%s" p))))
            (when-let* ((d (plist-get item :data))) (format "%s" d))
            (format "%s" item)))
       (t (format "%s" item))))))

(defun my-run-refiner-loop (buffer-name iteration max-iterations)
  "Iterate refinement in sticky BUFFER-NAME until APPROVED or MAX-ITERATIONS."
  (if (>= iteration max-iterations)
      (progn
        (when-let* ((b (get-buffer buffer-name))) (kill-buffer b))
        (message "Refinement stopped after %d iterations" max-iterations))
    (let ((payload (macher-agent-make-a2a-payload
                    :transit-type :root-to-subagent
                    :type 'TASK_DELEGATION
                    :task-id (format "refine-%d" iteration)
                    :payload (list :instructions (format "Refine draft iteration %d. Reply APPROVED when ready." iteration))
                    :metadata (list :buffer_name buffer-name
                                    :lifetime 'parent-turn
                                    :suppress-patch t))))
      (macher-agent-a2a-dispatch
       (list payload)
       (lambda (results)
         (let ((text (my-extract-a2a-text results)))
           (if (string-match-p "APPROVED" text)
               (progn
                 (when-let* ((b (get-buffer buffer-name))) (kill-buffer b))
                 (message "Refinement succeeded on iteration %d" iteration))
             (my-run-refiner-loop buffer-name (1+ iteration) max-iterations))))))))
```

---

## 7. Peer-to-peer and lateral communication

Concurrent workers can exchange messages and sync VFS state directly without routing through the parent orchestrator:

**Agent-side (`ptc_execution` — inside receiver worker):**

```elisp
;; Receiver suspends until a peer message arrives (timeout: `macher-agent-wait-message-timeout`, 120.0s)
(let ((msg (wait-for-message)))
  (submit-task-result (format "Received: %s" msg)))
```

**Agent-side (`ptc_execution` — inside sender worker):**

```elisp
;; Sender delivers directly by exact buffer name (non-blocking)
(send-message "*worker-receiver*" "Schema ready at shared/data-spec.json.")
```

Peer messaging runtime guarantees:

- **Automatic `PEER ROSTER` & sender attribution**: P2P-capable subagents inside a delegated batch automatically receive a `PEER ROSTER` directive naming themselves and their exact live batch siblings. Delivered messages include sender attribution (`SYSTEM: Message received from <sender>! Waking up.`) whether woken immediately or popped FIFO from `macher-agent-message-queue` (paired with `macher-agent-message-senders`).
- **Fuzzy batch-sibling resolution**: `send_message` trims stray whitespace, quotes, and backticks, and — when an exact live buffer is absent inside a live batch — uniquely resolves a matching live sibling by case-insensitive name, bare `*`-stripped stem, or `-w<N>` wave suffix. When resolution fails, the returned `"ERROR:"` string lists live and exited batch siblings so the sender can recover or fail fast.
- **Deferred wake & revision-guarded VFS sync**: delivery schedules a 0-second event-loop wake (never recursing on the sender's stack) and syncs dirty VFS entries from sender to recipient as `:peer` entries stamped with monotonic write revisions, preventing stale secondhand echoes from overwriting `:local` edits or newer `:peer` revisions.
- **Liveness deferral, deadlock detection, and async-pending guards**: `wait_for_message` re-arms `macher-agent-wait-message-timeout` (`120.0`s) while any batch sibling is actively working; triggers debounced deadlock detection (`macher-agent-deadlock-check-delay`, default `0.15`s) when peers wait or exit so true deadlocks wake immediately with `"ERROR: Peer deadlock detected ..."`; and refuses empty-inbox waits while the caller's own detached CLIs, active child batch, or queued push results are still pending.

---

## 8. Persistent specialist bots and Bot mode

Long-lived specialist buffers (`'session` lifecycle) retain warm conversation history, VFS state, and persona profiles across turns instead of being reaped after each task.

<img alt="BotMode" src="https://github.com/user-attachments/assets/2d928ebc-8241-44e1-9212-07d30b283151" />

```mermaid
sequenceDiagram
    participant Host as Host Elisp / Orchestrator
    participant Bot as Resident Specialist Bot (*db-expert*)

    Host->>Bot: macher-agent-add-subagent + unit-set-lifecycle('session)
    Bot->>Bot: Initialise skill profile and tools (idle, persistent)

    Host->>Bot: delegate_tasks_to_subagents("*db-expert*", "Review db/schema.sql")
    Bot->>Bot: Analyses schema with synced VFS
    Bot->>Host: submit_task_result("2 indexes recommended.")
    Note over Bot: Returns to idle (NOT disposed; history & VFS retained)

    Host->>Bot: delegate_tasks_to_subagents("*db-expert*", "Write the migration")
    Bot->>Bot: Continues with preserved conversation & VFS
    Bot->>Host: submit_task_result("Migration drafted.")
```

> **Delegated specialist vs P2P daemon loop**: Addressing a `'session` buffer via `delegate_tasks_to_subagents` (above) automatically preserves its `'session` lifecycle, conversation history, and VFS while returning each turn via `submit_task_result`. If instead you want a `'session` bot running a peer-messaging `wait_for_message` loop, start its initial turn with `execute_subagents` (or `macher-agent-trigger-buffer`) and have it reply via `send_message` — `send_message` does not start an idle buffer or push a routing frame for `submit_task_result`.

**Host Emacs Lisp** (run from a workspace buffer so the specialist inherits workspace VFS context):

```elisp
(defun my-setup-resident-specialist (name preset)
  "Create a persistent specialist bot buffer with `session' lifecycle."
  (let ((buf (macher-agent-add-subagent name (list preset) (current-buffer))))
    (macher-agent-unit-set-lifecycle buf 'session)
    buf))

;; 1. Create the persistent specialist once
(my-setup-resident-specialist "*resident-reviewer*" "elisp-reviewer")

;; 2. Address it from Elisp (or target "*resident-reviewer*" via `delegate_tasks_to_subagents`)
(macher-agent-trigger-buffer "*resident-reviewer*" "Review recent changes in auth.el.")
```

---

## 9. Context-preserving handoff (linear continuations)

When a long-running worker nears its context limit, it can write a concise handoff summary into the workspace VFS, delegate remaining work to a fresh continuation worker pointing to that summary file, and submit the final result once the continuation finishes so the exhausted `"task"` buffer is cleanly disposed.

**Agent-side (`ptc_execution`):**

```elisp
;; 1. Write progress summary to handoff-state.md in VFS
;;    (When `macher-agent-vfs-elisp-shims-mode' is t, use:
;;     `(write-region "Completed steps 1-3. Remaining: step 4 in parser.el." nil "handoff-state.md")')
(write-file-in-workspace
 "handoff-state.md"
 "Completed steps 1-3. Remaining: step 4 in parser.el.")

;; 2. Delegate remaining work and guard against [ASYNC HANDOFF]:
;;    NEVER call `submit-task-result' immediately on an [ASYNC HANDOFF] notice
;;    (the runtime rejects `submit_task_result' while background batches/CLIs are pending).
(let* ((res (delegate-tasks-to-subagents
             (vector (list :buffer_name "*continuation-worker*"
                           :presets (vector "code-writer")
                           :instructions "Read handoff-state.md and complete step 4."))))
       (first (car res)))
  (if (and (stringp first) (string-prefix-p "[ASYNC HANDOFF]" first))
      first
    (submit-task-result first)))
```

If step 2 returns `[ASYNC HANDOFF]`, the worker ends its turn in plain text (`parked`), waits for the pushed continuation result on the next turn, and then calls `(submit-task-result ...)` with the real answer.

For interactive user chats, `@compact` (in-place replacement of both the user-facing chat buffer and shadow wire buffer in one undoable step — preserving Org headers, Markdown `Local Variables:` footers, and unsent trailing drafts, and clearing Zero-Mem so saved `.org`/`.md` files persist the compacted session; requires `macher-agent-wire`; see [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory)) and `M-x macher-agent-branch-chat` (see [Triggers, UI, and Lifecycle](https://github.com/elij/macher-agent/wiki/Triggers-UI-and-Lifecycle#context-rewinding-and-branching)) achieve the same effect without spawning a separate worker.
