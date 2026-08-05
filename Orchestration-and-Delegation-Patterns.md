# Part 1: Orchestration and delegation patterns

## Fork-join parallel execution (traditional sub-agents)

### Problem statement
Complex engineering operations often require performing multiple independent tasks concurrently, such as auditing multiple source files, running parallel test suites, or generating distinct sub-components. In a single-threaded agent context, executing these tasks sequentially consumes excessive context space and slows overall execution. The fork-join pattern allows a primary orchestrator agent to split a workload into parallel fragments, dispatch isolated sub-agents to perform the work, block execution until all sub-agents report back, and aggregate the returned outputs into a single consolidated result.

### Interactive execution
In an interactive session, the orchestrator invokes `delegate_tasks_to_subagents`. The tool accepts an array of task definitions, each specifying a target buffer name and specific instructions (preset skill configurations are specified when spawning sub-agents via `execute_subagents` or `spawn_subagent`). Calling `delegate_tasks_to_subagents` blocks the orchestrator until every sub-agent completes its assigned task, returning a combined string containing the status and output of each worker.

```lisp
(delegate_tasks_to_subagents
 :tasks [(:buffer_name "*subagent-audit-auth*"
          :instructions "Analyse security implementation in auth.el.")
         (:buffer_name "*subagent-audit-db*"
          :instructions "Analyse query performance in database.el.")])
```

### Programmatic execution
Programmatically, the orchestrator leverages `macher-agent-execute-parallel` or `macher-agent-a2a-dispatch`. Tasks are dispatched using a point-to-point Agent-to-Agent (A2A) reducer pipeline (`macher-agent-a2a-pipeline-functions`). The legacy global event bus (`macher-agent-workspace-event-bus`) and event emitter (`macher-agent-emit`) have been completely removed in favour of direct callback closures.

Each task payload passes through the following pipeline steps:
1. `macher-agent-a2a-pipe--spawn-buffer`: Spawns the child sub-agent buffer and clones the parent Virtual File System context.
2. `macher-agent-a2a-pipe--insert-instructions`: Inserts task instructions into the child buffer.
3. `macher-agent-a2a-pipe--append-ptc-directive`: Appends Programmatic Tool Calling (PTC) prompt hints to `:hidden-directives` when PTC primitives are active.
4. `macher-agent-a2a-pipe--set-boot-directive`: Injects the initial request boot directive (`boot-directive`) into `:hidden-directives` if no prior response exists in the child buffer (verifying that the `gptel` `response` text property is absent).
5. `macher-agent-a2a-pipe--set-hidden-directive`: Accumulates all entries in `:hidden-directives`, joins them with double newlines (`\n\n`), and sets the buffer-local variable `macher-agent--hidden-subagent-directive`.
6. `macher-agent-a2a-pipe--bind-closure`: Binds a point-to-point lexical callback closure (`macher-agent--a2a-callback`) directly to the child buffer.
7. `macher-agent-a2a-pipe--transmit`: Transmits the request via `gptel-send`.

Directive instructions for task completion are embedded directly within the tool description of `submit_task_result` ("CRITICAL DIRECTIVE: You MUST use the `submit_task_result` tool...") rather than being hardcoded inside the pipeline functions. When a sub-agent completes its assigned work by calling `submit_task_result`, the bound `macher-agent--a2a-callback` executes directly, returning results to the orchestrator.

```elisp
(macher-agent-execute-parallel
 '((:buffer_name "*task-1*" :instructions "Process section 1")
   (:buffer_name "*task-2*" :instructions "Process section 2"))
 (lambda (results)
   (message "All parallel tasks completed: %s" results)))
```

### Parallel execution workflow
```mermaid
graph TD
    user --> |task| orchestrator
    orchestrator --> executor1
    orchestrator --> executor2
    orchestrator --> executor3
    orchestrator --> |answer| user
    executor1 --> orchestrator
    executor2 --> orchestrator
    executor3 --> orchestrator
```

## The fire-and-forget worker (background tasks)

### Problem statement
Certain tasks do not require synchronous result aggregation. Operations like background compilation, long-running static analysis, or independent log inspection should run without blocking the active user or primary orchestrator context. The fire-and-forget pattern dispatches tasks to isolated worker buffers and immediately returns control to the caller.

### Interactive execution
The active agent calls `execute_subagents` with an array of task objects. The tool converts each task definition to include `:background t` and dispatches them without waiting for response completion. The primary buffer remains unblocked, allowing the user or orchestrator to continue interactive execution immediately.

