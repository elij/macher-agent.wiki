# Macher Agent Wiki

Practical guides, configuration references, and multi-agent cookbook patterns for `macher-agent` in Emacs.

**Start here:** install and configure your packages in [Installation and Configuration](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration), then learn how staged diffs and wire compaction work in [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory).

## Guides

### Getting Started
- [Installation and Configuration](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration) — Package matrix and dependencies, `package-vc-install` vs `use-package`, all `defcustom` options, `:context-window` setup, and Claude Code command mapping.
- [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory) — Copy-on-Write VFS staging/review/conflicts, buffer scoping, `search_in_workspace`, shadow wire buffer, `@compact`, `context-manager`, `inspect_context` / `edit_context`, duplicate tool pruning, and Zero-Mem recall.
- [Skills and Custom Tools](https://github.com/elij/macher-agent/wiki/Skills-and-Custom-Tools) — `SKILL.md` authoring, built-in skills (`@plan`, `@swarm`, `@ratchet-router`, `@skill-creator`, `@tool-creator`, `context-manager`, `@compact`), bundled server and CLI tools (`search_web`, `google_search`, `url_context`, `cargo`, `uv`, etc.), auto-skills (`use_skill`), self-evolving skills, provider-hosted server tools (`server-tools`), PAL compute, and Org visual recaps.

### Workflows & Patterns
- [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration) — 10s sync-then-async push delegation, `:lifetime`, fire-and-forget workers (`execute_subagents`), monitor-free P2P `@swarm`, fork-join, hub-and-spoke, semaphore waves, critic-refiner loops, deadlock-safe P2P messaging, persistent specialist bots, and context-preserving handoffs.
- [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows) — Programmatic Tool Calling (`ptc_execution`), PTC-only mode, VFS Elisp shims, sandbox bypass, detached interactive PTC, recursive agent swarms, Elisp graph state machines, and LLM-as-a-judge evaluations.

### Automation & Emacs UX
- [Triggers, UI, and Lifecycle](https://github.com/elij/macher-agent/wiki/Triggers-UI-and-Lifecycle) — Scheduled and hook triggers, agent-facing `schedule_oneshot_trigger`, subagent split & `posframe` pop-ups, `ratex.el` inline LaTeX, auto-resuming saved chats, and branching/rewinding.

### Internals & Research
- [Architecture and Extending](https://github.com/elij/macher-agent/wiki/Architecture-and-Extending) — `gptel` and `macher` integration boundaries, pipeline registry, lifecycle hooks, A2A callback routing, hidden directives, and harness issue logging.
- [References and Benchmarks](https://github.com/elij/macher-agent/wiki/References-and-Benchmarks) — Zero-Mem PPR/Glob benchmarks and BibTeX research citations.
