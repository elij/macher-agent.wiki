# Macher Agent cookbook

The Macher Agent cookbook provides a reference guide for multi-agent workflows, agentic patterns, user interface integration, and lifecycle hooks in Emacs. It provides architectural blueprints, configuration examples, and code patterns for building and managing autonomous agents within the Emacs environment.

## Table of contents

- [Part 1: Orchestration and delegation patterns](https://github.com/elij/macher-agent/wiki/Orchestration-and-Delegation-Patterns)
- [Part 2: Advanced agentic patterns](https://github.com/elij/macher-agent/wiki/Advanced-Agentic-Patterns)
- [Part 3: UI, UX, and lifecycle management](https://github.com/elij/macher-agent/wiki/UI-UX-and-Lifecycle-Management)
- [Part 4: Architecture, hooks, and integrations](https://github.com/elij/macher-agent/wiki/Architecture-Hooks-and-Integrations)

## Standard setup

`macher-agent` operates through global package installation and buffer-local minor mode activation:

- `(macher-agent-install)`: Runs globally to register pipeline steps, finite-state machine integrations, and global lifecycle hooks.
- `macher-agent-mode`: Enables session management buffer-locally. It wraps tools with persistent Virtual File System contexts and enforces tool scoping. Attach it to `gptel-mode-hook`.

## Cookbook patterns

### Part 1: Orchestration and delegation patterns

- Fork-join parallel execution (traditional subagents): Splits workloads into parallel fragments across concurrent subagents. Merges outputs upon completion using point-to-point dispatch (`macher-agent-a2a-dispatch`).
- Persistent specialist bots and resident bot mode: Creates named resident buffers configured with custom profiles and toolsets. Bots suspend execution with `wait_for_message` and receive instructions through `send_message`.
- The fire-and-forget worker (background tasks): Dispatches asynchronous background tasks without blocking the active orchestrator. Uses `execute_subagents` for non-blocking execution.
- Hub-and-spoke (hierarchical delegation): Constructs nested agent trees to delegate granular tasks downstream. Managers aggregate leaf worker results to prevent context saturation.
- Parallel execution in waves (dependency graphs): Enforces staged execution where subsequent waves depend on earlier Virtual File System changes. Workers coordinate using `wait_for_vfs_semaphore`.
- Do-while feedback loop (critic-refiner): Pairs a producer agent with a read-only critic agent. Generates, evaluates, and refines artefacts until quality standards are met.
- Peer-to-peer and lateral communication: Enables decentralised collaboration between independent specialist agents. Workers exchange messages and synchronise state without routing through a central orchestrator.
- Context-preserving handoff (linear continuations): Transfers operational state sequentially from an exhausted buffer to a fresh instance. Prevents context degradation during long-running tasks.

### Part 2: Advanced agentic patterns

- Programmatic tool calling (PTC): Executes multi-step tool scripts inside an isolated Emacs Lisp evaluation sandbox. Completes complex loops and transformations within a single turn.
- Recursive agent swarms: Executes linear recursive chains across asynchronous subagents. Each node computes intermediate state and delegates downstream.
- Sandboxed compute (PAL - program-aided language models): Separates non-deterministic reasoning from exact calculation. Evaluates code in an isolated sandbox to compute verified outputs.
- Self-evolving agent: Enables orchestrator agents to write new skill definitions directly to the Virtual File System. Spawns specialised subagents with dynamic capabilities.
- Graph-based workflows: Builds deterministic state machines natively in Emacs Lisp. Routes execution through explicit action functions and transition edges.
- Agent-native artefacts (visual recap through Org-Babel): Synthesises complex workspace diffs into structured Emacs Org-Babel documents. Includes text wireframes, outcome narratives, and diff blocks.
- Auto skills using the use_skill tool: Provides direct injection of available skills into dynamic instruction blocks. Supports auto activation of specialised presets and ensures automatic restoration of baseline configurations upon completion.
- Skills with remote tools: Configures provider-hosted tools (such as Gemini `google_search`) via `disable-local-tools: true`, omitting local workspace tools and flattening prior local tool history on outgoing turns.
- Bot mode (Grok bot pattern): Provides a persistent conversational agent mode within dedicated buffers. Maintains ongoing dialogue and task history across sessions.

### Part 3: UI, UX, and lifecycle management

- Subagent user interface pop-ups (window hooks): Controls subagent display windows through custom hooks. Supports bottom window splits and posframe child frame overlays.
- Inline LaTeX rendering (ratex.el): Parses mathematical formulas and displays graphical previews in real time. Refreshes rendered equations when responses stream into buffers.
- Auto-resuming saved conversations: Restores `gptel-mode` and `macher-agent-mode` sessions automatically when opening saved files containing model local variables.
- Interactive thought injection (/btw steering): Queues guidance while an agent executes background tasks. Injects user overrides into directives before subsequent evaluation turns.
- Context rewinding and branching (/rewind): Branches chat sessions into isolated buffers or rewinds conversation trees to previous checkpoints using `macher-agent-branch-chat`.

### Part 4: Architecture, hooks, and integrations

- Translating Claude Code commands to Macher: Maps terminal assistant commands to Emacs Lisp functions, interactive commands, and modular skill packages.
- Package installation and buffer initialisation: Configures the package through global framework registration (`macher-agent-install`) and buffer-local minor mode activation (`macher-agent-mode`).
- Plug-in model and pipeline registry: Extends agent capabilities by registering custom functions into named pipelines with explicit priority ordering.
- Instrumenting the tool lifecycle hooks: Monitors task completion and Virtual File System mutations using `macher-agent-task-flush-hook` and `macher-agent-context-mutated-hook`.
- Point-to-point Agent-to-Agent architecture: Coordinates agents through direct callback bindings (`macher-agent-a2a-dispatch`), eliminating intermediate message brokers.
- Tool call caching and context pruning: Mitigates context inflation through duplicate tool deduplication and model-specific character limits (`macher-agent-max-context-chars`).
- Evaluations: Scores model outputs using language model as a judge evaluation rubrics in batch or interactive mode.
