# Part 1: Orchestration and delegation patterns

## Fork-join parallel execution (traditional subagents)

### Problem statement
Complex engineering operations often require performing multiple independent tasks concurrently, such as auditing multiple source files, running parallel test suites, or generating distinct sub-components. In a single-threaded agent context, executing these tasks sequentially consumes excessive context space and slows overall execution. The fork-join pattern allows a primary orchestrator agent to split a workload into parallel fragments, dispatch isolated subagents to perform the work, block execution until all subagents report back, and aggregate the returned outputs into a single consolidated result.

### Interactive execution
In an interactive session, the orchestrator invokes `delegate_tasks_to_subagents`. The tool accepts an array of task definitions, each specifying a target buffer name, specific instructions, and optional skill presets through `:presets` per task. Calling `delegate_tasks_to_subagents` blocks the orchestrator until every subagent completes its assigned task, returning a combined string containing the status and output of each worker.

```lisp
(delegate_tasks_to_subagents
 :tasks [(:buffer_name "*subagent-audit-auth*"
          :instructions "Analyse security implementation in auth.el."
          :presets ["elisp-reviewer"])
         (:buffer_name "*subagent-audit-db*"
          :instructions "Analyse query performance in database.el."
          :presets ["elisp-reviewer"])])
```

### Programmatic execution
Programmatically, the orchestrator leverages `macher-agent-a2a-dispatch`. Tasks are dispatched using a point-to-point Agent-to-Agent (A2A) reducer pipeline (`macher-agent-a2a-pipeline-functions`). Direct lexical callback closures handle result routing.

Each task payload passes through the following pipeline steps:
1. `macher-agent-a2a-pipe--validate-routing`: Validates message routing paths, normalises target buffer names, and prevents circular routing loops.
2. `macher-agent-a2a-pipe--acquire-target`: Acquires existing subagent buffers or creates new ones from preset specifications, cloning the parent Virtual File System context.
3. `macher-agent-a2a-pipe--register-ownership`: Maps task identifiers and registers child buffers in global and workspace ownership registries.
4. `macher-agent-a2a-pipe--route-instructions`: Routes instruction text to target buffers or wakes suspended agent callbacks.
5. `macher-agent-a2a-pipe--bind-closure`: Registers a point-to-point callback closure in `macher-agent--pending-callbacks` and manages result aggregation.
6. `macher-agent-a2a-pipe--transmit`: Transmits the request through `gptel-send` or executes staged wake callbacks.

Directive instructions for task completion are embedded directly within the tool description of `submit_task_result` rather than being hardcoded inside the pipeline functions. When a subagent completes its assigned work by calling `submit_task_result`, the registered callback executes through `macher-agent-a2a-dispatch`, returning results to the orchestrator.

```elisp
(let ((payloads
       (list (macher-agent-make-a2a-payload
              :type 'SEND_MESSAGE
              :task-id "task-1"
              :payload (list :instructions "Process section 1")
              :metadata (list :buffer_name "*task-1*" :suppress-patch t))
             (macher-agent-make-a2a-payload
              :type 'SEND_MESSAGE
              :task-id "task-2"
              :payload (list :instructions "Process section 2")
              :metadata (list :buffer_name "*task-2*" :suppress-patch t)))))
  (macher-agent-a2a-dispatch
   payloads
   (lambda (results)
     (message "All parallel tasks completed: %s" results))))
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

## Persistent specialist bots and resident bot mode

### Problem statement
Standard subagent lifecycles spawn a fresh buffer for a task, execute the request, and terminate the buffer upon response submission. However, complex projects require persistent domain specialists (for example, a dedicated database architect, a code reviewer, or a test specialist) that maintain continuous conversation history, warm buffer caches, loaded tool sets, and distinct persona profiles over extended sessions. Spawning and tearing down buffers repeatedly introduces unnecessary initialisation overhead and causes loss of conversational continuity.

### Architecture of resident specialist bots
Resident bot mode creates long-lived, named specialist buffers. Each bot operates with:
1. **Dedicated profile and persona**: Configured with specific skill presets (`SKILL.md`), tailored system prompts (`gptel-system-prompt`), and scoped toolsets.
2. **Persistent local context**: Retains its own Virtual File System context and session history across multiple discrete requests.
3. **Event-driven message suspension**: When idle, the specialist bot calls `wait_for_message`, which suspends execution and registers the bot buffer name in `macher-agent--pending-callbacks`.
4. **Point-to-point dispatch without reaping**: Callers dispatch tasks to the resident bot using `send_message`. When the message arrives, `macher-agent-a2a-pipe--route-instructions` detects the waiting callback in `macher-agent--pending-callbacks`, wakes the suspended bot with the new instructions, and avoids killing the buffer after execution.
5. **Bidirectional routing stack**: The specialist bot manages incoming requests using the buffer-local routing stack (`macher-agent--routing-stack`). Calling `submit_task_result` pops the top routing frame and transmits an `ARTIFACT_UPDATE` payload back to the caller, after which the bot can return to waiting for the next message.

### Resident bot lifecycle and tool interaction

```mermaid
sequenceDiagram
    participant Orchestrator as Orchestrator / User
    participant Bot as Resident Specialist Bot (*db-expert*)
    
    Orchestrator->>Bot: spawn_subagent(:name "*db-expert*", :presets ["sql-specialist"])
    Bot->>Bot: Initialise skill profile and tools
    Bot->>Bot: wait_for_message() [Suspends execution]
    
    Orchestrator->>Bot: send_message(:buffer_name "*db-expert*", :message "Review schema in db/schema.sql")
    Note over Bot: Woken by A2A dispatch with message payload
    Bot->>Bot: Reads schema, analyses queries, executes tools
    Bot->>Orchestrator: submit_task_result(:final_answer "Schema validated: 2 indexes recommended.")
    
    Bot->>Bot: wait_for_message() [Suspends for next task]
