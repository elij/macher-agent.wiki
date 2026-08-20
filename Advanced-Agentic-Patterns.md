# Part 2: Advanced agentic patterns

## Programmatic tool calling (PTC)

### Problem statement
Executing multi-step operations or chained tool calls through language model agents traditionally requires multiple sequential round-trips. Each invocation forces the model to inspect intermediate results before issuing the next tool payload, increasing API latency, token consumption, and the risk of instruction drift. Programmatic tool calling (PTC) resolves this bottleneck by allowing the agent to construct and execute Emacs Lisp orchestration scripts in an isolated sandbox runtime. Tool primitives, control flow, loops, and intermediate data transformations execute within a single turn.

### Setup in SKILL.md
Agent skills defined in `SKILL.md` register permitted tool primitives by declaring a `ptc-primitives` list in their YAML frontmatter header. Frontmatter properties are extracted during skill initialisation and persisted into `gptel--known-presets`. When PTC primitives are active, the pipeline step `macher-agent-a2a-pipe--append-ptc-directive` appends PTC prompt hints to `:hidden-directives`, directing the agent to use the `ptc_execution` tool for script execution via `macher-agent--inject-ptc-prompt`. In addition, frontmatter can specify an initial request `boot-directive`, which is stored in `gptel--known-presets` and set as `macher-agent--boot-directive`.

PTC tool use is described in the LLM system directive.

```markdown
---
name: "orchestrator-skill"
description: "An agent skill configured for programmatic tool calling primitives."
allowed-tools:
  - ptc_execution
ptc-primitives:
  - spawn_subagent
  - delegate_tasks_to_subagents
  - read_files_in_workspace
boot-directive: "Perform initial workspace checks before executing instructions."
---
You are an orchestrator etc.
```

### Interactive and LLM usage
During interactive execution, the language model invokes `ptc_execution` with a `:script` payload string. The script contains standard Emacs Lisp constructs (such as `let*`, `mapcar`, `dolist`, and permitted primitive calls like `spawn-subagent` and `delegate-tasks-to-subagents`). The sandbox executes the code, yields progress updates to the user interface, and returns pure data structures back to the caller context.

```elisp
(:name "ptc_execution" :args (:script "(let* ((fr_agent (spawn-subagent \"France Expert\" nil))
       (es_agent (spawn-subagent \"Spain Expert\" nil))
       (results (delegate-tasks-to-subagents
                 (list
                  (list :buffer_name fr_agent :instructions \"What is the capital of France?\")
                  (list :buffer_name es_agent :instructions \"What is the capital of Spain?\")))))
  (format \"Response from France Expert (%s): %s\\nResponse from Spain Expert (%s): %s\"
          fr_agent
          (car results)
          es_agent
          (cadr results)))"))
```
<p align="center" width="100%"><img alt="PTC-execution" src="https://github.com/user-attachments/assets/bac858ef-61e0-439f-87ee-9b950d30ebe3" /></p>

## Recursive agent swarms (Kimi swarm pattern)

### Problem statement
Deeply nested, stateful computations or linear sequence calculations across distributed sub-agents often encounter call stack depth limitations or saturate context windows if managed by a single coordinator. The Kimi agent swarm pattern constructs a linear, asynchronous recursive chain. Each sub-agent in the chain computes an intermediate state step, spawns a single child sub-agent, and passes the updated state forward down the chain before forwarding the final computed result back up upon completion.

### Execution flow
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

### Fibonacci recursive prompt and SKILL.md configuration
The initial task prompt passes state parameters into the entry node:

```
TASK: Remaining Steps: 5, Current Value: 0, Next Value: 1
```

The recursive node configuration is specified in `SKILL.md` as follows:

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
   - Use `spawn_subagent` to spawn EXACTLY ONE child. You MUST use the preset `["fibonacci"]`. Give it a unique name (for example, "fib-node-[New Remaining Steps]").
   - Use `delegate_tasks_to_subagents` to trigger the child. Pass the exact string: 
     "TASK: Remaining Steps: [New Remaining Steps], Current Value: [New Current Value], Next Value: [New Next Value]"
   - The framework will automatically suspend your execution. 
