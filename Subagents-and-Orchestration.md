# Subagents and Orchestration

Every agent buffer in `macher-agent` runs as a `macher-agent-unit` with an isolated Copy-on-Write VFS clone and one of three lifetimes:

- **`"task"`** (default for delegated workers): one-shot; disposed and reaped automatically on completion or failure.
- **`"parent-turn"`**: sticky/reusable across multiple rounds with preserved conversation and VFS; automatically reaped when the parent finishes its turn.
- **`'session`**: persistent buffer (user chat buffers and long-lived specialist bots); survives across turns until explicitly closed.

## Orchestration tools at a glance

| Tool | Model | VFS behaviour |
| --- | --- | --- |
| `delegate_tasks_to_subagents` | Single active batch per caller; 10s sync-then-async wire push (no polling) | Clones parent VFS; merges child diffs back on submission |
| `execute_subagents` | Fire-and-forget independent background sub-agents; returns immediately | Clones parent VFS; merges child diffs on completion if parent is live |
| `spawn_subagent` | Creates a named sub-agent buffer with optional presets | Clones parent VFS |
| `submit_task_result` | Completes a delegated task and delivers output back to caller | Triggers VFS merge back to parent |
| `send_message` | Non-blocking P2P delivery to another live agent buffer | Syncs sender VFS changes to recipient |
| `wait_for_message` | Suspends until a peer message arrives (bounded by `macher-agent-wait-message-timeout`) | Receives peer-synced VFS |
| `wait_for_vfs_semaphore` | Suspends until a workspace file/buffer is created or modified | Wakes with updated VFS resource |

---

## 1. Fork-join parallel execution (`delegate_tasks_to_subagents`)

Split independent subtasks across concurrent workers and collect all results back into the orchestrator.

- If all workers finish within `macher-agent-async-handoff-timeout` (`10.0s`), results return **inline**.
- If the batch takes longer, the tool returns `[ASYNC HANDOFF]`; the orchestrator can perform unrelated work or finish its turn in plain text (`parked`), and the merged results are pushed back automatically via a wire-only continuation turn (preserving active inline `@skills`).
- Only one delegated batch may run (or have an undelivered queued `:batch` push) per caller at a time.

```elisp
;; Inside ptc_execution (pass a vector of task plists)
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
     (message "All parallel tasks completed: %s" results))))
```

---

## 2. Fire-and-forget background workers (`execute_subagents`)

Use `execute_subagents` when you want independent background work (log indexing, background audit, side-effect tasks) that should **not** block the caller, occupy `active-batch`, park the caller, or push a continuation turn back:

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

Background workers run with `:background t` (no window focus steal and no mandatory `submit_task_result` frame), survive the caller's normal `DONE`, merge VFS edits on completion if the caller is still live, and self-dispose when their `"task"` lifetime finishes.

---

## 3. Swarm paradigm (`@swarm`)

For multi-file coding tasks where workers must coordinate against a real build/test suite, invoke `@swarm`:

```markdown
### @swarm Implement the parser refactor across lexer.rs and ast.rs and ensure cargo test passes
```

How `@swarm` works:

1. **Phase 1**: Consults `*skill-creator*` to build a composable JIT swarm worker skill and resolve `WORKER_PRESETS` and `VERIFIER_PRESETS`.
2. **Phase 2**: Dispatches workers (`*worker-1*`, `*worker-2*`, ...), a `*verifier*` (`swarm-verifier`), and a `*monitor*` (`swarm-monitor`) concurrently in a single batch.
3. Workers edit disjoint files and send `READY <task-id>` to `*verifier*` via `send_message`, then suspend on `wait_for_message`.
4. `*verifier*` receives peer-synced VFS changes, runs build/test commands, and replies `DEFECT` or `APPROVED`.
5. `*monitor*` checks live health via `swarm_watch` and nudges stalled members via `swarm_nudge`.
6. If Wave 1 fails, `@swarm` can escalate to Wave 2 with fresh buffers and defect context.

---

## 4. Hub-and-spoke (hierarchical delegation)

For large tasks that would saturate a single root context, delegate broad domains to intermediate manager sub-agents, which in turn delegate leaf subtasks and submit concise summaries upward (`OwnerAcyclic` prevents circular delegation back to ancestors):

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

When Wave 2 depends on a file produced by Wave 1, workers can launch concurrently and synchronise on the target VFS path with `wait_for_vfs_semaphore`:

```elisp
;; Wave 1 worker writes api/schema.json in background
(execute-subagents
 (vector (list :buffer_name "*schema-builder*"
               :presets (vector "schema-worker")
               :instructions "Generate api/schema.json.")))

;; Wave 2 worker suspends until api/schema.json is created or modified in VFS
(wait-for-vfs-semaphore "api/schema.json")
```

