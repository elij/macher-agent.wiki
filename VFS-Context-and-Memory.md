# VFS, Context, and Memory

How `macher-agent` isolates workspace edits in memory (`macher-agent-vfs`), keeps user-facing chat buffers clean while replaying lossless tool traces (`macher-agent-wire`), and recalls history past the context window (`macher-agent-zero-mem`).

---

## Copy-on-Write Virtual File System (`macher-agent-vfs`)

Every agent workspace runs against an in-memory Copy-on-Write (CoW) Virtual File System overlay backed by `macher`. File creations, edits, deletions, and authorised Emacs buffer edits are staged in memory and never touch disk until you review and apply them.

<p align="center" width="100%"><img alt="VFS" src="https://github.com/user-attachments/assets/123a9010-e39c-4e59-967c-a032a71a52cc" /></p>

### Multi-agent isolation and merging

- **Cloned child layers**: when you spawn or delegate to subagents, each worker inherits an immutable snapshot of its parent's VFS layer. Concurrent workers can edit files independently without clobbering each other.
- **Automatic merge & conflict detection**: when a subagent calls `submit_task_result`, its delta merges into the parent context. If two workers modified the same path incompatibly, or if a file changed out-of-band on disk since baseline capture, the entry is flagged as a conflict rather than silently overwritten.
- **Peer VFS synchronisation**: sending a peer message (`send_message` / `wait_for_message`) or triggering a semaphore (`wait_for_vfs_semaphore`) synchronises peer edits without overwriting local uncommitted changes.

### Everyday VFS workflow

| Action | Command |
| --- | --- |
| Review staged file & buffer diffs | `M-x macher-agent-vfs-diff-review` |
| Apply reviewed patch back to disk | `M-x macher-agent-vfs-apply-patch` (run inside the `diff-mode` review buffer) |
| Discard staged edits & reset to disk baseline | `M-x macher-agent-clear-context` |
| Authorise an open Emacs buffer for agent reads/edits | `M-x macher-agent-vfs-add-buffer-to-scope` |
| Enable workspace tracking outside a Git repo | `M-x macher-agent-force-enable` |

> **Tip**: Because `macher-agent-vfs-diff-review` opens a standard Emacs `diff-mode` buffer, you can also apply or revert individual hunks with standard `diff-mode` commands such as `M-x diff-apply-hunk`.

### Hydrated CLI tools and workspace search

CLI tools built with `macher-agent-sandbox-make-cli-function` (including `search_in_workspace` powered by `rg`, plus bundled `cargo`, `git`, `make`, `uv`, `deno`, `lean`, and `wrangler` tools) automatically hydrate a temporary directory with the current VFS overlay (via `git` + `rsync`, bounded by `macher-agent-vfs-rsync-timeout`, default `60.0`s). This means tests, builds, and searches always see uncommitted VFS changes without mutating your real working tree. Commands running longer than `macher-agent-async-handoff-timeout` (`10.0`s) return `[ASYNC HANDOFF]` and push their final output back automatically.