```

### Interactive execution with wait_for_message and send_message

1. **Spawning the resident specialist**:
   The orchestrator spawns a named specialist bot configured with the required skill preset:

```lisp
(spawn_subagent
 :name "*specialist-tester*"
 :presets ["elisp-tester"])
```

2. **Suspending the specialist to await tasks**:
   Inside the `*specialist-tester*` buffer, the bot invokes `wait_for_message` when it is ready to receive instructions:

```lisp
(wait_for_message)
```

3. **Dispatching instructions from a peer or orchestrator**:
   Any active agent buffer sends instructions to the waiting specialist using `send_message`:

```lisp
(send_message
 :buffer_name "*specialist-tester*"
 :message "Run regression tests on the new authentication module and report failures.")
```

4. **Responding and returning to idle state**:
   Upon completing the analysis, the specialist submits its report:

```lisp
(submit_task_result
 :final_answer "All 14 unit tests passed successfully.")
```

The specialist bot then invokes `wait_for_message` again to await subsequent tasks.

### Programmatic resident bot implementation

Programmatically, resident specialist bots are created and managed using Emacs Lisp functions:

```elisp
;; Step 1: Initialise a resident specialist bot buffer with a persistent profile
(defun my-setup-resident-specialist (name preset)
  "Create and configure a named resident specialist bot."
  (let ((buf (macher-agent-add-subagent name (list preset) (current-buffer))))
    (with-current-buffer buf
      ;; Mark as persistent resident buffer (prevent auto-reaping)
      (setq-local macher-agent--is-background t)
      (setq-local macher-agent--is-ephemeral nil)
      (setq-local macher-agent--ready-to-reap nil))
    buf))

;; Step 2: Send a message to a resident specialist and handle the response
(defun my-send-task-to-specialist (specialist-buf-name instructions callback)
  "Dispatch INSTRUCTIONS to SPECIALIST-BUF-NAME and invoke CALLBACK with the result."
  (let* ((task-id (format "task-%s" (macher-agent--generate-uuid)))
         (payload (macher-agent-make-a2a-payload
                   :type 'SEND_MESSAGE
                   :task-id task-id
                   :payload (list :instructions instructions)
                   :message (list :instructions instructions)
                   :target specialist-buf-name
                   :metadata (list :buffer_name specialist-buf-name
                                   :background t
                                   :suppress-patch t))))
    ;; Dispatch message directly through the A2A pipeline
    (macher-agent-a2a-dispatch
     (list payload)
     (lambda (results)
       (when (functionp callback)
         (funcall callback (aref results 0)))))))

;; Usage example:
(my-setup-resident-specialist "*resident-reviewer*" "elisp-reviewer")
(my-send-task-to-specialist
 "*resident-reviewer*"
 "Review pull request diff in buffer *pr-diff*"
 (lambda (result)
   (message "Specialist review completed: %s" (plist-get result :payload))))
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
At the Emacs Lisp level, background tasks are initiated using `macher-agent-a2a-dispatch` with task payloads marked with `:background t`. The dispatcher registers a completion callback for background logging or notification while returning control instantly to the caller thread. Task response properties such as status and payload data are extracted from the result property list using standard extraction functions (`(plist-get result :status)` and `(plist-get result :payload)`).

