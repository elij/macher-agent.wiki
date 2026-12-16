# PTC and Advanced Workflows

Programmatic Tool Calling (PTC), recursive agent swarms, Elisp state-machine graphs, and automated evaluations.

---

## Programmatic Tool Calling (`ptc_execution`)

Executing chained tool calls through a language model normally requires one HTTP round-trip per step, inflating latency and token usage. With `ptc_execution`, the agent runs an Emacs Lisp orchestration script inside an isolated, cooperatively yielding sandbox (`macher-agent-sandbox`). Loops, filtering, and parallel subagent dispatches happen in a single turn, returning only the distilled result.

<p align="center" width="100%"><img alt="PTC" src="https://github.com/user-attachments/assets/299b08c8-0d22-46e9-acee-fc2b631c5d30" /></p>

### Enabling PTC primitives in `SKILL.md`

Declare `ptc_execution` in `allowed-tools` and list the tool primitives callable from Elisp under `ptc-primitives` (underscore names are exposed as hyphenated Elisp functions inside the sandbox):

```markdown
---
name: "orchestrator-skill"
description: "An agent skill configured for programmatic tool calling primitives."
allowed-tools:
  - ptc_execution
ptc-primitives:
  - spawn_subagent
  - delegate_tasks_to_subagents
  - read_file_in_workspace
boot-directive: "Perform initial workspace checks before executing instructions."
---
You are an orchestrator agent responsible for coordinating workspace tasks.
```

When PTC primitives are active, `macher-agent-sandbox-append-ptc-to-transmission` appends usage hints automatically to the outgoing directive.

### Calling primitives inside `ptc_execution`

Standard Emacs Lisp constructs (`let*`, `mapcar`, `dolist`, `cl-loop`, string helpers, etc.) compose directly with async tool primitives. Array arguments such as `delegate-tasks-to-subagents` tasks and `:presets` take vectors (`(vector ...)` or `[...]`).

**Parallel subagent delegation in one turn:**

```elisp
(:name "ptc_execution"
 :args (:script "(let* ((fr-agent (spawn-subagent \"France Expert\" nil))
       (es-agent (spawn-subagent \"Spain Expert\" nil))
       (results (delegate-tasks-to-subagents
                 (vector
                  (list :buffer_name fr-agent :instructions \"What is the capital of France?\")
                  (list :buffer_name es-agent :instructions \"What is the capital of Spain?\")))))
  (format \"Aggregated Results:\\n%s\" results))"))
```

<p align="center" width="100%"><img alt="PTC-execution" src="https://github.com/user-attachments/assets/bac858ef-61e0-439f-87ee-9b950d30ebe3" /></p>

**Dynamic fan-out over workspace files:**

```elisp
(let* ((listing (list-directory-in-workspace "" "" ""))
       (lines (split-string listing "\n"))
       (file-lines
        (cl-loop for line in lines
                 when (string-prefix-p "file: " line)
                 collect (substring line 6)))
       (agent-count (length file-lines))
       (agent-names (cl-loop for i from 0 below agent-count
                             collect (format "agent-%d" i)))
       (tasks
        (apply #'vector
               (cl-loop for path in file-lines
                        for name in agent-names
                        collect (list :buffer_name name
                                      :instructions (format "Read the first paragraph of '%s' and provide a concise summary." path)
                                      :presets (vector "jit-worker"))))))
  (if (zerop agent-count)
      "No files found"
    (progn
      (mapcar (lambda (name) (spawn-subagent name (vector "jit-worker"))) agent-names)
      (delegate-tasks-to-subagents tasks))))
```

---

## PTC-only mode & VFS Elisp shims

Instead of sending every tool's JSON schema to the model on every turn, PTC-only mode exposes **only** `ptc_execution` at the API boundary and converts every other enabled tool for that turn (including auto-injected tools) into an allow-listed Elisp function inside the sandbox:

```elisp
(setq macher-agent-sandbox-ptc-only t)
```

When `macher-agent-sandbox-ptc-only` is non-nil:

- `macher-agent-sandbox-apply-ptc-only-to-transmission` strips non-PTC schemas from the outgoing tool list and injects a compact discovery directive.
- Inside `ptc_execution`, the agent discovers active tools on demand using `(list-ptc-tools)` (canonical hyphenated names and short descriptions) and loads full signatures with `(describe-ptc-tool "fn-name")` or `(describe-ptc-tool '("fn1" "fn2"))`:

```elisp
(let* ((available (list-ptc-tools))
       (schema (describe-ptc-tool '("inspect-context" "edit-context"))))
  (list :available available :schema schema))
```

