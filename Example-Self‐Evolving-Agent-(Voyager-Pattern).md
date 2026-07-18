In this example a skill/preset is dynamically created and used in the instantiation of a subagent. A preset can be continuously evolved within the agent continuations.

```mermaid
graph TD
    user --> |task| orchestrator
    orchestrator --> |preset created by orchestrator| test-worker
```

[Voyager: An open-ended embodied agent with large language models.](https://arxiv.org/abs/2305.16291)


Use the `write_file_in_workspace` tool to create a file at the path `skills/test-worker/SKILL.md`. The format must be a markdown file starting with a YAML frontmatter block that specifies the name, description, and allowed-tools, followed by the system instructions. For example:


```markdown
---
name: "test-worker"
description: "A test worker preset for testing sub-agent submission."
allowed-tools:
- submit_task_result
---
You are a test sub-agent. Complete the task given to you and report back using the `submit_task_result` tool.
```

Once you have created this skill file:
1. Use the `spawn_subagent` tool to spawn a sub-agent buffer. Set the name to something like `*test-subagent*` and include `"test-worker"` in the presets array.
2. Use the `delegate_tasks_to_subagents` tool to assign a task to the sub-agent. In the task object, provide the buffer_name you just spawned, instructions (e.g., "Report that the system is working"), and set the presets array to `["test-worker"]`.
3. Wait for the sub-agent to execute and provide its result.