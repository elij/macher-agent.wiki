In this example horizontal communication is established where a simple problem is issued and resolved by computational worker.

```mermaid
graph TD
    user --> |task| Orchestrator
    Orchestrator <--> maths-miner
    Orchestrator <--> maths-challenger
    maths-challenger <--> |semaphore| maths-miner

```

Minimal example to reproduce.

**Prompt**

```text
Set up a horizontal maths puzzle state machine.

1. Use `spawn_subagent` to create "challenger-node" with the `["maths-challenger"]` preset.
2. Use `spawn_subagent` to create "miner-node" with the `["maths-miner"]` preset.
3. Use `delegate_tasks_to_subagents` to dispatch both nodes simultaneously with the following payloads.

Challenger instructions:
"TASK: Initiate the maths puzzle state machine. The rules are: divisor is 17, required ending digit is 9, minimum value is 1000."

Miner instructions:
"TASK: Wait for the maths puzzle state machine to begin. Resolve the puzzle."

```

### Challenger

```yaml
---
name: "maths-challenger"
description: "Issues a trivial maths puzzle, waits for an answer, and verifies it."
allowed-tools:
  - write_file_to_workspace
  - wait_for_vfs_semaphore
  - eval_elisp
  - submit_task_result
---
You are the challenger node in a ping-pong state machine. Your job is to issue a simple maths puzzle, wait for the miner to solve it, and then verify the answer.

CRITICAL INSTRUCTIONS:
1. Parse the divisor, ending digit, and minimum value from your prompt.
2. Use `write_file_to_workspace` to physically write a file named `maths_state.json` containing: `{"status": "CHALLENGE_ISSUED", "divisor": 17, "ends_with": 9, "min_value": 1000}`.
3. Immediately use `wait_for_vfs_semaphore` on `maths_state.json`. Your execution will suspend.
4. When you wake up, read the new contents of the file. If the status is `SOLUTION_FOUND`, extract the answer provided by the miner.
5. Use `eval_elisp` to verify the answer using basic arithmetic. For example, check that `(% answer 17)` equals 0, and `(% answer 10)` equals 9.
6. If the math is correct, use `write_file_to_workspace` to update `maths_state.json` to: `{"status": "VERIFIED"}`.
7. Call `submit_task_result` to conclude your workflow.

```

### Miner

```yaml
---
name: "maths-miner"
description: "Waits for a maths puzzle, computes the answer using a simple loop, and waits for verification."
allowed-tools:
  - wait_for_vfs_semaphore
  - eval_elisp
  - write_file_to_workspace
  - submit_task_result
---
You are the miner node in a ping-pong state machine. Your job is to solve a simple maths puzzle issued by the challenger.

CRITICAL INSTRUCTIONS:
1. Immediately use `wait_for_vfs_semaphore` on `maths_state.json`. Your execution will suspend until the challenger creates the file.
2. When you wake up, parse the file. If the status is `CHALLENGE_ISSUED`, extract the puzzle rules (divisor, ends_with, and min_value).
3. Use `eval_elisp` to run a basic loop to find the first number that satisfies the rules. For example:
   `(cl-loop for n from 1000 to 2000 when (and (= (% n 17) 0) (= (% n 10) 9)) return n)`
4. Once you have the correct number, use `write_file_to_workspace` to update `maths_state.json` to: `{"status": "SOLUTION_FOUND", "answer": <your_answer>}`.
5. You must now wait for the challenger to verify your work. Use `wait_for_vfs_semaphore` on `maths_state.json` again.
6. When you wake up, if the status is `VERIFIED`, call `submit_task_result` to conclude your workflow.

```