- Skills with `disable-local-tools: true` (such as provider-hosted web search) keep local tools disabled and omit `ptc_execution` even when `macher-agent-sandbox-ptc-only` is enabled.
- **Cooperative yielding & budgets**: when `macher-agent-sandbox-async-yield` is non-nil (default `t`), scripts yield to the Emacs event loop every `macher-agent-sandbox-time-slice-seconds` (`0.015`s) and enforce a cumulative CPU budget of `macher-agent-sandbox-max-cpu-seconds` (`30.0`s, excluding async tool waits).
- **Hierarchical cancellation**: running `M-x gptel-abort` during a `ptc_execution` turn aborts the buffer's `macher-agent-cancel-scope`, cancelling yield timers, discarding late async tool callbacks, killing temporary sandbox buffers and hydrated CLI subprocesses, and aborting active child subagents.

### VFS Elisp shims (`macher-agent-vfs-elisp-shims-mode`)

When using PTC-only mode alongside `macher-agent-vfs`, you can also replace standard `macher` file tools with native-feeling Emacs Lisp file shims backed strictly by the in-memory Copy-on-Write VFS overlay:

```elisp
(setq macher-agent-vfs-elisp-shims-mode t)
```

With shims enabled, scripts inside `ptc_execution` can use `insert-file-contents`, `write-region`, `directory-files`, `directory-files-recursively`, `file-exists-p`, `file-directory-p`, `file-regular-p`, `delete-file`, `rename-file`, `copy-file`, and `make-directory` directly against the isolated VFS without touching disk:

```elisp
(with-temp-buffer
  (insert-file-contents "src/lib.rs")
  (goto-char (point-max))
  (insert "\n// generated note\n")
  (write-region (point-min) (point-max) "src/lib.rs")
  "updated")
```

### Host sandbox bypass (`macher-agent-sandbox-bypass`)

For trusted interactive buffers where you want PTC scripts to evaluate directly against your live Emacs session (for example, inspecting Emacs state, Org buffers, or custom Elisp packages) while still using async PTC tool primitives:

```elisp
;; Set buffer-locally in a trusted chat buffer (permanent-local):
(setq-local macher-agent-sandbox-bypass t)
```

When `macher-agent-sandbox-bypass` is non-nil in the target buffer, PTC tool primitives remain callable and suspend asynchronously as usual, while all other Elisp expressions run natively via `eval` in your Emacs session (and VFS file-tool shim replacement is skipped).

---

## Detached interactive PTC

You can run sandboxed PTC scripts directly from your own Elisp commands without opening a chat turn using `macher-agent-sandbox-execute-detached-ptc`.

Accepted keywords:
- `:buffer-name` — target workspace buffer (default `"*workspace-root*"`)
- `:reap` — when non-nil (default `t`), kills the detached buffer after completion
- `:presets` — preset or list of presets to apply
- `:primitives` — explicit list of allowed tool names (or `nil` to inherit from `:presets`)
- `:on-success` / `:on-error` — single-argument completion callbacks

```elisp
(defun my/macher-dispatch-delegation ()
  "Dispatch a detached delegation script and reap the proxy buffer when done."
  (interactive)
  (message "Delegation script dispatched to ephemeral background buffer...")
  (macher-agent-sandbox-execute-detached-ptc
      (:reap t
       :presets '(plan)
       :primitives '(spawn-subagent delegate-tasks-to-subagents)
       :on-success (lambda (res) (message "Delegation complete:\n%s" res)))
    (let* ((agent1 (spawn-subagent "*qa-fr*" nil))
           (agent2 (spawn-subagent "*qa-es*" nil)))
      (delegate-tasks-to-subagents
       (vector
        (list :buffer_name agent1 :instructions "What is the capital of France?")
        (list :buffer_name agent2 :instructions "What is the capital of Spain?"))))))
```

---

## Recursive agent swarms

Deeply nested multi-step workflows managed by a single coordinator eventually saturate that coordinator's context window. A recursive agent swarm constructs a linear, asynchronous continuation chain where each subagent performs one step, spawns a single child with the updated state, and returns the child's final answer up the chain.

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

### Fibonacci recursive `SKILL.md`

Initial task prompt:

```text
TASK: Remaining Steps: 5, Current Value: 0, Next Value: 1
```

Skill definition (`skills/fibonacci/SKILL.md`):

```markdown
---
name: "fibonacci"
description: "A linear recursive compute node that passes state forward."
allowed-tools:
  - spawn_subagent
  - delegate_tasks_to_subagents
  - submit_task_result
  - ptc_execution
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
   - Use `spawn_subagent` to spawn EXACTLY ONE child with preset `["fibonacci"]` and a unique name (e.g. `fib-node-[New Remaining Steps]`).
   - Use `delegate_tasks_to_subagents` to trigger the child with:
     "TASK: Remaining Steps: [New Remaining Steps], Current Value: [New Current Value], Next Value: [New Next Value]"
   - If the delegation returns `[ASYNC HANDOFF]`, end your turn (DONE) and wait for the pushed result.
4. When the child returns the final integer, pass that exact integer back up the chain using `submit_task_result`.
```

Because each hop runs as an asynchronous continuation rather than a synchronous call frame, deep chains avoid Elisp call-stack limits.

---

## Graph-based workflows

When a workflow requires deterministic conditional branching, loops, or multi-stage pipelines written in Emacs Lisp, you can drive subagents through a lightweight graph runner backed by `macher-agent-a2a-dispatch`.

