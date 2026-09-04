# Part 2: Advanced agentic patterns

## Programmatic tool calling (PTC)

### Problem statement
Executing multi-step operations or chained tool calls through language model agents traditionally requires multiple sequential round-trips. Each invocation forces the model to inspect intermediate results before issuing the next tool payload, increasing API latency, token consumption, and the risk of instruction drift. Programmatic tool calling (PTC) resolves this bottleneck by allowing the agent to construct and execute Emacs Lisp orchestration scripts in an isolated sandbox runtime. Tool primitives, control flow, loops, and intermediate data transformations execute within a single turn.

### Setup in SKILL.md
Agent skills defined in `SKILL.md` register permitted tool primitives by declaring a `ptc-primitives` list in their YAML frontmatter header. Frontmatter properties are extracted during skill initialisation and persisted into `gptel--known-presets`. When PTC primitives are active, the pipeline step `macher-agent-sandbox-append-ptc-directive` appends PTC prompt hints to `:hidden-directives`, directing the agent to use the `ptc_execution` tool for script execution through `macher-agent--inject-ptc-prompt`. In addition, frontmatter can specify an initial request `boot-directive`, which is stored in `gptel--known-presets` and set as `macher-agent--boot-directive`.

PTC tool use is described in the language model system directive:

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

### Interactive and language model usage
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

### Detached interactive PTC

For use cases that involve interacting with tools from elisp, a detached sandbox can be used interactively.

```elisp
(defun macher-agent-dispatch-delegation ()
  "Dispatch the task delegation script and tear down the proxy root when finished."
  (interactive)
  (message "Delegation script dispatched to ephemeral background buffer...")
  (macher-agent-execute-detached-ptc (:reap t
                                      :presets '(macher-agent-plan)
                                      :primitives '(spawn-subagent delegate-tasks-to-subagents))
    (let* ((agent1 (spawn-subagent "agent1" '("macher-agent-worker")))
           (agent2 (spawn-subagent "agent2" '("macher-agent-worker")))
           (results (delegate-tasks-to-subagents
                     (list
                      (list :buffer_name agent1 :instructions "What is the capital of France?")
                      (list :buffer_name agent2 :instructions "What is the capital of Spain?")))))
      results)))
```

## Recursive agent swarms

### Problem statement
Deeply nested, stateful computations or linear sequence calculations across distributed subagents often encounter call stack depth limitations or saturate context windows if managed by a single coordinator. The recursive agent swarm pattern constructs a linear, asynchronous recursive chain. Each subagent in the chain computes an intermediate state step, spawns a single child subagent, and passes the updated state forward down the chain before forwarding the final computed result back up upon completion.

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
The recursive chain executes through sequential asynchronous continuations. Flattening tail calls eliminates stack recursion limits, allowing deep recursive agent chains to execute safely without memory leaks or stack exhaustion.

## Sandboxed compute (PAL - program-aided language models)

### Problem statement
Language models frequently introduce subtle arithmetic errors or hallucinate results when performing complex numerical calculations, precise string manipulation, or algorithmic transformations purely through token prediction. Program-aided language models (PAL) separate non-deterministic reasoning from deterministic calculation. Reasoning logic is expressed as executable code, which is dispatched to an isolated sandbox tool to compute exact outputs.

### Emacs Lisp evaluation tool
The Emacs Lisp evaluation tool executes code using `macher-agent-ptc-execution-tool`, capturing output or errors. The `ptc_execution` tool is the standard tool for PAL and is bundled directly with `macher-agent`:

```elisp
(setq macher-agent-ptc-execution-tool
      (gptel-make-tool
       :name "ptc_execution"
       :description "Execute an Emacs Lisp orchestration script. Use this to orchestrate multiple tools, spawn subagents, and handle complex asynchronous workflows in a single step."
       :category "execution"
       :include nil
       :args '((:name "script"
                :type "string"
                :description "The Emacs Lisp script to execute. Use standard let*, mapcar, dolist, and permitted tool primitives."))
       :async t
       :function (lambda (callback &rest tool-args)
                   (let* ((fsm (macher-agent-get-active-fsm))
                          (context (if fsm (macher-agent-gptel-context-from-fsm fsm) (bound-and-true-p macher-agent--persistent-context)))
                          (payload (if (keywordp (car tool-args)) tool-args (car tool-args)))
                          (script (plist-get payload :script))
                          (native-fn (get 'macher-agent-ptc-execution-tool 'ptc-function)))
                     (funcall native-fn script context callback)))))

(put 'macher-agent-ptc-execution-tool 'ptc-function
     (lambda (script context callback)
       (if script
           (let* ((target-buf (or (when (macher-agent-context-p context)
                                    (macher-agent-context-origin-buffer context))
                                  (current-buffer)))
                  (active-prims '(spawn-subagent spawn_subagent delegate-tasks-to-subagents delegate_tasks_to_subagents execute-subagents execute_subagents)))
             (macher-agent-execute-ptc-script
              script context target-buf
              (lambda (res) (funcall callback res))
              (lambda (err) (funcall callback err))
              active-prims))
         (error "No script provided for PTC execution"))))
```

