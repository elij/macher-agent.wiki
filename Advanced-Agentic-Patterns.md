# Part 2: Advanced agentic patterns

## Programmatic tool calling (PTC)

### Problem statement
Executing chained tool calls through language models traditionally requires multiple sequential round-trips. Each invocation forces the model to inspect intermediate results before issuing subsequent payloads. This increases latency and token consumption.

Programmatic tool calling (PTC) resolves this bottleneck. The agent constructs and executes Emacs Lisp orchestration scripts inside an isolated sandbox. Tool primitives, loops, and data transformations execute within a single turn.

### Setup in SKILL.md
Agent skills defined in `SKILL.md` register permitted tool primitives by declaring `ptc-primitives` in their YAML frontmatter header. Frontmatter properties are extracted during skill initialisation and persisted into `gptel--known-presets`.

When PTC primitives are active, `macher-agent-sandbox-append-ptc-to-transmission` appends PTC prompt hints to directives. This guides the agent to use `ptc_execution`. Frontmatter can also specify a `boot-directive`. This is stored in `gptel--known-presets` and set as `macher-agent-boot-directive`.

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
  (format \"Aggregated Results:\\n%s\" results))"))
```

<p align="center" width="100%"><img alt="PTC-execution" src="https://github.com/user-attachments/assets/bac858ef-61e0-439f-87ee-9b950d30ebe3" /></p>

### Detached interactive PTC

For use cases that involve interacting with tools from elisp, a detached sandbox can be used interactively.

```elisp
(defun macher-agent-dispatch-delegation ()
  "Dispatch the task delegation script and tear down the proxy root when finished."
  (interactive)
  (message "Delegation script dispatched to ephemeral background buffer...")
  (macher-agent-sandbox-execute-detached-ptc (:reap t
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

### PTC-only mode

Instead of declaring individual tool schemas alongside `ptc_execution`, global PTC-only mode exposes only `ptc_execution` to the model while converting every other enabled tool for the turn (including auto-injected tools) into an allow-listed Emacs Lisp function inside the PTC sandbox.

Enable PTC-only mode globally with `macher-agent-sandbox-ptc-only`:

```elisp
(setq macher-agent-sandbox-ptc-only t)
```

When `macher-agent-sandbox-ptc-only` is non-nil:

- `macher-agent-sandbox-apply-ptc-only-to-transmission` strips all non-PTC tools from the outgoing tool list and appends a compact PTC-only directive instructing the model to discover tools on demand.
- Inside `ptc_execution`, the agent inspects available tools with `(list-ptc-tools)` (which returns canonical hyphenated function names and short descriptions) and loads full parameter signatures and calling rules on demand with `(describe-ptc-tool "function-name")` or `(describe-ptc-tool '("fn1" "fn2"))`. Because the enabled tool set can change between turns as skills activate or deactivate, schemas are queried dynamically rather than sent upfront on every turn.
- Skills that set `disable-local-tools: true` (such as provider-hosted remote search skills) keep local tools disabled and omit `ptc_execution` even when `macher-agent-sandbox-ptc-only` is enabled.
- Script execution yields cooperatively to the Emacs event loop when `macher-agent-sandbox-async-yield` is non-nil (default `t`), bounded by `macher-agent-sandbox-time-slice-seconds` (`0.015` seconds per slice) and `macher-agent-sandbox-max-cpu-seconds` (`30.0` seconds cumulative interpreter CPU time, excluding asynchronous tool waits).
- Running `gptel-abort` during an active `ptc_execution` call cancels pending cooperative-yield timers, prevents late asynchronous child tool callbacks from writing stale results or advancing the finite-state machine, cleans up temporary sandbox buffers, aborts active child subagents spawned by the context, and transitions the request to `ABRT`.

Example discovery and invocation inside a single `ptc_execution` script:

```elisp
(let* ((available (list-ptc-tools))
       (schema (describe-ptc-tool '("inspect-context" "edit-context"))))
  (list :available available :schema schema))
```

## Recursive agent swarms

### Problem statement
Deeply nested computations across distributed subagents often encounter call stack depth limitations. Managing them through a single coordinator saturates context windows.

The recursive agent swarm pattern constructs a linear, asynchronous recursive chain. Each subagent in the chain computes an intermediate state step. It spawns a single child subagent and passes the updated state forward. Upon reaching the base case, the final result returns back up the chain.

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
The Emacs Lisp evaluation tool executes code using `macher-agent-ptc-execution-tool`, capturing output or errors. The `ptc_execution` tool is the standard tool for PAL and is bundled with `macher-agent-sandbox`:

```elisp
(setq macher-agent-ptc-execution-tool
      (gptel-make-tool
       :name "ptc_execution"
       :description "Execute an Emacs Lisp orchestration script."
       :category "execution"
       :include nil
       :args '((:name "script" :type "string" :description "The Emacs Lisp script to execute."))
       :async t
       :function (lambda (callback script)
                   (let* ((fsm (macher-agent-get-active-fsm))
                          (info (when fsm (ignore-errors (gptel-fsm-info fsm))))
                          (primitives (when info (plist-get info :ptc-primitives)))
                          (origin-buf (or (when info (plist-get info :buffer))
                                          (current-buffer)))
                          (ctx (or (macher-agent-resolve-context origin-buf)
                                   (bound-and-true-p macher-agent-persistent-context))))
                     (macher-agent-sandbox-execute-ptc-script
                      script
                      ctx
                      origin-buf
                      callback
                      callback
                      primitives)))))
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
The agent invokes these compute tools when precision calculations or programmatic data generation are required. The Emacs Lisp tool safely evaluates forms within a restricted sandbox, preventing unauthorised side effects.

The Deno tool writes TypeScript code to a temporary file. It executes the file in an external process, captures output, and deletes the temporary file.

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
Node functions accept a state property list, modify parameters, and return updated state.
When querying a model, the node dispatches a payload through `macher-agent-a2a-dispatch`.
It waits for response generation using process output polling, then extracts the resulting text:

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
Reviewing extensive code changes across multiple workspace files or API alterations through raw diffs requires substantial cognitive effort. Agent-native visual recaps synthesise complex workspace diffs into structured Emacs Org-Babel documents.

These recaps combine high-level architectural narratives, API tables, annotated diffs, and text wireframes. Reviewers receive a clear structural map before inspecting raw code.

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
## Auto skills using the use_skill tool

### Problem statement
Agents require diverse capabilities across long-running sessions. However, loading all tools simultaneously overwhelms context windows. Presenting agents with static capabilities restricts their capacity for dynamic adoption of specialised domain knowledge.

The `use_skill` tool resolves this limitation. It provides the agent with a catalogue of available skills for dynamic activation of specialised presets. The agent completes the domain task using focused toolsets and ensures automatic restoration of its baseline profile upon completion.

### Dynamic skill directive injection
When the `use_skill` tool is enabled agents have an awareness of all the available skills. When a prompt requires one of these skills they are able to apply the skill (preset) and have the directive/tools applied allowing them to operate in that persona.

### Interactive usage
Interactive invocation of the `use_skill` tool occurs when the agent encounters tasks outside its active domain. The tool accepts the requested skill name and optional instructions.

```elisp
(:name "use_skill" :args (:name "elisp-reviewer"))
```

The system activates the `elisp-reviewer` skill, updates the transmission state, enabling the tools and directives for that skill. The framework then restores the original preset once that task is complete.

## Skills with remote tools

### Problem statement
Some tasks rely on provider-hosted capabilities, for example Gemini Google Search grounding or URL context retrieval, rather than local workspace or orchestration tools. Passing local tool schemas alongside provider-hosted tools causes schema conflicts or unintended local tool calls.

Configuring a skill with `disable-local-tools: true` instructs `macher-agent` to omit local `gptel-tools`, programmatic tool calling primitives, dynamic memory tools, and `submit_task_result` directives, forwarding the declared `allowed-tools` entries as provider request parameters instead.

### Setup in SKILL.md
Declare `disable-local-tools: true` in the YAML frontmatter alongside `exclusive: true`, the target `model` (and optional `backend`), and the remote tool identifiers in `allowed-tools`:

```markdown
---
name: google-search
description: Grounds responses in live Google Search results via Gemini without local workspace tools.
model: gemini-flash-latest
exclusive: true
disable-local-tools: true
allowed-tools: [google_search]
---

# Google Search Grounding Persona

You answer factual, current, and external queries using Gemini's built-in Google Search grounding. Local workspace and orchestration tools are disabled while this skill is active.

## Core directives
1. Ground claims in search results: verify dates, scores, versions, and recent events against retrieved web results rather than relying on static training memory.
2. Cite sources inline: name the publication, official site, or match report alongside key facts and dates.
3. Reply directly in text: provide a clear, self-contained answer directly in your response without attempting to call local tools.
```

### Execution and isolation behaviour
1. Buffer activation via `macher-agent-use-skill` sets `gptel--request-params`, clears `gptel-tools`, and enables `macher-agent-disable-local-tools` in the buffer. Hot-editing `SKILL.md` in the Virtual File System updates the active request parameters on live state machines, and removing `disable-local-tools` restores local tool resolution on the next turn.
2. Inline invocation via `@google-search` isolates the override to the outgoing transmission buffer and finite-state machine, leaving the main chat buffer's `gptel-backend`, `gptel-model`, `gptel-tools`, and `gptel--request-params` unchanged.
3. Prior local tool blocks in the wire buffer are flattened into plain text by `macher-agent--flatten-prompt-tool-regions` and `macher-agent-sanitize-prompts-for-toolless` so the remote backend does not receive local `functionCall` or `functionResponse` parts alongside server tools.

### Delegation and inline usage
Remote-tool skills can be activated at the buffer level, invoked inline with `@google-search`, or assigned to a subagent via `spawn_subagent` and `delegate_tasks_to_subagents`:

```lisp
(delegate_tasks_to_subagents
 :tasks [(:buffer_name "*web-search*"
          :presets ["google-search"]
          :instructions "Find the latest release notes and cite the official announcement.")])
```

Because `submit_task_result` is disabled in this mode, the delegated subagent replies in plain text and completes through post-response handling. Mid-turn activation through `use_skill` is rejected for skills with `disable-local-tools: true`, as `use_skill` updates local tool scopes within an active turn rather than switching wire-level server schemas.

## Bot mode (Grok bot pattern)

Bot mode provides persistent conversational specialist agents in dedicated buffers. The bot retains continuous dialogue context, loaded toolsets, and project state across multiple user interaction turns.

<img alt="BotMode" src="https://github.com/user-attachments/assets/2d928ebc-8241-44e1-9212-07d30b283151" />