### Graph engine

```elisp
(defun macher-agent-graph-run (graph state node)
  "Run GRAPH starting at NODE with STATE until a nil transition."
  (setq state (copy-tree state))
  (while node
    (pcase-let ((`(:action ,action :next ,next) (alist-get node graph)))
      (unless action (error "No action defined for node: %s" node))
      (setq state (funcall action state)
            node (if (functionp next) (funcall next state) next))))
  state)
```

### Node functions

Each node accepts a state plist, mutates or augments it, and returns the updated state. AI nodes dispatch an A2A payload and extract the final response from the target buffer:

```elisp
(defun macher-agent-extract-last-response (buffer)
  "Extract the final response block from BUFFER."
  (with-current-buffer buffer
    (save-excursion
      (goto-char (point-max))
      (buffer-substring
       (or (previous-single-property-change (point-max) 'gptel)
           (when (re-search-backward
                  (concat "^" (regexp-quote (gptel-prompt-prefix-string))) nil t)
             (line-beginning-position 2))
           (point-min))
       (point-max)))))

(defun my-node-human-input (state)
  "Set the discrete task instruction for the upcoming turn."
  (plist-put state :instruction (plist-get state :prompt)))

(defun my-node-ai-response (state)
  "Query the language model using subagent execution across the graph buffer."
  (let* ((instruction (plist-get state :instruction))
         (target-buffer (plist-get state :buffer_name))
         (response-text nil)
         (done nil)
         (task-id (format "graph-task-%04x" (random #xffff)))
         (payload (macher-agent-make-a2a-payload
                   :type 'SEND_MESSAGE
                   :task-id task-id
                   :payload (list :instructions instruction)
                   :metadata (list :buffer_name target-buffer
                                   :background t
                                   :suppress-patch t))))
    (macher-agent-a2a-dispatch
     (list payload)
     (lambda (_results)
       (when-let* ((buf (get-buffer target-buffer)))
         (setq response-text (macher-agent-extract-last-response buf)))
       (setq done t)))
    (while (not done)
      (accept-process-output nil 0.1))
    (setq state (plist-put state :buffer_name target-buffer))
    (plist-put state :response response-text)))
```

### Executing the graph

```elisp
(setq my-agent-graph
      '((human_input . (:action my-node-human-input :next ai_response))
        (ai_response . (:action my-node-ai-response :next nil))))

(setq final-state
      (macher-agent-graph-run my-agent-graph
                              '(:buffer_name "*macher-graph-session*"
                                :prompt "Summarise the trade-offs of CoW filesystems.")
                              'human_input))

(message "Agent Response: %s" (plist-get final-state :response))
```

`:next` can also be a predicate function `(lambda (state) ...)` returning the next node symbol (or `nil` to terminate) for conditional routing and retry loops.

---

## Evaluations (LLM-as-a-judge)

Evaluations can run interactively inside Emacs or headlessly in CI via `emacs --batch`. The recipe below scores a dataset in parallel against a rubric using `macher-agent-a2a-dispatch`:

```elisp
(defun macher-evals-run-metric-evaluator (dataset rubric callback)
  "Run a language-model-as-a-judge metric across DATASET in parallel."
  (let ((payloads
         (cl-loop for item in dataset
                  for idx from 1
                  collect (macher-agent-make-a2a-payload
                           :type 'SEND_MESSAGE
                           :task-id (format "eval-task-%d" idx)
                           :payload (list :instructions
                                          (format "Score this output out of 10 based on the rubric.\nRubric: %s\nOutput: %s\nReply ONLY with the integer score."
                                                  rubric (plist-get item :output)))
                           :metadata (list :buffer_name (format "*eval-worker-%d*" idx)
                                           :presets '("eval-judge")
                                           :suppress-patch t
                                           :background t)))))
    (macher-agent-a2a-dispatch
     payloads
     (lambda (scores)
       (let* ((scores-list (if (vectorp scores) (append scores nil) scores))
              (int-scores
               (mapcar
                (lambda (s)
                  (let ((raw (cond
                              ((and (fboundp 'macher-agent-transit-payload-p)
                                    (macher-agent-transit-payload-p s))
                               (macher-agent-transit-payload-payload s))
                              ((listp s)
                               (or (plist-get s :payload)
                                   (plist-get s :data)
                                   (plist-get s :message)))
                              (t s))))
                    (string-to-number (if (stringp raw) raw (format "%s" (or raw "0"))))))
                scores-list))
              (avg (/ (apply #'+ int-scores) (float (max 1 (length int-scores))))))
         (message "Evaluation run complete. Average score: %.2f / 10" avg)
         (when (functionp callback)
           (funcall callback avg)))))))

;; Example usage:
(macher-evals-run-metric-evaluator
 '((:output "The server crashed because of a null pointer.")
   (:output "I do not know why it crashed."))
 "Must be technically accurate, concise, and helpful."
 (lambda (avg) (message "Result: %.2f" avg)))
```