### External runtime evaluation tool (Deno example)
For JavaScript and TypeScript environments, custom tools can be registered to evaluate scripts through external runtimes. Note that `eval-deno` is an illustrative user extension example:

```elisp
(setq macher-agent-eval-deno-tool
      (gptel-make-tool
       :name "eval_deno"
       :description "Evaluate JavaScript or TypeScript code to perform mathematical operations, string manipulation, or data generation."
       :category "execution"
       :args '((:name "code"
                :type "string"
                :description "The JavaScript or TypeScript code to evaluate. Use console.log() to output the final result."))
       :async t
       :function (macher-agent-with-presentation-context (code)
                   (let* ((native-fn (get 'macher-agent-eval-deno-tool 'ptc-function))
                          (res (funcall native-fn code context)))
                     (format "EVALUATION RESULT:\n%s" res)))))

(put 'macher-agent-eval-deno-tool 'ptc-function
     (lambda (code _context)
       (let ((temp-file (make-temp-file "macher-eval-" nil ".ts")))
         (with-temp-file temp-file
           (insert code))
         (unwind-protect
             (with-temp-buffer
               (call-process "deno" nil t nil "run" temp-file)
               (string-trim (buffer-string)))
           (delete-file temp-file)))))
```

### Usage explanation
The agent invokes these compute tools when precision calculations or programmatic data generation are required. The Emacs Lisp tool safely evaluates forms within a restricted sandbox environment, preventing unauthorised side effects. The Deno tool writes the provided TypeScript code to a temporary file, executes it in a separate process, captures standard output, and removes the temporary file upon completion.

## Self-evolving agent

### Problem statement
Pre-configured agent skills cannot anticipate every runtime requirement, domain rule, or dynamic project architecture encountered during execution. The self-evolving agent pattern allows an orchestrator agent to create new skill definitions on demand. The orchestrator writes new `SKILL.md` files directly to the workspace, enabling immediate creation and execution of specialised subagent roles.

### Evolution workflow
```mermaid
graph TD
    user --> |task| orchestrator
    orchestrator --> |preset created by orchestrator| test-worker
```

### Dynamic skill creation and subagent execution
1. Write a new skill definition file using `write_file_in_workspace` at path `skills/test-worker/SKILL.md`. The file must contain a YAML frontmatter block declaring the skill metadata, optional `boot-directive`, and allowed tools, followed by the system instruction prompt:

```markdown
---
name: "test-worker"
description: "A test worker preset for testing subagent submission."
boot-directive: "Verify workspace dependencies before commencing task."
allowed-tools:
  - submit_task_result
---
You are a test subagent. Complete the task given to you and report back using the `submit_task_result` tool.
```

2. Spawn a subagent buffer (for example, `*test-subagent*`) using `spawn_subagent`, referencing the newly written preset `"test-worker"` in the `presets` array.
3. Assign the task to the subagent using `delegate_tasks_to_subagents`, matching the target `buffer_name` and supplying `["test-worker"]` in the `presets` array.
4. The spawned subagent executes with the dynamically generated skill instructions and returns its completed work through `submit_task_result`.

## Graph-based workflows

### Problem statement
Complex workflows frequently require state machines with conditional branching, node-based transitions, and cyclic execution paths that linear prompting structures cannot guarantee. Graph-based workflows implement state machine execution natively in Emacs Lisp. This engine enables multi-node agent pipelines to sequence discrete steps, dispatching agent-to-agent operations and awaiting completion cleanly.

### Complete graph engine implementation
The core structure for defining and evaluating the state machine relies on a unified association list. The execution collapses into a straightforward loop that evaluates the current node and looks up the `:next` property to determine the routing destination:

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
Node functions accept a state property list, modify parameters, and return the updated state. When querying a language model, the node dispatches a message payload using `macher-agent-a2a-dispatch`, waits for response generation via process output polling, and extracts the resulting text:

