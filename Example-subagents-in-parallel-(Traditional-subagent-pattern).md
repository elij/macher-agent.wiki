`delegate_tasks_to_subagents` tool with 3 subagents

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