# Macher Agent Wiki

Practical guides, configuration references, and multi-agent cookbook patterns for `macher-agent` in Emacs.

## Guides

### Getting started
- [Installation and Configuration](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration) — Optional packages, `package-vc-install` vs `use-package`, `defcustom` options, `:context-window` setup, and Claude Code command mapping.
- [Skills and Custom Tools](https://github.com/elij/macher-agent/wiki/Skills-and-Custom-Tools) — `SKILL.md` authoring, built-in skills (`@plan`, `@swarm`, `@ratchet-router`, `@skill-creator`, `@tool-creator`), bundled CLI tools, auto-skills (`use_skill`), self-evolving skills, remote tools (`disable-local-tools`), PAL compute, and Org-Babel visual recaps.

### Workflows and cookbook patterns
- [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration) — 10s sync-then-async push delegation, `:lifetime`, fire-and-forget workers (`execute_subagents`), `@swarm`, fork-join, hub-and-spoke, semaphore waves, critic-refiner loops, P2P messaging, persistent specialist bots / Bot mode, and context-preserving handoffs.
- [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows) — Programmatic Tool Calling (`ptc_execution`), PTC-only mode, VFS Elisp shims, sandbox bypass, detached interactive PTC, recursive agent swarms, Elisp graph state machines, and LLM-as-a-judge evaluations.
- [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory) — Copy-on-Write VFS staging/review/conflicts, buffer scoping, `search_in_workspace`, shadow wire buffer, `@compact`, `inspect_context` / `edit_context`, duplicate tool pruning, and Zero-Mem recall.

### Automation, UI, and internals
- [Triggers, UI, and Lifecycle](https://github.com/elij/macher-agent/wiki/Triggers-UI-and-Lifecycle) — Scheduled and hook triggers, agent-facing `schedule_oneshot_trigger`, subagent split & `posframe` pop-ups, `ratex.el` inline LaTeX, auto-resuming saved chats, and branching/rewinding.
- [Architecture and Extending](https://github.com/elij/macher-agent/wiki/Architecture-and-Extending) — `gptel` and `macher` integration boundaries, pipeline registry, lifecycle hooks, A2A callback routing, hidden directives, and harness issue logging.
- [References and Benchmarks](https://github.com/elij/macher-agent/wiki/References-and-Benchmarks) — Zero-Mem PPR/Glob benchmarks and BibTeX research citations.