```elisp
(let* ((task-id (format "bg-task-%04x" (random #xffff)))
       (payload (macher-agent-make-a2a-payload
                 :type 'SEND_MESSAGE
                 :task-id task-id
                 :payload (list :instructions "Generate offline documentation index")
                 :metadata (list :buffer_name "*bg-task*"
                                 :background t
                                 :suppress-patch t))))
  (macher-agent-a2a-dispatch
   (list payload)
   (lambda (results)
     (let ((res (aref results 0)))
       (message "Background task finished with status: %s, payload: %s"
                (plist-get res :status)
                (plist-get res :payload))))))
```

## Hub-and-spoke (hierarchical delegation)

### Problem statement
When facing extensive multi-layered tasks, delegating all subtasks directly from a single root orchestrator causes prompt context window degradation. The hub-and-spoke pattern builds a hierarchical tree of agents. A top-level root agent delegates broad domain responsibilities to intermediate manager subagents, which in turn delegate focused tasks to downstream leaf workers. Work is encapsulated within lower tiers, keeping the root context clean.

### Interactive execution
An orchestrator creates intermediate manager subagents using `spawn_subagent`. Once created, each manager agent receives instructions to orchestrate its own child workers by calling `delegate_tasks_to_subagents`. Each manager aggregates outputs from its workers and submits a concise summary back to the root level.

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
Programmatically, hub-and-spoke hierarchies are constructed by nesting dispatches through `macher-agent-a2a-dispatch` inside task completion callbacks. A root call dispatches a manager task, whose callback dispatches child tasks, aggregating child results before resolving the parent callback.

```elisp
(let* ((mgr-payload
        (macher-agent-make-a2a-payload
         :type 'SEND_MESSAGE
         :task-id "manager-task"
         :payload (list :instructions "Orchestrate module construction")
         :metadata (list :buffer_name "*module-manager*"
                         :presets '("module-manager")))))
  (macher-agent-a2a-dispatch
   (list mgr-payload)
   (lambda (manager-res)
     (let* ((leaf-payload
             (macher-agent-make-a2a-payload
              :type 'SEND_MESSAGE
              :task-id "leaf-task"
              :payload (list :instructions "Build module core logic")
              :metadata (list :buffer_name "*leaf-worker*"))))
       (macher-agent-a2a-dispatch
        (list leaf-payload)
        (lambda (worker-res)
          (message "Leaf worker completed: %s" worker-res)))))))
```

## Parallel execution in waves (dependency graphs)

### Problem statement
Complex workflows often consist of distinct stages where tasks in a subsequent wave depend strictly on Virtual File System state or data produced during a prior wave. For example, code generation must finish before static analysis or test execution can begin. Staged pipeline execution enforces these dependencies across concurrent workers.

### Interactive execution
Wave 1 subagents are dispatched using `execute_subagents` to perform initial code generation or modification tasks. Concurrently or immediately afterwards, Wave 2 subagents are spawned and call `wait_for_vfs_semaphore` with a targeted resource path. `wait_for_vfs_semaphore` registers a change notification listener closure directly into `macher-agent--pending-callbacks` for the monitored file or buffer. When Wave 1 creates or modifies the target resource in the Virtual File System, the notification triggers, executing the pending callback with the updated content preview and resuming Wave 2 execution.

```lisp
;; Wave 1: Dispatched to create the interface schema
(execute_subagents
 :tasks [(:buffer_name "*schema-builder*"
          :instructions "Generate schema file at api/schema.json.")])

;; Wave 2: Subagent waits for Virtual File System file mutation before generating client code
(wait_for_vfs_semaphore :path "api/schema.json")
```

## Do-while feedback loop (critic-refiner)

### Problem statement
Generating high-precision artefacts often requires iterative evaluation and refinement. A single prompt may fail to satisfy complex constraints or style guidelines. The do-while feedback pattern pairs a producer agent with a read-only critic agent in a loop. The producer generates or updates an artefact, the critic evaluates the artefact against quality criteria, and feedback is supplied back to the producer until requirements are satisfied or maximum iterations are reached.

### Interactive execution
The orchestrator uses `spawn_subagent` to initialise producer and critic subagent buffers. In each iteration, the orchestrator invokes `delegate_tasks_to_subagents` to send the current draft to the critic agent. If the critic identifies deficiencies, feedback is forwarded back to the producer agent in a follow-up delegation task. When quality standards are met, the producer submits the final output using `submit_task_result`.