---

## 6. Do-while feedback loop (critic-refiner)

Pair a sticky producer (`:lifetime "parent-turn"`) with a read-only critic across rounds until approved:

```elisp
;; Round N: producer refines with preserved conversation & VFS; critic reviews
(delegate-tasks-to-subagents
 (vector (list :buffer_name "*producer*"
               :presets (vector "code-writer")
               :lifetime "parent-turn"
               :instructions "Refine auth.el addressing the critic's feedback.")))

(delegate-tasks-to-subagents
 (vector (list :buffer_name "*critic*"
               :presets (vector "elisp-reviewer")
               :lifetime "parent-turn"
               :instructions "Review auth.el against the acceptance criteria; reply APPROVED or list defects.")))
```

Programmatically from Emacs Lisp:

```elisp
(defun my-run-critic-refiner-loop (buffer-name iteration max-iterations)
  (when (< iteration max-iterations)
    (let ((payload (macher-agent-make-a2a-payload
                    :transit-type :root-to-subagent
                    :type 'TASK_DELEGATION
                    :task-id (format "refine-%d" iteration)
                    :payload (list :instructions (format "Refine draft iteration %d." iteration))
                    :metadata (list :buffer_name buffer-name
                                    :lifetime 'parent-turn
                                    :suppress-patch t))))
      (macher-agent-a2a-dispatch
       (list payload)
       (lambda (results)
         (let* ((res (if (vectorp results) (aref results 0) (car results)))
                (text (macher-agent--extract-a2a-result-string res)))
           (if (string-match-p "APPROVED" text)
               (message "Refinement succeeded on iteration %d" iteration)
             (my-run-critic-refiner-loop buffer-name (1+ iteration) max-iterations))))))))
```

---

## 7. Peer-to-peer and lateral communication

Concurrent workers can exchange messages and sync VFS state directly without routing through the parent orchestrator:

```elisp
;; Receiver worker suspends until a message arrives
(let ((msg (wait-for-message)))
  (submit-task-result (format "Received: %s" msg)))

;; Sender worker delivers directly by exact buffer name (does not block)
(send-message "*worker-receiver*" "Schema ready at shared/data-spec.json.")
```

Peer delivery is deferred onto a 0-second event-loop wake (never recursing on the sender's stack) and automatically syncs dirty VFS entries from sender to recipient.

---

## 8. Persistent specialist bots and Bot mode

Long-lived specialist buffers retain warm conversation history, VFS state, and persona profiles across turns instead of being reaped after each task.

<img alt="BotMode" src="https://github.com/user-attachments/assets/2d928ebc-8241-44e1-9212-07d30b283151" />

```mermaid
sequenceDiagram
    participant Orchestrator as Orchestrator / User
    participant Bot as Resident Specialist Bot (*db-expert*)

    Orchestrator->>Bot: spawn_subagent("*db-expert*", ["sql-specialist"])
    Bot->>Bot: Initialise skill profile and tools
    Bot->>Bot: wait_for_message() [Suspends]

    Orchestrator->>Bot: send_message("*db-expert*", "Review db/schema.sql")
    Note over Bot: Woken via deferred A2A wake with peer-synced VFS
    Bot->>Bot: Analyses schema
    Bot->>Orchestrator: submit_task_result("2 indexes recommended.")

    Bot->>Bot: wait_for_message() [Suspends for next task]
```

Programmatically creating a persistent `'session` specialist buffer:

```elisp
(defun my-setup-resident-specialist (name preset)
  "Create a persistent specialist bot buffer with `session' lifecycle."
  (let ((buf (macher-agent-add-subagent name (list preset) (current-buffer))))
    (macher-agent-unit-set-lifecycle buf 'session)
    buf))

(my-setup-resident-specialist "*resident-reviewer*" "elisp-reviewer")
```

---

## 9. Context-preserving handoff (linear continuations)

When a long-running worker nears its context limit, it can write a concise handoff summary into the workspace VFS, spawn a fresh continuation worker pointing to that summary file, and submit its current task so the exhausted `"task"` buffer is cleanly disposed:

```elisp
;; Inside a worker nearing context saturation:
;; 1. Write progress summary to handoff-state.md in VFS
(write-region "Completed steps 1-3. Remaining: step 4 in parser.el." nil "handoff-state.md")

;; 2. Delegate remaining work to a fresh worker (or return handoff path to orchestrator)
(let ((final (delegate-tasks-to-subagents
              (vector (list :buffer_name "*continuation-worker*"
                            :presets (vector "code-writer")
                            :instructions "Read handoff-state.md and complete step 4.")))))
  (submit-task-result (car final)))
```

For interactive user chats, `@compact` (in-place wire replacement) and `M-x macher-agent-branch-chat` achieve the same effect without spawning a separate worker.