```lisp
(execute_subagents
 :tasks [(:buffer_name "*bg-linter*"
          :instructions "Run static analysis across codebase and log issues to linter.log.")
         (:buffer_name "*bg-indexer*"
          :instructions "Rebuild project symbol index in background.")])
```

### Programmatic execution
At the Emacs Lisp level, background tasks are initiated by passing a task specification plist containing `:background t` to `macher-agent-spawn-task`. The function registers a completion callback for background logging or notification while returning control instantly to the caller thread. Task response properties such as status and output data are extracted from the result plist using standard extraction functions (`(plist-get result :status)` and `(plist-get result :data)`).

```elisp
(macher-agent-spawn-task
 '(:buffer_name "*bg-task*"
   :instructions "Generate offline documentation index"
   :background t)
 (lambda (result)
   (message "Background task finished with status: %s, data: %s"
            (plist-get result :status)
            (plist-get result :data))))
```

## Hub-and-spoke (hierarchical delegation)

### Problem statement
When facing extensive multi-layered tasks, delegating all subtasks directly from a single root orchestrator causes prompt context window degradation. The hub-and-spoke pattern builds a hierarchical tree of agents. A top-level root agent delegates broad domain responsibilities to intermediate manager sub-agents, which in turn delegate focused tasks to downstream leaf workers. Work is encapsulated within lower tiers, keeping the root context clean.

### Interactive execution
An orchestrator creates intermediate manager sub-agents using `spawn_subagent`. Once created, each manager agent receives instructions to orchestrate its own child workers by calling `delegate_tasks_to_subagents`. Each manager aggregates outputs from its workers and submits a concise summary back to the root level.

```lisp
;; Step 1: Root orchestrator spawns area managers
(spawn_subagent :name "*frontend-manager*" :presets ["frontend-skill"])
(spawn_subagent :name "*backend-manager*" :presets ["backend-skill"])

;; Step 2: Frontend manager delegates tasks to leaf workers
(delegate_tasks_to_subagents
 :tasks [(:buffer_name "*ui-worker*" :instructions "Implement navigation component")
         (:buffer_name "*css-worker*" :instructions "Update layout styles")])
```

### Programmatic execution
Programmatically, hub-and-spoke hierarchies are constructed by nesting calls to `macher-agent-spawn-task` inside task completion callbacks. A root call spawns a manager task, whose callback spawns child tasks, aggregating child results before resolving the parent callback.

```elisp
(macher-agent-spawn-task
 '(:buffer_name "*module-manager*" :instructions "Orchestrate module construction")
 (lambda (manager-res)
   (macher-agent-spawn-task
    '(:buffer_name "*leaf-worker*" :instructions "Build module core logic")
    (lambda (worker-res)
      (message "Leaf worker completed: %s" worker-res)))))
```

## Parallel execution in waves (dependency graphs)

### Problem statement
Complex workflows often consist of distinct stages where tasks in a subsequent wave depend strictly on Virtual File System state or data produced during a prior wave. For example, code generation must finish before static analysis or test execution can begin. Staged pipeline execution enforces these dependencies across concurrent workers.

### Interactive execution
Wave 1 sub-agents are dispatched using `execute_subagents` to perform initial code generation or refactoring tasks. Concurrently or immediately afterwards, Wave 2 sub-agents are spawned and call `wait_for_vfs_semaphore` with a targeted resource path. `wait_for_vfs_semaphore` registers a closure callback directly into `macher-agent--pending-callbacks` and invokes `macher-agent--vfs-a2a-callback` with an `ACQUIRE_LOCK` payload. The point-to-point callback listener tracks the resource lock in `macher-agent--vfs-lock-table` and directly executes the registered callback when the lock is acquired, resuming Wave 2 execution without relying on a central event bus.

```lisp
;; Wave 1: Dispatched to create the interface schema
(execute_subagents
 :tasks [(:buffer_name "*schema-builder*"
          :instructions "Generate schema file at api/schema.json.")])

;; Wave 2: Sub-agent waits for VFS file mutation before generating client code
(wait_for_vfs_semaphore :path "api/schema.json")
```

## Do-while feedback loop (critic-refiner)

### Problem statement
Generating high-precision artefacts often requires iterative evaluation and refinement. A single prompt may fail to satisfy complex constraints or style guidelines. The do-while feedback pattern pairs a producer agent with a read-only critic agent in a loop. The producer generates or updates an artefact, the critic evaluates the artefact against quality criteria, and feedback is supplied back to the producer until requirements are satisfied or maximum iterations are reached.