4. When your execution resumes, your child will have returned a final integer. You must take that exact integer and pass it back up the chain by calling `submit_task_result`. Do not modify the integer.
```

### Tail-call flattening
In earlier versions of the framework, recursive chain depths exceeding two steps were constrained by stack boundaries. By flattening tail calls into sequential asynchronous continuations, `macher-agent` eliminates the stack recursion limit, allowing deep recursive agent chains to execute safely without memory leaks or stack exhaustion.

## Sandboxed compute (PAL - program-aided language models)

### Problem statement
Language models frequently introduce subtle arithmetic errors or hallucinate results when performing complex numerical calculations, precise string manipulation, or algorithmic transformations purely through token prediction. Program-aided language models (PAL) separate non-deterministic reasoning from deterministic calculation. Reasoning logic is expressed as executable code, which is dispatched to an isolated sandbox tool to compute exact outputs.

### Emacs Lisp evaluation tool
The Emacs Lisp evaluation tool executes code using `macher-agent-ptc-execution-tool`, capturing output or errors. The `ptc_execution` tool is the preferred tool for PAL and comes with `macher-agent`. The implementation below should be expanded if permissions beyond default side-effect-free and pure tagged functions are needed:

```elisp
(macher-agent-make-tool
    macher-agent-ptc-execution-tool
    "Execute an Emacs Lisp orchestration script. Use this to orchestrate multiple tools, \
spawn sub-agents, and handle complex asynchronous workflows in a single step."
  :category "execution"
  :args
  '((
     :name "script"
     :type string
     :description "The Emacs Lisp script to execute. Use standard let*, mapcar, dolist, \
and permitted tool primitives."))
  :command-fn
  (lambda (payload context _root callback)
    (if-let*
        ((script (plist-get payload :script)))
        (macher-agent-execute-ptc-script
         script context
         (lambda (res) (funcall callback res))
         (lambda (err) (funcall callback err)))
      (error "No script provided for PTC execution"))))
```

### Deno evaluation tool
For JavaScript and TypeScript environments, custom tools can be registered to evaluate scripts via external runtimes. Note that `eval-deno` (`macher-agent-eval-deno-tool`) is an illustrative user extension example and not a built-in tool in `skills/scripts/`:

```elisp
(macher-agent-make-tool
 macher-agent-eval-deno-tool
 "Evaluate JavaScript or TypeScript code to perform maths operations, string manipulation, or data generation."
 :category "execution"
 :args
 '((
    :name "code"
    :type string
    :description "The JavaScript or TypeScript code to evaluate. Use console.log() to output the final result."))

 :command-fn
 (lambda (payload _context _root)
   (let* ((code (plist-get payload :code))
          (temp-file (make-temp-file "macher-eval-" nil ".ts")))

     (with-temp-file temp-file
       (insert code))

     (unwind-protect
         (with-temp-buffer
           (call-process "deno" nil t nil "run" temp-file)
           (string-trim (buffer-string)))
       (delete-file temp-file))))

 :success-fn
 (lambda (result _payload)
   (format "EVALUATION RESULT:\n%s" result)))

```

### Usage explanation
The agent invokes these compute tools when precision calculations or programmatic data generation are required. The Emacs Lisp tool safely evaluates forms within a restricted sandbox environment, preventing unauthorised side effects. The Deno tool writes the provided TypeScript code to a temporary file, executes it in a separate process, captures standard output, and removes the temporary file upon completion.

## Self-evolving agent (Voyager pattern)

### Problem statement
Pre-configured agent skills cannot anticipate every runtime requirement, domain rule, or dynamic project architecture encountered during execution. The Voyager pattern establishes a self-evolving agent framework where an orchestrator agent creates new skill definitions on demand. The orchestrator writes new `SKILL.md` files directly to the workspace, enabling immediate creation and execution of specialised sub-agent roles.

### Evolution workflow
```mermaid
graph TD
    user --> |task| orchestrator
    orchestrator --> |preset created by orchestrator| test-worker
```

### Dynamic skill creation and sub-agent execution
1. Write a new skill definition file using `write_file_in_workspace` at path `skills/test-worker/SKILL.md`. The file must contain a YAML frontmatter block declaring the skill metadata, optional `boot-directive`, and allowed tools, followed by the system instruction prompt:

```markdown
---
name: "test-worker"
description: "A test worker preset for testing sub-agent submission."
boot-directive: "Verify workspace dependencies before commencing task."
allowed-tools:
  - submit_task_result
