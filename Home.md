# Macher Agent Cookbook

The Macher Agent Cookbook is a reference guide for multi-agent workflows, agentic patterns, UI integration, and lifecycle hooks in Emacs. It provides architectural blueprints, configuration examples, and code patterns for building and managing autonomous agents within the Emacs environment.

## Table of contents

- [Part 1: Orchestration and delegation patterns](https://github.com/elij/macher-agent/wiki/Orchestration-and-Delegation-Patterns)
- [Part 2: Advanced agentic patterns](https://github.com/elij/macher-agent/wiki/Advanced-Agentic-Patterns)
- [Part 3: UI, UX, and lifecycle management](https://github.com/elij/macher-agent/wiki/UI-UX-and-Lifecycle-Management)
- [Part 4: Architecture, hooks, and integrations](https://github.com/elij/macher-agent/wiki/Architecture-Hooks-and-Integrations)

## Standard setup

`macher-agent` operates through explicit global installation and buffer-local minor mode activation:

- `(macher-agent-install)`: Runs globally to register `gptel` and `macher` advices, wrap tools, and configure workspace hooks.
- `macher-agent-mode`: Enables session management, prompt transformers, and tool scopes buffer-locally, typically attached via `(add-hook 'gptel-mode-hook #'macher-agent-mode)`.

## Cookbook patterns

### Part 1: Orchestration and delegation patterns

* Parallel sub-agent execution: Distributes isolated tasks across concurrent sub-agent processes and merges the resulting outputs upon completion using an orchestrator-worker model powered by point-to-point Agent-to-Agent (A2A) dispatch (`macher-agent-a2a-dispatch`).
* Hierarchical swarm: Constructs nested tree configurations to delegate granular tasks downstream and aggregate results layer by layer, preventing context window saturation at the root node.
* Dependency graph waves: Executes multi-stage pipelines where execution waves are gated by Virtual File System data dependencies and semaphores using point-to-point callback locks (`ACQUIRE_LOCK` handled via `macher-agent--vfs-a2a-callback`).
* Critic-refiner loop: Implements a cyclic do-while feedback loop between a generator agent writing content and a read-only critic agent evaluating output against specific criteria.
* Peer-to-peer agent teams: Enables decentralised, lateral collaboration between independent agents exchanging messages via point-to-point A2A callbacks without a central event bus.
* Sequential state handoffs: Passes compressed context and task state sequentially from a terminating agent to a fresh instance to avoid context window degradation.

### Part 2: Advanced agentic patterns

* Self-evolving agents: Enables agents to write new skill definitions directly to the Virtual File System at runtime and immediately spawn sub-agents configured with those dynamic capabilities.
* Graph-based workflows: Builds deterministic, node-based state machine workflows natively in Emacs Lisp using explicit node functions, transition edges, and state loops.
* Sandboxed program-aided execution: Integrates programmatic evaluation environments, such as sandboxed Emacs Lisp or external runtimes, to execute code for exact calculation and data generation.
* Agent-native visual recaps: Synthesises complex code modifications into structured Emacs Org-Babel documents containing visual wireframes, API summaries, and annotated diff blocks.
* Tail-call recursive swarms: Executes deeply nested or unbounded recursive agent chains by flattening tail calls and eliminating stack recursion limits.

### Part 3: UI, UX, and lifecycle management

* Sub-agent window display hooks: Manages sub-agent interaction windows dynamically by binding custom Emacs display functions to dedicated window split configurations.
* Child frame pop-up stacks: Renders non-intrusive, floating status pop-ups for active sub-agents using posframe overlay child frames stacked at screen boundaries.
* Auto-resuming saved conversations: Restores `gptel-mode` and `macher-agent-mode` conversation sessions automatically when opening saved markdown files containing model configuration local variables.
* Real-time header-line tracking: Displays active LLM state, sub-agent execution status, and pending background tasks directly in the Emacs buffer header line.
* Mid-flight thought injection: Queues steering instructions and manual guidance while an agent is executing background tasks, automatically inserting context into the next turn.

### Part 4: Architecture, hooks, and integrations

* Standard setup and buffer initialisation: Configures the package through explicit global installation (`macher-agent-install`) and buffer-local minor mode activation (`macher-agent-mode`).
* Point-to-point A2A architecture: Operates via a reducer pipeline and point-to-point callback binding (`macher-agent--vfs-a2a-callback` and `macher-agent-a2a-dispatch`), replacing legacy event buses.
* Refactored hidden directives pipeline: Accumulates hidden directives dynamically through pipeline steps, embedding directive text in tool descriptions and injecting boot directives on initial request.
* Model-specific context character limits: Configures context clipping using a model-to-character limit alist (`macher-agent-max-context-chars`) resolved via `macher-agent--get-max-context-chars`.
* Safe handlers for hallucinated tool calls: Intercepts unrecognised tool calls using around advice to inject phantom tool structures and prevent runtime errors.
* Inline LaTeX preview rendering: Automatically renders embedded mathematical previews within active chat buffers and refreshes them following LLM response generation.
* Key command mapping matrix: Maps command-line interaction patterns, such as branching, thought injection, and context pruning, to Emacs-native functions.
* Event-driven lifecycle hooks: Intercepts session events, tool calls, permission requests, and execution errors by hooking into the lifecycle execution pipeline.
* Virtual File System staging: Isolates file and buffer edits inside an in-memory Virtual File System, utilising point-to-point resource lock callbacks (`macher-agent--vfs-a2a-callback`), allowing interactive diff review before committing changes to physical storage.