If you also use `macher-agent-sandbox-ptc-only`, enable `(setq macher-agent-vfs-elisp-shims-mode t)` so PTC scripts can read and write VFS paths using standard Emacs Lisp functions (`insert-file-contents`, `write-region`, `directory-files`, etc.). See [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows#vfs-elisp-shims-macher-agent-vfs-elisp-shims-mode).

---

## Shadow Wire Buffer & Context Management (`macher-agent-wire`)

When `macher-agent-wire` is installed and `macher-agent-wire-buffer-mode` is non-nil (default `t`), `macher-agent` maintains a hidden **shadow wire buffer** for each chat session within the active Emacs session.

### Why a shadow wire buffer?

- Your visible chat buffer stays clean and readable: you can set `(setq gptel-include-tool-results nil)` and `(setq gptel-include-reasoning nil)` (or any `gptel` display setting) without losing tool call history on the wire.
- Every `INIT` → `WAIT` request payload, tool call, tool result, and reasoning trace is faithfully replayed to the model from the shadow wire buffer.
- Context edits, pruning, and `@compact` summaries rewrite the shadow wire buffer without mutating or deleting anything in your user-facing chat transcript.

### Inspecting and clearing the wire buffer

- `M-x macher-agent-wire-inspect-buffer` — open the hidden shadow wire buffer for the current chat to see exactly what will be sent on the next request.
- `M-x macher-agent-wire-clear-buffer` — clear committed spans and markers in the current buffer's shadow wire history.

### Compacting and editing context (`@compact`, `inspect_context`, `edit_context`)

Long sessions can prune or summarise wire history on demand without touching your visible buffer:

- **Manual one-shot compaction**: send `### @compact` in your chat buffer. The bundled `compact` command condenses the conversation into a concise summary via `edit_context` (`replace_all`).
- **Autonomous context management**: attach or invoke the `context-manager` skill (bundled in `macher-agent-wire`), which equips the agent with `inspect_context` and `edit_context`.

`inspect_context` reports completed turn IDs, sizes, tool-step character counts, previews, and budget usage. `edit_context` supports five parameters:

| Parameter | Type | Effect (applied to wire + Zero-Mem on turn completion) |
| --- | --- | --- |
| `drop_turns` | `[int]` | Remove completed turns completely by turn ID. |
| `drop_tool_steps` | `[int]` | Remove verbose tool traces from completed turns while keeping user prompts and final replies. |
| `drop_current_tool_steps` | `boolean` | Prune the active turn's tool trace once it finishes. |
| `compact_turns` | `{:from_turn N :to_turn M :summary "..."}` | Replace a contiguous range of completed turns with one User/Assistant summary pair. |
| `replace_all` | `string` | Replace the entire wire conversation with a single distilled summary (cannot combine with partial edits). |

### API-reported utilisation signal

When `macher-agent-wire` is active, it records API token feedback (`:input`, `:cached`, `:output`) on `TPRE` and `DONE` transitions and compares it against the model's `:context-window`. To inject an ephemeral status line (`[context: used/window tokens (pct%), N turns, M chars in tool steps]`) into the agent's prompt so it knows when to self-compact:

```elisp
(setq macher-agent-wire-context-signal-enabled t
      macher-agent-wire-context-signal-threshold 0.5) ; inject at >= 50% usage (0.0 = always)
```

### Duplicate tool pruning & `:context-window` clipping

Even without manual compaction, `macher-agent` protects against runaway token growth automatically:

| Variable or property | Default | Purpose |
| --- | --- | --- |
| `macher-agent-max-duplicate-tools` | `2` | Maximum identical tool invocations retained in payload history before older duplicate outputs are pruned (wire-only; never mutates the chat buffer). |
| `:context-window` (model property) | Provider metadata | Model context window in thousands of tokens (e.g. `200` for 200k, `32.768` for local 32k). |
| `macher-agent-chars-per-token` | `4` | Approximate characters per token used to derive the character snip boundary. |
| `macher-agent-default-snip-chars` | `2000000` | Fallback character snip boundary when a model has no positive `:context-window`. |
| `macher-agent-context-compaction-ratio` | `0.25` | Fraction of the window kept when advancing the truncation horizon. |

Built-in `gptel` models already carry `:context-window` metadata. For local or custom models, declare `:context-window` on the model definition:

```elisp
(setq macher-agent-max-duplicate-tools 2)

(gptel-make-openai "llama-swap"
  :models '((qwen-35b :capabilities (tool-use json) :context-window 32.768)))
```

---

## Long-Term Recall (`macher-agent-zero-mem`)

When a long session exceeds its `:context-window` snip boundary, `macher-agent-wire` advances the truncation horizon at turn boundaries so older turns leave the active prompt. With `macher-agent-zero-mem` installed, those pre-horizon turns remain indexed in an in-memory Personalized PageRank (PPR) / Glob memory graph rather than disappearing.

### Automatic memory tools

- **`search_conversation_history`**: automatically injected when a buffer's history has been truncated past its horizon, allowing the agent to recall earlier facts, decisions, or code snippets from pre-horizon turns.
- **`search_parent_conversation_history`**: automatically available to child subagents so they can look up background facts, definitions, or constraints from their parent orchestrator's history in read-only mode.

### Event horizon vs explicit pruning

`macher-agent-wire` and `macher-agent-zero-mem` enforce a strict distinction between **horizon rollover** and **explicit deletion**:

- **Rolled behind the event horizon**: older turns clipped by `:context-window` stay searchable through `search_conversation_history` (and `search_parent_conversation_history` for children).
- **Explicitly pruned or replaced**: turns removed with `edit_context` (`drop_turns`, `drop_tool_steps`, `compact_turns`, or `replace_all` / `@compact`) are purged everywhere — from the shadow wire buffer **and** from Zero-Mem (including parent-history recall) — so forgotten secrets or superseded context never leak back into search results.

### Zero-Mem configuration & reset

| Setting / Command | Default | Description |
| --- | --- | --- |
| `macher-agent-zero-mem-damping-factor` | `0.6` | PPR damping factor balancing multi-hop traversal against query-seed restart. |
| `macher-agent-zero-mem-entity-transition-ratio` | `0.7` | Probability weight given to entity transitions during graph walks. |
| `M-x macher-agent-zero-mem-clear` | — | Clear the Zero-Mem graph, entity mappings, and trace vectors for the current buffer. |

See [References and Benchmarks](https://github.com/elij/macher-agent/wiki/References-and-Benchmarks) for Zero-Mem Float PPR, Fixed-Point PPR, and Glob latency/GC benchmarks up to 10,000 traces (100,000 tokens).