---
You are a test sub-agent. Complete the task given to you and report back using the `submit_task_result` tool.
```

2. Spawn a sub-agent buffer (for example, `*test-subagent*`) using `spawn_subagent`, referencing the newly written preset `"test-worker"` in the `presets` array.
3. Assign the task to the sub-agent using `delegate_tasks_to_subagents`, matching the target `buffer_name` and supplying `["test-worker"]` in the `presets` array.
4. The spawned sub-agent executes with the dynamically generated skill instructions and returns its completed work via `submit_task_result`.

## Graph-based workflows (LangGraph pattern)

### Problem statement
Complex workflows frequently require state machines with conditional branching, node-based transitions, and cyclic execution paths that linear prompting structures cannot guarantee. The LangGraph pattern implements graph-based state machine execution natively in Emacs Lisp. This engine enables multi-node agent pipelines to run synchronously, relying on the Programmatic Tool Calling (PTC) sandbox to handle asynchronous operations without locking the editor interface.

### Complete graph engine implementation
The core structure for defining and evaluating the state machine relies on a unified association list. The execution collapses into a straightforward loop that evaluates the current node and looks up the `:next` property to determine the routing destination. 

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

### Defining node functions
Node functions accept a state property list, modify parameters, and return the updated state. Instead of relying on manual thread blocking, the node delegates execution to the PTC sandbox. The sandbox leverages a generator-based execution model to evaluate the request and automatically yields control back to the graph runner when the result is ready.

```elisp
(defun macher-agent-extract-last-response (buffer)
  "Extract the final response block from BUFFER."
  (with-current-buffer buffer
    (save-excursion
      (goto-char (point-max))
      (buffer-substring
       (or (previous-single-property-change (point-max) 'gptel)
           (when (re-search-backward (concat "^" (regexp-quote gptel-prompt-prefix)) nil t)
             (line-beginning-position 2))
           (point-min))
       (point-max)))))

(defun my-node-human-input (state)
  "Set the discrete task instruction for the upcoming turn."
  (let ((prompt (plist-get state :prompt)))
    (plist-put state :instruction prompt)))

(defun my-node-ai-response (state)
  "Query the LLM using sub-agent execution across the persistent graph buffer.
Note: Tool functions created via `macher-agent-make-tool' require `callback'
as the first argument when called directly as functions, or use
`delegate_tasks_to_subagents' for synchronous graph node steps."
  (let* ((instruction (plist-get state :instruction))
         (target-buffer (plist-get state :buffer_name))
         (response-text nil)
         (done nil))
    
    ;; Tool functions created via `macher-agent-make-tool` require `callback`
    ;; as the first argument when called directly as functions, or use
    ;; `delegate_tasks_to_subagents` for synchronous graph node steps.
    (macher-agent-execute-subagents-tool
     (lambda (_buffer-names)
       (when-let* ((buf (get-buffer target-buffer)))
         (setq response-text (macher-agent-extract-last-response buf)))
       (setq done t))
     `(:tasks [(:buffer_name ,target-buffer
               :instructions ,instruction)]))
    
    (while (not done)
      (accept-process-output nil 0.1))

    (plist-put state :buffer_name target-buffer)
    (plist-put state :response response-text)))
```

### Executing the pipeline
To execute the pipeline, assemble the node definitions and edge mappings into an association list. Each node acts as a key that points to a property list containing its action function and its next destination.

```elisp
(setq my-agent-graph 
      '((human_input . (:action my-node-human-input
                        :next ai_response))
        (ai_response  . (:action my-node-ai-response
                        :next nil))))

(setq final-state (macher-agent-graph-run my-agent-graph 
                                          '(:buffer_name "*macher-graph-session*")
                                          'human_input))

(message "Agent Response: %s" (plist-get final-state :response))
```

## Agent-native artefacts (visual recap via Org-Babel)

### Problem statement
Reviewing extensive code changes across multiple workspace files, schema updates, or API alterations through raw diff outputs requires substantial cognitive effort. Agent-native visual recaps synthesise complex workspace diffs into structured Emacs Org-Babel documents. These recaps combine high-level architectural narratives, API tables, annotated code diffs, and text-based UI wireframes, giving reviewers a clear structural map of changes before examining raw source code.

### Visual recap skill and canonical shape
The `visual-recap` skill analyses git diffs, file statistics, and source context using `read_file_in_workspace` and writes a complete recap document via `write_file_in_workspace`. Recaps follow a strict canonical structure:
1. UI impact wireframes using text-based ASCII representations in `#+begin_example` blocks (included whenever user interface layouts or interaction flows change).
2. Outcome narrative detailing what changed and why across one to three prose paragraphs.
3. Data model and API changes organised into Org tables and `#+begin_src` code blocks.
4. Changed files list displaying status indicators (added, modified, deleted) in Org list format.
5. Key change highlights featuring focused `#+begin_src diff` code blocks with concise Org text annotations.

### Complete Org-Babel UI wireframe example
When user interfaces or interaction states are altered, recaps present structural text mockups inside `#+begin_example` blocks to display before and after comparisons:

```org
#+begin_example
+-------------------------------------------------+
| BEFORE                                          |
|                                                 |
| Contacts                                        |
| [ New contact ]                                 |
|                                                 |
| > Jane Cooper        > Marcus Lee               |
+-------------------------------------------------+

+-------------------------------------------------+
| AFTER                                           |
|                                                 |
| Contacts                    [ Import ]          |
|                             [ New contact ]     |
|                                                 |
| > Jane Cooper        > Marcus Lee               |
+-------------------------------------------------+
#+end_example
```
## Bot Mode (Grok Bot pattern)

<img alt="BotMode" src="https://github.com/user-attachments/assets/2d928ebc-8241-44e1-9212-07d30b283151" />

TODO: Finish write up