```elisp
(defun macher-agent-extract-last-response (buffer)
  "Extract the final response block from BUFFER."
  (with-current-buffer buffer
    (save-excursion
      (goto-char (point-max))
      (buffer-substring
       (or (previous-single-property-change (point-max) 'gptel)
           (when (re-search-backward (concat "^" (regexp-quote (gptel-prompt-prefix-string))) nil t)
             (line-beginning-position 2))
           (point-min))
       (point-max)))))

(defun my-node-human-input (state)
  "Set the discrete task instruction for the upcoming turn."
  (let ((prompt (plist-get state :prompt)))
    (plist-put state :instruction prompt)))

(defun my-node-ai-response (state)
  "Query the language model using subagent execution across the persistent graph buffer."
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

    (plist-put state :buffer_name target-buffer)
    (plist-put state :response response-text)))
```

### Executing the pipeline
To execute the pipeline, assemble the node definitions and edge mappings into an association list. Each node acts as a key that points to a property list containing its action function and its next destination:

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

## Agent-native artefacts (visual recap through Org-Babel)

### Problem statement
Reviewing extensive code changes across multiple workspace files, schema updates, or API alterations through raw diff outputs requires substantial cognitive effort. Agent-native visual recaps synthesise complex workspace diffs into structured Emacs Org-Babel documents. These recaps combine high-level architectural narratives, API tables, annotated code diffs, and text-based user interface wireframes, giving reviewers a clear structural map of changes before examining raw source code.

### Visual recap skill and canonical shape
The `visual-recap` skill analyses Git diffs, file statistics, and source context using `read_file_in_workspace` and writes a complete recap document through `write_file_in_workspace`. Recaps follow a strict canonical structure:
1. User interface impact wireframes using text-based ASCII representations in `#+begin_example` blocks (included whenever layouts or interaction flows change).
2. Outcome narrative detailing what changed and why across one to three prose paragraphs.
3. Data model and API changes organised into Org tables and `#+begin_src` code blocks.
4. Changed files list displaying status indicators (added, modified, deleted) in Org list format.
5. Key change highlights featuring focused `#+begin_src diff` code blocks with concise Org text annotations.

### Complete Org-Babel user interface wireframe example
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
## Bot mode (Grok bot pattern)

<img alt="BotMode" src="https://github.com/user-attachments/assets/2d928ebc-8241-44e1-9212-07d30b283151" />

### Problem statement
Standard agent workflows spawn transient subagents for isolated tasks and destroy the subagent buffer when execution completes. This lifecycle model introduces significant latency and memory loss in complex projects that require continuous domain expertise. Repeatedly recreating specialist subagents incurs prompt token overhead, resets conversation history, and discards resident working state. The Bot Mode pattern transforms agent profiles into long-lived, persistent resident bots. Resident bots maintain continuous memory, warm tool caches, and distinct domain personas inside dedicated buffers, ready to receive and execute delegated tasks without buffer teardown.

### Architecture of resident specialist bots
In Bot Mode, each specialist bot operates inside a dedicated, named Emacs buffer (such as `*db-architect*` or `*security-auditor*`). A resident specialist bot maintains four discrete operational layers:

1. **Dedicated role and persona**: A tailored system prompt configured through `gptel-system-prompt` and behavioural rules declared in its skill definition.
2. **Individual model configuration**: An independent language model backend and parameter profile (such as `gptel-backend`, `gptel-model`, and temperature) chosen specifically for the domain role.
3. **Resident memory and state**: Continuous conversation history and local Virtual File System context preserved across repeated task turns without context loss.
4. **Specialised skill presets**: Scoped toolsets and execution directives loaded from `SKILL.md` presets, ensuring that the bot retains only the capabilities necessary for its specific domain.

### Event suspension with wait_for_message
To remain resident without running idle polling loops or terminating the buffer session, specialist bots use the `wait_for_message` tool.

1. Upon initialisation or after completing an assigned task, the bot invokes `wait_for_message`.
2. The tool captures the buffer name of the bot and registers a resumption closure in `macher-agent--pending-callbacks`.
3. The framework suspends bot execution while keeping the Emacs buffer alive. The cleanup flag `macher-agent--ready-to-reap` remains unset.
4. When an incoming task arrives, the framework resolves the pending callback in `macher-agent--pending-callbacks`, injects the message payload into the buffer, and resumes the language model turn.

### Point-to-point communication and peer dispatch
Resident bots communicate directly with orchestrators and peer specialist bots using point-to-point message dispatch:

