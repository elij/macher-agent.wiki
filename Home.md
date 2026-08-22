# Macher Agent Cookbook

The Macher Agent Cookbook provides a reference guide for multi-agent workflows, agentic patterns, user interface integration, and lifecycle hooks in Emacs. It provides architectural blueprints, configuration examples, and code patterns for building and managing autonomous agents within the Emacs environment.

## Table of contents

- [Part 1: Orchestration and delegation patterns](https://github.com/elij/macher-agent/wiki/Orchestration-and-Delegation-Patterns)
- [Part 2: Advanced agentic patterns](https://github.com/elij/macher-agent/wiki/Advanced-Agentic-Patterns)
- [Part 3: UI, UX, and lifecycle management](https://github.com/elij/macher-agent/wiki/UI-UX-and-Lifecycle-Management)
- [Part 4: Architecture, hooks, and integrations](https://github.com/elij/macher-agent/wiki/Architecture-Hooks-and-Integrations)

## Standard setup

`macher-agent` operates through global package installation and buffer-local minor mode activation:

- `(macher-agent-install)`: Runs globally to register `gptel` and `macher` integrations, wrap tools with persistent Virtual File System contexts, and configure default workspace pipelines.
- `macher-agent-mode`: Enables session management, prompt transformers, and tool scoping buffer-locally, attached by adding `macher-agent-mode` to `gptel-mode-hook`.

## Cookbook patterns

### Part 1: Orchestration and delegation patterns

- Parallel subagent execution: Distributes isolated tasks across concurrent subagent processes and merges the resulting outputs upon completion using an orchestrator-worker model powered by point-to-point Agent-to-Agent dispatch (`macher-agent-a2a-dispatch`).
- Persistent specialist bots and resident bot mode: Creates named resident buffers configured with custom profiles, system instructions, and toolsets that remain active across turns, suspending execution with `wait_for_message` and receiving tasks through `send_message`.
- Hierarchical swarm: Constructs nested agent trees to delegate granular tasks downstream and aggregate results layer by layer, preventing context window saturation at the root node.
- Dependency graph waves: Executes multi-stage pipelines where execution waves are gated by Virtual File System data dependencies and semaphores using point-to-point callback locks.
- Critic-refiner loop: Implements a cyclic feedback loop between a generator agent writing content and a read-only critic agent evaluating output against specific quality criteria.
- Peer-to-peer agent teams: Enables decentralised collaboration between independent specialist agents exchanging messages through point-to-point callbacks and resident message queues.
- Sequential state handoffs: Passes compressed context and task state sequentially from a terminating agent to a fresh instance to avoid context window degradation.

### Part 2: Advanced agentic patterns

- Programmatic tool calling (PTC): Executes complex, multi-step tool workflows and transformations inside an isolated Emacs Lisp evaluation sandbox in a single request turn.
- Recursive agent swarms: Executes linear recursive agent chains by computing intermediate states and delegating downstream tasks asynchronously.
- Program-aided compute (PAL): Separates non-deterministic reasoning from exact deterministic calculation by evaluating scripts in isolated Emacs Lisp or external runtimes.
- Self-evolving agents: Enables orchestrator agents to write new skill definitions directly to the Virtual File System at runtime and spawn subagents configured with dynamic capabilities.
- Graph-based workflows: Builds deterministic, node-based state machine workflows natively in Emacs Lisp using explicit node functions, transition edges, and state loops.
- Agent-native visual recaps: Synthesises complex code modifications into structured Emacs Org-Babel documents containing visual wireframes, API summaries, and annotated diff blocks.

### Part 3: UI, UX, and lifecycle management

- Subagent window display hooks: Manages subagent interaction windows dynamically by binding custom Emacs display functions to dedicated window split configurations.
- Child frame pop-up stacks: Renders floating status pop-ups for active subagents using overlay child frames stacked at screen boundaries.
- Auto-resuming saved conversations: Restores `gptel-mode` and `macher-agent-mode` conversation sessions automatically when opening saved markdown files containing model configuration local variables.
- Real-time header-line tracking: Displays active language model state, subagent execution status, and pending background tasks directly in the Emacs buffer header line.
- Mid-flight thought injection: Queues steering instructions and manual guidance while an agent is executing background tasks, automatically inserting context into the next turn.

### Part 4: Architecture, hooks, and integrations

- Standard setup and buffer initialisation: Configures the package through explicit global installation (`macher-agent-install`) and buffer-local minor mode activation (`macher-agent-mode`).
- Plug-in model and pipeline registry: Extends core agent functionality by registering custom functions into named pipelines (`context-resolution`, `preset-composition`, `transmission`, `artifact-compose`, `payload-merge`) with explicit priority ordering.
- Point-to-point Agent-to-Agent architecture: Operates through a reducer pipeline and direct callback bindings (`macher-agent-a2a-dispatch`), eliminating intermediate message brokers.
- Hidden directives pipeline: Accumulates hidden directives dynamically through pipeline steps, embedding directive text in tool descriptions and injecting boot directives on initial request.
- Model-specific context character limits: Configures context clipping using a model-to-character limit association list (`macher-agent-max-context-chars`).
- Safe handlers for hallucinated tool calls: Intercepts unrecognised tool calls using around advice to inject phantom tool structures and prevent runtime errors.
- Inline LaTeX preview rendering: Automatically renders embedded mathematical previews within active chat buffers and refreshes them following response generation.
- Command mapping matrix: Maps terminal-based interaction patterns (such as branching, thought injection, and context pruning) to Emacs-native functions.
- Event-driven lifecycle hooks: Intercepts session events, tool calls, permission requests, and execution errors by hooking into the lifecycle execution pipeline.
- Virtual File System staging: Isolates file and buffer edits inside an in-memory Virtual File System, allowing interactive diff review before committing changes to physical storage.
