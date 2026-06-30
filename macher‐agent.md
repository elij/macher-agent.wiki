This wiki describes the architecture, command mappings, and integration patterns for the `macher-agent` Emacs harness ecosystem.

## Mapping matrices

The [lifecycle hook mapping matrix](Lifecycle-Hook-Mapping-Matrix) details how the Claude Code specification events conceptually and technically map to the Emacs ecosystem. This includes gptel integration, macher virtual file system concepts, and `macher-agent` tool hooks.

The [key command mapping matrix](Key-Command-Mapping-Matrix) outlines how individual Claude Code commands, such as plan, compact, and rewind, map to Emacs commands and custom functions within `gptel` and `macher-agent`.

## Implementation examples

The [subagent window hooks example](Example-subagent-window-hooks) provides Emacs Lisp configurations for customising how subagent windows are displayed and hidden. The document includes configurations for both standard window-splitting and floating-frame posframe setups.

The [sandboxed scratch tool example](Example-sandboxed-scratch-tool-to-improve-LLM-response-accuracy) demonstrates how to create a custom tool inside `macher-agent` to run JavaScript or TypeScript code in a sandboxed Deno environment. Running code in this manner improves the accuracy of large language model responses for mathematical and data operations.

The [Org-Babel visual recap skill](Example-Org‐Babel-Visual-Recap-SKILL.md-(Agent‐Native-Pattern)) defines an agent-native skill that generates structured visual recaps of repository changes. It produces structured summaries of pull requests and commits as Org-Babel documents written directly to the workspace.

The [graph-based agent workflows](Example-Graph‐Based-Agent-Workflows-(LangGraph-Pattern)) document demonstrates how to build deterministic, node-based state machine workflows natively in Emacs Lisp. This mimics frameworks like LangGraph, making it suitable for multi-step processing pipelines.
