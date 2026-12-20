# PTC and Advanced Workflows

Programmatic Tool Calling (PTC), VFS Elisp shims, detached PTC execution, recursive agent swarms, Elisp state-machine graphs, and automated LLM-as-a-judge evaluations.

## Contents

- **Part 1 — Core PTC & Sandbox**
  - [Programmatic Tool Calling (`ptc_execution`)](#programmatic-tool-calling-ptc_execution)
  - [PTC-only mode & VFS Elisp shims](#ptc-only-mode--vfs-elisp-shims)
  - [VFS Elisp shims (`macher-agent-vfs-elisp-shims-mode`)](#vfs-elisp-shims-macher-agent-vfs-elisp-shims-mode)
  - [Host sandbox bypass (`macher-agent-sandbox-bypass`)](#host-sandbox-bypass-macher-agent-sandbox-bypass)
  - [Detached interactive PTC](#detached-interactive-ptc)
- **Part 2 — Advanced Orchestration & Programmatic A2A Recipes**
  - [Recursive agent swarms](#recursive-agent-swarms)
  - [Graph-based workflows](#graph-based-workflows)
  - [Evaluations (LLM-as-a-judge)](#evaluations-llm-as-a-judge)

> **See also**: [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration) for delegation patterns and lifetimes, [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory) for CoW VFS details, and [Installation and Configuration](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration) for all `defcustom` defaults.

---

## Programmatic Tool Calling (`ptc_execution`)

Executing chained tool calls through a language model normally requires one HTTP round-trip per step, inflating latency and token usage. With `ptc_execution`, the agent runs an Emacs Lisp orchestration script inside an isolated, cooperatively yielding sandbox (`macher-agent-sandbox`). Loops, filtering, and parallel subagent dispatches happen in a single turn, returning only the distilled result.

<p align="center" width="100%"><img alt="PTC" src="https://github.com/user-attachments/assets/299b08c8-0d22-46e9-acee-fc2b631c5d30" /></p>

### Enabling PTC primitives in `SKILL.md`

Declare `ptc_execution` **and every primitive tool** in `allowed-tools`, then list the subset callable from Elisp under `ptc-primitives` (underscore names are exposed as hyphenated Elisp functions inside the sandbox):

```markdown
---
name: "orchestrator-skill"
description: "An agent skill configured for programmatic tool calling primitives."
allowed-tools:
  - ptc_execution
  - spawn_subagent
  - delegate_tasks_to_subagents
  - read_file_in_workspace
ptc-primitives:
  - spawn_subagent
  - delegate_tasks_to_subagents
  - read_file_in_workspace
boot-directive: "Perform initial workspace checks before executing instructions."
---
You are an orchestrator agent responsible for coordinating workspace tasks.
```

> **Important**: Every tool listed in `ptc-primitives` must also be listed in `allowed-tools`. Otherwise `macher-agent-sandbox-append-ptc-to-transmission` has no matching authorised tools to document, and `macher-agent-enforce-tool-scope` blocks the call at runtime. When global PTC-only mode (`macher-agent-sandbox-ptc-only t`) is enabled, you do not need `ptc-primitives` at all — every tool in `allowed-tools` automatically becomes a callable PTC function.

When PTC primitives are active (and `macher-agent-sandbox-ptc-only` is `nil`), `macher-agent-sandbox-append-ptc-to-transmission` appends usage hints automatically to the outgoing directive.

### Calling primitives inside `ptc_execution`

Standard Emacs Lisp constructs (`let*`, `mapcar`, `dolist`, `cl-loop`, string helpers, etc.) compose directly with async tool primitives. Array arguments such as `delegate-tasks-to-subagents` tasks and `:presets` take vectors (`(vector ...)` or `[...]`).

**Agent-side (`ptc_execution`) — parallel subagent delegation in one turn:**

```elisp
;; `delegate-tasks-to-subagents' auto-spawns missing subagent buffers
(delegate-tasks-to-subagents
 (vector
  (list :buffer_name "*france-expert*"
        :instructions "What is the capital of France?")
  (list :buffer_name "*spain-expert*"
        :instructions "What is the capital of Spain?")))
```

<p align="center" width="100%"><img alt="PTC-execution" src="https://github.com/user-attachments/assets/bac858ef-61e0-439f-87ee-9b950d30ebe3" /></p>

**Agent-side (`ptc_execution`) — dynamic fan-out over workspace files** (`"jit-worker"` is an illustrative user preset):

```elisp
;; Pass nil for optional boolean `recursive' and `sizes' args ("" would be truthy in Elisp!)
;; Note: when `macher-agent-vfs-elisp-shims-mode' is t, replace the listing step with
;; `(directory-files "." nil "^[^.]")' and skip `string-prefix-p "file: "' filtering.
(let* ((listing (list-directory-in-workspace "" nil nil))
       (lines (split-string listing "\n"))
       (file-lines
        (cl-loop for line in lines
                 when (string-prefix-p "file: " line)
                 collect (substring line 6)))
       (tasks
        (apply #'vector
               (cl-loop for path in file-lines
                        for i from 0
                        collect (list :buffer_name (format "*agent-%d*" i)
                                      :instructions (format "Read the first paragraph of '%s' and provide a concise summary." path)
                                      :presets (vector "jit-worker"))))))
  (if (zerop (length tasks))
      "No files found"
    (delegate-tasks-to-subagents tasks)))
```

---

## PTC-only mode & VFS Elisp shims

Instead of sending every tool's JSON schema to the model on every turn, PTC-only mode exposes **only** `ptc_execution` at the API boundary and converts every other enabled tool for that turn (including auto-injected tools) into an allow-listed Elisp function inside the sandbox:

**Host Emacs Lisp:**

```elisp
(setq macher-agent-sandbox-ptc-only t)
```

When `macher-agent-sandbox-ptc-only` is non-nil:

- `macher-agent-sandbox-apply-ptc-only-to-transmission` strips non-PTC schemas from the outgoing tool list and injects a compact discovery directive listing `CURRENTLY ENABLED PTC FUNCTIONS` for the current turn (including compact one-line argument lists inline whenever the active turn has at most `macher-agent-sandbox--inline-signature-max-tools`, i.e. 18, enabled tools).
- Inside `ptc_execution`, the agent can inspect active tools on demand using `(list-ptc-tools)` (returning a formatted string; optionally taking a substring filter) and load full parameter signatures as a formatted string with `(describe-ptc-tool "fn-name")`, `(describe-ptc-tool '("fn1" "fn2"))`, or `(describe-ptc-tool "*")`:

**Agent-side (`ptc_execution`):**

```elisp
(let* ((available (list-ptc-tools))
       (schema (describe-ptc-tool '("inspect-context" "edit-context"))))
  (list :available available :schema schema))
```

- **Provider-hosted server tools**: bundled `:category "server"` shims (`search_web`, `google_search`, `url_context`), skills declaring `server-tools:`, and custom provider shims (configured via `:request-params`) are ordinary `gptel-make-tool` entries — by default they reuse the active buffer's `gptel-backend` and `gptel-model`, and in PTC-only mode they convert into callable PTC functions (`(search-web "...")`, `(google-search "...")`, `(url-context ...)`), so scripts can combine server tools and local workspace tools inside a single `ptc_execution` turn without spawning subagents (see [Skills and Custom Tools](https://github.com/elij/macher-agent/wiki/Skills-and-Custom-Tools#use-case-provider-hosted-server-tools)).
- **Cooperative yielding, strict binding validation, & budgets**: when `macher-agent-sandbox-async-yield` is non-nil (default `t`), scripts yield to the Emacs event loop every `macher-agent-sandbox-time-slice-seconds` (`0.015`s) and enforce a cumulative CPU budget of `macher-agent-sandbox-max-cpu-seconds` (`30.0`s, excluding async tool waits). The evaluator also strictly validates `let`/`let*` binding forms (signalling a clear error on malformed multi-form bindings such as placing `(write-region ...)` inside a binding list instead of silently dropping arguments).
- **Hierarchical cancellation**: running `M-x gptel-abort` during a `ptc_execution` turn aborts the buffer's `macher-agent-cancel-scope`, cancelling yield timers, discarding late async tool callbacks, killing temporary sandbox buffers and hydrated CLI subprocesses, and aborting active child subagents.

### VFS Elisp shims (`macher-agent-vfs-elisp-shims-mode`)

When using PTC-only mode alongside `macher-agent-vfs`, you can replace standard `macher` file tools with native-feeling Emacs Lisp file shims backed strictly by the in-memory Copy-on-Write VFS overlay:

**Host Emacs Lisp:**

```elisp
(setq macher-agent-sandbox-ptc-only t
      macher-agent-vfs-elisp-shims-mode t)
```

> **Important**: Always pair `macher-agent-vfs-elisp-shims-mode` with `(setq macher-agent-sandbox-ptc-only t)`. The VFS pipeline swaps Macher file tools for shims whenever `macher-agent-vfs-elisp-shims-mode` is non-nil (and `macher-agent-sandbox-bypass` is `nil`), even if PTC-only mode is off — and because `insert-file-contents` and buffer-backed `write-region` require an active PTC `with-temp-buffer`, calling them as standalone JSON tools fails.

With shims enabled, scripts inside `ptc_execution` can use `insert-file-contents`, `write-region`, `directory-files`, `directory-files-recursively`, `file-exists-p`, `file-directory-p`, `file-regular-p`, `delete-file`, `rename-file`, `copy-file`, and `make-directory` directly against the isolated VFS without touching disk:

**Agent-side (`ptc_execution`):**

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

**Host Emacs Lisp:**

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
- `:reap` — when non-nil (default `t`), invokes `macher-agent-reap-buffer` after completion (see caveat below)
- `:presets` — preset or list of presets to apply
- `:primitives` — explicit list of allowed tool names (or `nil` to inherit from `:presets`)
- `:on-success` / `:on-error` — single-argument completion callbacks

> **Current caveats for `macher-agent-sandbox-execute-detached-ptc`**:
> 1. **Buffer cleanup (`:reap t`)**: `macher-agent-reap-buffer` only kills buffers whose unit state is already `'disposed`, whereas the detached proxy buffer stays `'idle`. To ensure the proxy buffer is killed right after completion, kill it explicitly in `:on-success` / `:on-error` (as shown below).
> 2. **10-second async handoff**: Because the PTC runner binds an active cancel scope, `delegate-tasks-to-subagents` still enforces `macher-agent-async-handoff-timeout` (`10.0`s). If delegated subagents run longer than 10s, `:on-success` receives `("[ASYNC HANDOFF] ...")` instead of the final answers. For long-running host Elisp orchestration, use `macher-agent-a2a-dispatch` directly (see [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration#programmatic-dispatch-from-emacs-lisp)) or set `macher-agent-async-handoff-timeout` to `nil`.

**Host Emacs Lisp:**

```elisp
(defun my/macher-dispatch-delegation ()
  "Dispatch a detached delegation script and clean up the proxy buffer."
  (interactive)
  (let ((proxy-name "*detached-qa-root*"))
    (message "Delegation script dispatched to background buffer %s..." proxy-name)
    (macher-agent-sandbox-execute-detached-ptc
        (:buffer-name proxy-name
         :reap t
         :presets '(plan)
         :primitives '(delegate-tasks-to-subagents)
         :on-success (lambda (res)
                       (when-let* ((b (get-buffer proxy-name))) (kill-buffer b))
                       (message "Delegation complete:\n%s" res))
         :on-error (lambda (err)
                     (when-let* ((b (get-buffer proxy-name))) (kill-buffer b))
                     (message "Delegation failed: %s" err)))
      (delegate-tasks-to-subagents
       (vector
        (list :buffer_name "*qa-fr*" :instructions "What is the capital of France?")
        (list :buffer_name "*qa-es*" :instructions "What is the capital of Spain?"))))))
```

---

## Recursive agent swarms

Deeply nested multi-step workflows managed by a single coordinator eventually saturate that coordinator's context window (see also [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration)). A recursive agent swarm constructs a linear, asynchronous continuation chain where each subagent performs one step, spawns a single child with the updated state, and returns the child's final answer up the chain.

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
---
You are a node in a linear, asynchronous recursive chain. Your job is to compute the Fibonacci sequence by stepping forward and passing the state to a SINGLE child.

You will receive your context in your prompt exactly like this:
"TASK: Remaining Steps: [N], Current Value: [A], Next Value: [B]"

CRITICAL INSTRUCTIONS:
1. Parse your `[N]`, `[A]`, and `[B]` values from the prompt.
2. If `Remaining Steps` is exactly 0:
   - DO NOT spawn children.
   - You are the final node. If you are a delegated subagent, immediately call `submit_task_result` with `Current Value` [A]; if you are replying directly to the user in the root chat buffer, reply with [A] in plain text.
3. If `Remaining Steps` is > 0:
   - Calculate your child's parameters:
     - New Remaining Steps = [N] - 1
     - New Current Value = [B]
     - New Next Value = [A] + [B]
   - Delegate to EXACTLY ONE child via `delegate_tasks_to_subagents` with `:buffer_name` `fib-node-[New Remaining Steps]`, `:presets` `["fibonacci"]`, and instructions:
     "TASK: Remaining Steps: [New Remaining Steps], Current Value: [New Current Value], Next Value: [New Next Value]"
   - If the delegation returns `[ASYNC HANDOFF]`, end your turn in plain text without calling more tools and wait for the pushed result.
4. When the child returns the final integer, pass that exact integer back: call `submit_task_result` if you are a delegated subagent, or reply directly in plain text if you are the root chat buffer.
```

Because each hop runs as an asynchronous continuation rather than a synchronous call frame, deep chains avoid Elisp call-stack limits.

---

## Graph-based workflows

When a workflow requires deterministic conditional branching, loops, or multi-stage pipelines written in Emacs Lisp, you can drive subagents through a lightweight graph runner backed by `macher-agent-a2a-dispatch`.

### Graph engine

**Host Emacs Lisp:**

```elisp
(defun macher-agent-graph-run (graph state node)
  "Run GRAPH starting at NODE with STATE until a nil transition."
  (setq state (copy-tree state))
  (while node
    (let* ((spec (alist-get node graph))
           (action (plist-get spec :action))
           (next (plist-get spec :next)))
      (unless action (error "No action defined for node: %s" node))
      (setq state (funcall action state)
            node (if (functionp next) (funcall next state) next))))
  state)
```

### Node functions

Each node accepts a state plist, updates it, and returns the updated state. AI nodes dispatch an A2A payload with `:lifetime 'parent-turn` (so the session buffer stays alive across multiple graph nodes and retry loops instead of being disposed after Node 1) and extract the last `'gptel 'response` block (skipping the trailing prompt prefix `gptel` appends before post-response hooks run):

> **Interactive note**: The `accept-process-output` wait loop below blocks Emacs synchronously while waiting for the HTTP response. It is well-suited to batch jobs or scripted pipelines; for non-blocking interactive UIs, chain nodes asynchronously inside the `macher-agent-a2a-dispatch` callback.

**Host Emacs Lisp:**

```elisp
(require 'text-property-search)

(defun macher-agent-extract-last-response (buffer)
  "Extract the final `gptel' response block from BUFFER."
  (with-current-buffer buffer
    (save-excursion
      (goto-char (point-max))
      (if-let* ((match (text-property-search-backward 'gptel 'response t)))
          (string-trim
           (buffer-substring-no-properties
            (prop-match-beginning match)
            (prop-match-end match)))
        ""))))

(defun my-node-human-input (state)
  "Set the discrete task instruction for the upcoming turn."
  (plist-put state :instruction (plist-get state :prompt)))

(defun my-node-ai-response (state)
  "Query the language model using a sticky subagent buffer across graph nodes."
  (let* ((instruction (plist-get state :instruction))
         (target-buffer (plist-get state :buffer_name))
         (timeout-seconds (or (plist-get state :timeout) 60.0))
         (response-text nil)
         (dispatch-err nil)
         (done nil)
         (task-id (format "graph-task-%04x" (random #xffff)))
         (payload (macher-agent-make-a2a-payload
                   :type 'SEND_MESSAGE
                   :task-id task-id
                   :payload (list :instructions instruction)
                   :metadata (list :buffer_name target-buffer
                                   :lifetime 'parent-turn
                                   :background t
                                   :suppress-patch t))))
    (macher-agent-a2a-dispatch
     (list payload)
     (lambda (results)
       (let ((first (cond ((stringp results) results)
                          ((vectorp results) (aref results 0))
                          ((listp results) (car results)))))
         (cond
          ((stringp first)
           (setq dispatch-err first))
          ((and (listp first) (eq (plist-get first :status) 'error))
           (setq dispatch-err (plist-get first :error)))
          (t
           (when-let* ((buf (get-buffer target-buffer)))
             (setq response-text (macher-agent-extract-last-response buf))))))
       (setq done t)))
    (let ((deadline (+ (float-time) timeout-seconds)))
      (while (and (not done) (< (float-time) deadline))
        (accept-process-output nil 0.1)))
    (unless done
      (error "Graph AI node timed out after %.1fs" timeout-seconds))
    (when dispatch-err
      (error "Graph AI node failed: %s" dispatch-err))
    (plist-put state :response response-text)))
```

### Executing the graph

**Host Emacs Lisp:**

```elisp
(setq my-agent-graph
      '((human_input . (:action my-node-human-input :next ai_response))
        (ai_response . (:action my-node-ai-response :next nil))))

(let ((buf-name "*macher-graph-session*"))
  (unwind-protect
      (let ((final-state
             (macher-agent-graph-run my-agent-graph
                                     (list :buffer_name buf-name
                                           :prompt "Summarise the trade-offs of CoW filesystems.")
                                     'human_input)))
        (message "Agent Response: %s" (plist-get final-state :response)))
    (when-let* ((b (get-buffer buf-name)))
      (kill-buffer b))))
```

`:next` can also be a predicate function `(lambda (state) ...)` returning the next node symbol (or `nil` to terminate) for conditional routing and retry loops.

---

## Evaluations (LLM-as-a-judge)

Evaluations can run interactively inside Emacs or headlessly in CI via `emacs --batch`. The recipe below scores a dataset in parallel against a rubric using `macher-agent-a2a-dispatch` with `TASK_DELEGATION` (so each judge submits only its integer score via `submit_task_result` instead of returning the whole prompt+response buffer text):

**Host Emacs Lisp** (pass an optional user-defined read-only/toolless `presets` list, or omit it to use the current buffer's baseline model):

```elisp
(defun macher-evals-run-metric-evaluator (dataset rubric callback &optional presets)
  "Run a language-model-as-a-judge metric across DATASET in parallel."
  (let ((macher-agent-display-subagent-fn nil)
        (payloads
         (cl-loop for item in dataset
                  for idx from 1
                  collect (macher-agent-make-a2a-payload
                           :transit-type :root-to-subagent
                           :type 'TASK_DELEGATION
                           :task-id (format "eval-task-%d" idx)
                           :payload (list :instructions
                                          (format "Score this output out of 10 based on the rubric.\nRubric: %s\nOutput: %s\nSubmit ONLY the integer score via submit_task_result."
                                                  rubric (plist-get item :output)))
                           :metadata (append
                                      (list :buffer_name (format "*eval-worker-%d*" idx)
                                            :suppress-patch t)
                                      (when presets (list :presets presets)))))))
    (macher-agent-a2a-dispatch
     payloads
     (lambda (scores)
       (let* ((scores-list (if (vectorp scores) (append scores nil) (ensure-list scores)))
              (int-scores
               (mapcar
                (lambda (s)
                  (if (and (listp s) (eq (plist-get s :status) 'error))
                      (progn
                        (message "Eval worker error: %s" (plist-get s :error))
                        0)
                    (let* ((raw (cond
                                 ((and (fboundp 'macher-agent-transit-payload-p)
                                       (macher-agent-transit-payload-p s))
                                  (macher-agent-transit-payload-payload s))
                                 ((listp s)
                                  (let ((p (plist-get s :payload)))
                                    (if (and (listp p) (plist-get p :payload))
                                        (plist-get p :payload)
                                      (or p (plist-get s :data) (plist-get s :message)))))
                                 (t s)))
                           (text (if (stringp raw) raw (format "%s" (or raw "0")))))
                      (if (string-match "\\([0-9]+\\(?:\\.[0-9]+\\)?\\)" text)
                          (string-to-number (match-string 1 text))
                        0))))
                scores-list))
              (avg (/ (apply #'+ int-scores) (float (max 1 (length int-scores))))))
         (message "Evaluation run complete. Average score: %.2f / 10" avg)
         (when (functionp callback)
           (funcall callback avg)))))))

;; Example usage (interactive):
(macher-evals-run-metric-evaluator
 '((:output "The server crashed because of a null pointer.")
   (:output "I do not know why it crashed."))
 "Must be technically accurate, concise, and helpful."
 (lambda (avg) (message "Result: %.2f" avg)))

;; In `emacs --batch', wait for the async callback before exiting:
;; (let ((done nil))
;;   (macher-evals-run-metric-evaluator dataset rubric (lambda (_avg) (setq done t)))
;;   (while (not done) (accept-process-output nil 0.1)))
```
