In this example a recursive chain created

```mermaid
graph TD
    user --> |task| depth0
    depth0 --> depth1
    depth1 --> depth2
    depth2 --> depth3
    depth0 --> |answer| user
    depth1 --> depth0
    depth2 --> depth1
    depth3 --> depth2
```

[Kimi Agent Swarm ](https://www.kimi.com/blog/agent-swarm)

Minimal example to reproduce. Typically would involve creating skills on the VFS dynamically.

*Depths > 2 only possible after 0.8.0.40 where tail calls are flattened and the recursion limit is removed*

**Prompt**

```
TASK: Remaining Steps: 5, Current Value: 0, Next Value: 1
```

**SKILL.md**

```
---
name: "fibonacci"
description: "A linear recursive compute node that passes state forward."
allowed-tools:
  - spawn_subagent
  - delegate_tasks_to_subagents
  - submit_task_result
  - eval_elisp
---
You are a node in a linear, asynchronous recursive chain. Your job is to compute the Fibonacci sequence by stepping forward and passing the state to a SINGLE child.

You will receive your context in your prompt exactly like this:
"TASK: Remaining Steps: [N], Current Value: [A], Next Value: [B]"

CRITICAL INSTRUCTIONS:
1. Parse your `[N]`, `[A]`, and `[B]` values from the prompt.
2. If `Remaining Steps` is exactly 0:
   - DO NOT spawn children.
   - You are the final node. Immediately use `submit_task_result` to return the `Current Value` [A].
3. If `Remaining Steps` is > 0:
   - Calculate your child's parameters:
     - New Remaining Steps = [N] - 1
     - New Current Value = [B]
     - New Next Value = [A] + [B]
   - Use `spawn_subagent` to spawn EXACTLY ONE child. You MUST use the preset `["fibonacci"]`. Give it a unique name (e.g., "fib-node-[New Remaining Steps]").
   - Use `delegate_tasks_to_subagents` to trigger the child. Pass the exact string: 
     "TASK: Remaining Steps: [New Remaining Steps], Current Value: [New Current Value], Next Value: [New Next Value]"
   - The framework will automatically suspend your execution. 
4. When your execution resumes, your child will have returned a final integer. You must take that exact integer and pass it back up the chain by calling `submit_task_result`. Do not modify the integer.
```