```lisp
;; Step 1: Orchestrator delegates review task to critic subagent
(delegate_tasks_to_subagents
 :tasks [(:buffer_name "*critic-agent*"
          :instructions "Review code draft in buffer *producer-agent* against strict coding standards.")])

;; Step 2: Upon approval, producer finalises task
(submit_task_result :final_answer "Refinement complete and validated.")
```

### Programmatic execution
Programmatically, a feedback loop is implemented using a recursive Emacs Lisp function that dispatches payloads through `macher-agent-a2a-dispatch`. The function inspects evaluation results and conditionally re-dispatches refinement tasks until a termination predicate returns non-nil.

```elisp
(defun run-critic-refiner-loop (buffer-name iteration max-iterations)
  (when (< iteration max-iterations)
    (let ((payload (macher-agent-make-a2a-payload
                    :type 'SEND_MESSAGE
                    :task-id (format "refine-%d" iteration)
                    :payload (list :instructions (format "Refine draft iteration %d based on feedback." iteration))
                    :metadata (list :buffer_name buffer-name
                                    :suppress-patch t))))
      (macher-agent-a2a-dispatch
       (list payload)
       (lambda (results)
         (let ((result (aref results 0)))
           (if (string-match-p "APPROVED" (or (plist-get result :payload) ""))
               (message "Refinement succeeded on iteration %d" iteration)
             (run-critic-refiner-loop buffer-name (1+ iteration) max-iterations))))))))
```

## Peer-to-peer and lateral communication

### Problem statement
In decentralised agent architectures, independent specialist workers need to coordinate, pass messages, and exchange data directly without routing every communication turn through a central orchestrator. Direct lateral communication reduces central prompt overhead and allows specialist agents to collaborate autonomously.

### Interactive execution
Specialist agents communicate laterally through two complementary mechanisms:

1. **Direct message passing**: Agents send messages to resident specialist buffers using `send_message`. Target bots waiting on `wait_for_message` are woken immediately with the delivered payload.
2. **Shared state synchronisation**: Workers write intermediate artefacts, configuration schemas, or shared state to workspace files using `write_file_in_workspace`. Peer agents coordinate access using `wait_for_vfs_semaphore`, which registers a change notification listener into `macher-agent--pending-callbacks` for the monitored path. When the resource is created or modified in the Virtual File System, the notification triggers and executes the pending callback directly, resuming the waiting agent.

```lisp
;; Peer worker 1 writes intermediate result to the Virtual File System
(write_file_in_workspace
 :path "shared/data-spec.json"
 :content "{\"status\": \"ready\", \"payload\": [1, 2, 3]}")

;; Peer worker 2 waits for signalling artefact created by worker 1
(wait_for_vfs_semaphore :path "shared/data-spec.json")

;; Peer worker 1 notifies specialist bot directly
(send_message
 :buffer_name "*specialist-processor*"
 :message "Input data ready at shared/data-spec.json. Begin ingestion.")
```

## Context-preserving handoff (linear continuations)

### Problem statement
When an agent performs long sequential tasks, its conversation buffer grows large, leading to context window saturation, increased token costs, and degraded instruction following. Context-preserving handoff transfers operational control to a fresh subagent buffer while terminating the exhausted buffer, preserving continuity without context decay.

### Interactive execution
An active agent nearing context saturation writes a summary of current progress, open items, and environment state to workspace files. The agent then calls `spawn_subagent` to launch a new continuation subagent supplied with the summary file path. Calling `submit_task_result` with suppress-patch or ephemeral metadata automatically marks the exhausted buffer as ready to reap upon turn completion.

```lisp
;; Launch continuation worker with state context
(spawn_subagent :name "*continuation-worker*" :presets ["elisp-expert"])

;; Submit final answer and finish turn
(submit_task_result :final_answer "Handoff state prepared in state.txt.")
```

### Programmatic execution
Programmatically, context handoff is implemented by creating a new subagent buffer through `macher-agent-add-subagent`, setting the buffer-local variable `macher-agent--ready-to-reap` to `t` in the expiring buffer, and registering `macher-agent-post-response-reaper` in `gptel-post-response-functions` to clean up the buffer after the current response cycle completes.

```elisp
(defun perform-context-handoff (current-buf new-buf-name root context)
  (let ((next-buf (macher-agent-add-subagent new-buf-name nil (current-buffer) root context)))
    (with-current-buffer current-buf
      (setq-local macher-agent--ready-to-reap t)
      (add-hook 'gptel-post-response-functions #'macher-agent-post-response-reaper nil t))
    next-buf))
```