### Interactive execution
The orchestrator uses `spawn_subagent` to initialise producer and critic sub-agent buffers. In each iteration, the orchestrator invokes `delegate_tasks_to_subagents` to send the current draft to the critic agent. If the critic identifies deficiencies, feedback is forwarded back to the producer agent in a follow-up delegation task. When quality standards are met, the producer submits the final output using `submit_task_result`.

```lisp
;; Step 1: Orchestrator delegates review task to critic sub-agent
(delegate_tasks_to_subagents
 :tasks [(:buffer_name "*critic-agent*"
          :instructions "Review code draft in buffer *producer-agent* against strict coding standards.")])

;; Step 2: Upon approval, producer finalises task
(submit_task_result :final_answer "Refinement complete and validated.")
```

### Programmatic execution
Programmatically, a feedback loop is implemented using a recursive Emacs Lisp function that calls `macher-agent-spawn-task`. The function inspects evaluation results and conditionally re-spawns refinement tasks until a termination predicate returns non-nil.

```elisp
(defun run-critic-refiner-loop (buffer-name iteration max-iterations)
  (when (< iteration max-iterations)
    (macher-agent-spawn-task
     `(:buffer_name ,buffer-name
       :instructions ,(format "Refine draft iteration %d based on feedback." iteration))
     (lambda (result)
       (if (string-match-p "APPROVED" (or (plist-get result :data) ""))
           (message "Refinement succeeded on iteration %d" iteration)
         (run-critic-refiner-loop buffer-name (1+ iteration) max-iterations))))))
```

## Peer-to-peer / lateral communication

### Problem statement
In decentralised agent architectures, independent workers need to coordinate and exchange data directly without routing every message back through a central orchestrator. Peer-to-peer communication reduces central prompt overhead and allows direct, autonomous collaboration across workers.

### Interactive execution
Multiple sub-agents are spawned concurrently using `execute_subagents`. Rather than returning results directly to the orchestrator, workers write shared state, intermediate data, or signalling flags to workspace files using `write_file_in_workspace`. Peer agents coordinate access using `wait_for_vfs_semaphore`, which registers a closure callback into `macher-agent--pending-callbacks` and invokes `macher-agent--vfs-a2a-callback` with an `ACQUIRE_LOCK` payload. The point-to-point lock listener manages resource allocation in `macher-agent--vfs-lock-table` and executes the pending callback directly upon lock acquisition, enabling peer-to-peer coordination without a central event bus.

```lisp
;; Peer worker 1 writes intermediate result to Virtual File System
(write_file_in_workspace
 :path "shared/data-spec.json"
 :content "{\"status\": \"ready\", \"payload\": [1, 2, 3]}")

;; Peer worker 2 waits for signalling artefact created by worker 1
(wait_for_vfs_semaphore :path "shared/data-spec.json")
```

## Context-preserving handoff (linear continuations)

### Problem statement
When an agent performs long sequential tasks, its conversation buffer grows large, leading to context window saturation, increased token costs, and degraded instruction following. Context-preserving handoff transfers operational control to a fresh sub-agent buffer while terminating the exhausted buffer, preserving continuity without context decay.

### Interactive execution
An active agent nearing context saturation writes a summary of current progress, open items, and environment state to workspace files. The agent then calls `spawn_subagent` or `execute_subagents` to launch a new continuation sub-agent supplied with the summary file path. Finally, the departing agent executes `mark_self_for_reap` to mark its own buffer for automatic cleanup.

```lisp
;; Launch continuation worker with state context
(spawn_subagent :name "*continuation-worker*" :presets ["elisp-expert"])

;; Mark active buffer for immediate termination upon turn completion
(mark_self_for_reap)
```

### Programmatic execution
Programmatically, context handoff is implemented by creating a new sub-agent buffer via `macher-agent-add-subagent`, setting the buffer-local variable `macher-agent--ready-to-reap` to `t` in the expiring buffer, and registering `macher-agent-post-response-reaper` in `gptel-post-response-functions` to clean up the buffer after the current response cycle completes.

```elisp
(defun perform-context-handoff (current-buf new-buf-name root context)
  (let ((next-buf (macher-agent-add-subagent new-buf-name nil (current-buffer) root context)))
    (with-current-buffer current-buf
      (setq-local macher-agent--ready-to-reap t)
      (add-hook 'gptel-post-response-functions #'macher-agent-post-response-reaper nil t))
    next-buf))
```
