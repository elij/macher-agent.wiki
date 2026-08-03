# Macher Agent Cookbook

The Macher Agent Cookbook is a reference guide for multi-agent workflows, agentic patterns, UI integration, and lifecycle hooks in Emacs. It provides architectural blueprints, configuration examples, and code patterns for building and managing autonomous agents within the Emacs environment.

## Table of contents

- [Part 1: Orchestration and delegation patterns](https://github.com/elij/macher-agent/wiki/Orchestration-and-Delegation-Patterns)
- [Part 2: Advanced agentic patterns](https://github.com/elij/macher-agent/wiki/Advanced-Agentic-Patterns)
- [Part 3: UI, UX, and lifecycle management](https://github.com/elij/macher-agent/wiki/UI-UX-and-Lifecycle-Management)
- [Part 4: Architecture, hooks, and integrations](https://github.com/elij/macher-agent/wiki/Architecture-Hooks-and-Integrations)

## Cookbook patterns

### Part 1: Orchestration and delegation patterns

* Parallel subagent execution: Distributes isolated tasks across concurrent subagent processes and merges the resulting outputs upon completion using an orchestrator-worker model powered by `macher-agent-a2a-await-tasks` and event bus notification (`SEND_MESSAGE` / `ARTIFACT_UPDATE`).
* Hierarchical swarm: Constructs nested tree configurations to delegate granular tasks downstream and aggregate results layer by layer, preventing context window saturation at the root node.
* Dependency graph waves: Executes multi-stage pipelines where execution waves are gated by Virtual File System data dependencies and semaphores using `ACQUIRE_LOCK` and `LOCK_GRANTED` events.
* Critic-refiner loop: Implements a cyclic do-while feedback loop between a generator agent writing content and a read-only critic agent evaluating output against specific criteria.
* Peer-to-peer agent teams: Enables decentralised, lateral collaboration between independent agents exchanging `SEND_MESSAGE` and `ARTIFACT_UPDATE` events over `macher-agent-workspace-event-bus` without central orchestration.
* Sequential state handoffs: Passes compressed context and task state sequentially from a terminating agent to a fresh instance to avoid context window degradation.

### Part 2: Advanced agentic patterns

* Self-evolving agents: Enables agents to write new skill definitions directly to the Virtual File System at runtime and immediately spawn subagents configured with those dynamic capabilities.
* Graph-based workflows: Builds deterministic, node-based state machine workflows natively in Emacs Lisp using explicit node functions, transition edges, and state loops.
* Sandboxed program-aided execution: Integrates programmatic evaluation environments, such as sandboxed Emacs Lisp or external runtimes, to execute code for exact calculation and data generation.
* Agent-native visual recaps: Synthesises complex code modifications into structured Emacs Org-Babel documents containing visual wireframes, API summaries, and annotated diff blocks.
* Tail-call recursive swarms: Executes deeply nested or unbounded recursive agent chains by flattening tail calls and eliminating stack recursion limits.

### Part 3: UI, UX, and lifecycle management

* Subagent window display hooks: Manages subagent interaction windows dynamically by binding custom Emacs display functions to dedicated window split configurations.
* Child frame pop-up stacks: Renders non-intrusive, floating status pop-ups for active subagents using posframe overlay child frames stacked at screen boundaries.
* Auto-resuming saved conversations: Restores gptel conversation modes automatically when opening saved markdown files containing model configuration local variables.
* Real-time header-line tracking: Displays active LLM state, subagent execution status, and pending background tasks directly in the Emacs buffer header line.
* Mid-flight thought injection: Queues steering instructions and manual guidance while an agent is executing background tasks, automatically inserting context into the next turn.

### Part 4: Architecture, hooks, and integrations

* Event-driven architecture: Centers around `macher-agent-workspace-event-bus`, processing event payloads including `SEND_MESSAGE`, `ARTIFACT_UPDATE`, `ACQUIRE_LOCK`, and `LOCK_GRANTED` alongside `macher-agent-a2a-await-tasks`.
* Inline LaTeX preview rendering: Automatically renders embedded mathematical previews within active chat buffers and refreshes them following LLM response generation.
* Key command mapping matrix: Maps command-line interaction patterns, such as branching, thought injection, and context pruning, to Emacs-native functions.
* Event-driven lifecycle hooks: Intercepts session events, tool calls, permission requests, and execution errors by hooking into the lifecycle execution pipeline.
* Virtual File System staging: Isolates file and buffer edits inside an in-memory Virtual File System, utilizing resource locks (`ACQUIRE_LOCK` and `LOCK_GRANTED`), allowing interactive diff review before committing changes to physical storage.