- **Point-to-point dispatch (`send_message`)**: An orchestrator or peer bot transmits instructions directly to a named resident bot using `send_message`. The tool delivers an asynchronous agent-to-agent payload through `macher-agent-a2a-dispatch` without blocking the sender.
- **Autonomous peer collaboration**: Peer bots can communicate laterally by invoking `send_message` on each other, allowing specialist bots to collaborate on complex subtasks without routing intermediate dialogue through a central orchestrator.

### Resident bot interaction flow
```mermaid
sequenceDiagram
    participant Orchestrator as Orchestrator Agent
    participant Architect as *db-architect* Bot
    participant Security as *security-auditor* Bot

    Note over Architect,Security: Bots initialised and suspended with wait_for_message
    Orchestrator->>Architect: send_message(:buffer_name "*db-architect*", :message "Design schema for user sessions")
    Note over Architect: Woken by A2A dispatch
    Architect->>Security: send_message(:buffer_name "*security-auditor*", :message "Audit token storage in session schema")
    Note over Security: Woken by A2A dispatch
    Security->>Architect: submit_task_result(:final_answer "Token storage verified and approved")
    Note over Security: Suspends with wait_for_message
    Architect->>Orchestrator: submit_task_result(:final_answer "Schema complete and verified with security auditor")
    Note over Architect: Suspends with wait_for_message
```

### Resident specialist skill definition
Specialist bots declare their persistent capabilities and permitted tools in a `SKILL.md` file:

```markdown
---
name: "db-architect"
description: "A resident database architect bot that manages schemas and queries."
allowed-tools:
  - wait_for_message
  - send_message
  - submit_task_result
  - read_file_in_workspace
  - write_file_in_workspace
boot-directive: "Initialise database connection state and await instructions."
---
You are a resident database architect bot. You maintain persistent schema state and assist peer agents with data modelling and query optimisation.

OPERATING DIRECTIVES:
1. Complete assigned tasks and return final responses using `submit_task_result`.
2. When you require assistance from peer specialists (such as security audits), dispatch instructions using `send_message`.
3. After completing all operations or when idle, call `wait_for_message` immediately to suspend execution and await incoming tasks.
```

### Emacs Lisp configuration and inter-bot dispatch

The following Emacs Lisp configuration demonstrates resident bot initialisation, model parameter assignment, and point-to-point message dispatch between peer bots. The initialised bot uses its configured preset and boot directive to invoke `wait_for_message` naturally on startup:

```elisp
(defun macher-agent-init-resident-bot (name preset backend model)
  "Initialise a persistent resident specialist bot buffer.
NAME is the target buffer name.
PRESET is the skill preset symbol or string.
BACKEND is the gptel backend configuration.
MODEL is the language model identifier string."
  (let ((buf (macher-agent-add-subagent name (list preset) (current-buffer))))
    (with-current-buffer buf
      ;; Configure dedicated model and backend parameters
      (setq-local gptel-backend backend)
      (setq-local gptel-model model)
      ;; Mark buffer as persistent resident bot to prevent automatic teardown
      (setq-local macher-agent--is-background t)
      (setq-local macher-agent--is-ephemeral nil)
      (setq-local macher-agent--ready-to-reap nil))
    ;; The applied preset boot directive instructs the bot to invoke wait_for_message naturally
    buf))

(defun macher-agent-dispatch-to-bot (target-bot message callback)
  "Dispatch a task MESSAGE to TARGET-BOT and handle response through CALLBACK."
  (let* ((task-id (format "bot-task-%04x" (random #xffff)))
         (payload (macher-agent-make-a2a-payload
                   :type 'SEND_MESSAGE
                   :task-id task-id
                   :payload (list :instructions message)
                   :metadata (list :buffer_name target-bot
                                   :background t
                                   :suppress-patch t))))
    ;; Transmit payload through the agent-to-agent dispatch pipeline
    (macher-agent-a2a-dispatch
     (list payload)
     (lambda (results)
       (when (functionp callback)
         (funcall callback (aref results 0)))))))

;; Initialise resident specialist bots with custom configurations
(macher-agent-init-resident-bot
 "*db-architect*"
 "db-architect"
 gptel-backend
 "gpt-4o")

(macher-agent-init-resident-bot
 "*security-auditor*"
 "security-auditor"
 gptel-backend
 "claude-3-7-sonnet")

;; Dispatch task from orchestrator to resident specialist bot
(macher-agent-dispatch-to-bot
 "*db-architect*"
 "Draft table definitions for user session storage."
 (lambda (result)
   (message "Database architect completed task: %s"
            (plist-get result :payload))))
```

