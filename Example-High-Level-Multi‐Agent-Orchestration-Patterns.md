A simple guide on multi-agent orchestration. The platform is largely generalised and focus has been on performance and flexibility rather than a specific approach.

**TODO**: out the box semaphore tool (modelled on [pipe](https://man7.org/linux/man-pages/man2/pipe.2.html)'s blocking) and self mark for reap/GC

---

### 1. [Traditional Parallel Subagent](https://github.com/elij/macher-agent/wiki/Example-subagents-in-parallel-(Traditional-subagent-pattern)) (Orchestrator-Worker / Fork-Join)

> A centralised pattern where an orchestrator divides work among isolated parallel processes and aggregates the results.

- A central payload is split into parallel fragments. Workers process these fragments in isolated buffers, which are then merged back into a single, cohesive state.
- Synchronous blocking from the orchestrator's perspective. The orchestrator halts execution until all parallel branches join before moving to the next stage.

Tools: `spawn_subagent`, `delegate_tasks_to_subagents`, `submit_task_result`


---

### 2. [Hierarchical Swarm](https://github.com/elij/macher-agent/wiki/Example-subagent-recursion-(Kimi-Agent-Swarm-Pattern)) (Hub-and-Spoke)

> A nested tree configuration that prevents context window saturation at the root layer by encapsulating work downstream.

- Directives flow downwards through nested layers of agents. Actionable file patches and text summaries resolve upwards layer-by-layer.
- Deeply nested blocking chains. Depth 0 blocks waiting on Depth 1; Depth 1 blocks waiting on Depth 2 etc.

Tools: `spawn_subagent`, `delegate_tasks_to_subagents`, `submit_task_result`


---

### 3. Parallel Execution in Waves (Dependency Graph)

> Staged pipeline execution where execution waves are gated by data dependencies.

- Data moves sequentially through cascading stages. The final output state of Wave 1 serves as the strictly required input state for Wave 2.
- Polling. Wave 2 triggers automatically the moment required data components from Wave 1 are added to the VFS.

`execute_subagents`, requires a custom tool used to poll the VFS for a semaphore

---

### 4. [Critic-Refiner Loop](https://github.com/elij/macher-agent/wiki/Example-subagent-recursion-(Kimi-Agent-Swarm-Pattern)) (Do-While Feedback)

> An iterative, dual-agent loop designed to continuously improve output quality based on strict criteria.

- Cyclic data flow. A producer agent writes an initial draft, a read-only critic agent evaluates the draft, and a critique payload is fed back into the producer's active context.

Tools: `spawn_subagent`, `delegate_tasks_to_subagents`, `submit_task_result`

---

### 5. Peer-to-Peer / Lateral Communication (Agent Teams)

> Decentralised teamwork where independent agents collaborate laterally without a central authority dictating actions.

- Data moves horizontally between independent workers through the VFS,  instead of reporting back to a master orchestrator.

Tools: `execute_subagents` and a tool to poll the VFS for new incoming messages

---

### 6. Handoffs (Sequential State Passing / Continuations)

A linear relay pattern where an agent terminates its execution and passes its state to a fresh instance to combat context window degradation.

- Complete context transfer. To eliminate context decay, an outgoing agent compresses its entire current state into durable artifacts and hands the baton off to a fresh, clean instance.
- Response/output not in context of the agent the user interacted with, completed agents not reaped in this workflow

Tools: `spawn_subagent`, and `execute_subagents`
