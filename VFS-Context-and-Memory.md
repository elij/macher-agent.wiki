# VFS, Context, and Memory

How `macher-agent` isolates workspace edits in memory (`macher-agent-vfs`), keeps user-facing chat buffers clean while replaying lossless tool traces (`macher-agent-wire`), and recalls history past the context window (`macher-agent-zero-mem`).

---

## Copy-on-Write Virtual File System (`macher-agent-vfs`)

Every agent workspace runs against an in-memory Copy-on-Write (CoW) Virtual File System overlay backed by `macher`. File creations, edits, deletions, and authorised Emacs buffer edits are staged in memory and never touch disk until you review and apply them.

<p align="center" width="100%"><img alt="VFS" src="https://github.com/user-attachments/assets/123a9010-e39c-4e59-967c-a032a71a52cc" /></p>

### Multi-agent isolation and merging

- **Cloned child layers**: when you spawn or delegate to subagents, each worker inherits an immutable snapshot of its parent's VFS layer. Concurrent workers can edit files independently without clobbering each other.
- **Automatic merge & conflict detection**: when a subagent calls `submit_task_result`, its delta merges into the parent context. If two workers modified the same path incompatibly, or if a file changed out-of-band on disk since baseline capture, `macher-agent-vfs` logs a warning to `*Messages*`, flags the entry with `:conflict t` (retaining the child edit against the refreshed disk/buffer baseline), and keeps it marked dirty for review.
  - **Inspecting and resolving conflicts**: run `M-x macher-agent-vfs-diff-review` to inspect the conflicted diff against the live baseline, then selectively apply hunks (`M-x diff-apply-hunk` / `M-x macher-agent-vfs-apply-patch`), ask the agent to re-edit the path (any new edit clears `:conflict`), or reset the VFS with `M-x macher-agent-clear-context`. For virtual Emacs buffers, `(macher-agent-vfs-apply-virtual-buffers)` skips conflicted entries until resolved.
- **Peer VFS synchronisation & path watchers**: sending a peer message (`send_message` / `wait_for_message`) synchronises the sender's staged edits into the receiver's VFS (`:peer` origin) stamped with monotonic write revisions (`macher-agent-vfs--write-rev`), so peer sync never overwrites `:local` edits or lets a stale secondhand `:peer` echo clobber a newer sibling write. Separately, `wait_for_vfs_semaphore` watches a target VFS path and wakes the waiting agent with the newly written content string when another agent mutates it (without modifying the waiter's own VFS layer). See [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration).

### Everyday VFS workflow

When a turn finishes with staged edits and `macher-agent-suppress-patch` is `nil` (the default on user chat buffers), `macher-agent-vfs` opens the `diff-mode` patch buffers (`*macher-diff-patch:...*` for files and `*macher-buffer-patch:...*` for authorised Emacs buffers) automatically.

| Action | Command |
| --- | --- |
| Reopen or preview staged file & buffer diffs | `M-x macher-agent-vfs-diff-review` |
| Apply reviewed file patch back to disk | `M-x macher-agent-vfs-apply-patch` (switch into the `*macher-diff-patch:...*` `diff-mode` buffer first) |
| Discard staged edits & reset to disk baseline | `M-x macher-agent-clear-context` |
| Authorise a non-file Emacs buffer for agent reads/edits | `M-x macher-agent-vfs-add-buffer-to-scope` |
| Enable workspace tracking outside a Git repo | `M-x macher-agent-force-enable` (note: hydrated CLI tools below still require a Git repo) |

> **Tip**: Because the staged patch buffers use standard Emacs `diff-mode`, you can also apply or revert individual hunks with `M-x diff-apply-hunk` (or `C-u M-x diff-apply-hunk` to reverse a hunk). `macher-agent-vfs-apply-patch` applies physical file patches via `git apply` (or `patch`); it does not modify non-file Emacs buffers.

### Scoping non-file Emacs buffers (`macher-agent-vfs-add-buffer-to-scope`)

Workspace files on disk are accessible automatically via file tools, but non-file-backed Emacs buffers (such as `*scratch*` or `*eshell*`) are blocked by default for safety.

1. Run `M-x macher-agent-vfs-add-buffer-to-scope` and select the buffer to authorise it for the current workspace context.
2. The agent can then inspect or stage edits to that buffer using the VFS buffer tools (`list_buffers_in_workspace`, `read_buffer_in_workspace`, `write_buffer_in_workspace`, `multi_edit_buffer_in_workspace`, `commit_buffer`).
3. Staged buffer edits never mutate the live Emacs buffer immediately: they are rendered in a separate `*macher-buffer-patch:...*` diff buffer (alongside `*macher-diff-patch:...*` for files), opened automatically on turn completion or on demand via `M-x macher-agent-vfs-diff-review`. Apply non-conflicting staged buffer edits into live buffers from Elisp with `(macher-agent-vfs-apply-virtual-buffers)`, or discard all staged file and buffer edits with `M-x macher-agent-clear-context`.

### Hydrated CLI tools and workspace search

CLI tools built with `macher-agent-sandbox-make-cli-function` or `macher-agent-sandbox-run-cli` choose an explicit `:workdir` mode (`:vfs` by default), and all three modes participate in cancel scopes and automatic `10.0`s sync-then-async handoff (`macher-agent-async-handoff-timeout`):

- **`:workdir :vfs` (default)**: `search_in_workspace` (powered by `rg`) plus bundled `cargo`, `rustup`, `ruskel`, `make`, `deno`, `uv`, `lean`, and `wrangler` tools hydrate a temporary directory with the current VFS overlay (via `git` + `rsync`, requiring a Git-backed workspace and bounded by `macher-agent-vfs-rsync-timeout`, default `60.0`s). Tests, builds, and searches always see uncommitted VFS changes without mutating your real working tree.
- **`:workdir :empty`**: `rustc` runs read-only inspection queries inside a disposable empty temporary directory (`15`s timeout, removed automatically on exit or abort).
- **`:workdir :workspace`** (trusted bundled/user scripts only): `git` runs allow-listed read-only subcommands and `pull` directly in the physical workspace root (`60`s timeout) with an async `:preflight-fn` that refuses to execute while the VFS has uncommitted changes covering git-tracked files.

If you also use `macher-agent-sandbox-ptc-only`, enable `(setq macher-agent-vfs-elisp-shims-mode t)` so PTC scripts can read and write VFS paths using standard Emacs Lisp functions (`insert-file-contents`, `write-region`, `directory-files`, etc.). See [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows#vfs-elisp-shims-macher-agent-vfs-elisp-shims-mode).

---

## Shadow Wire Buffer & Context Management (`macher-agent-wire`)

When `macher-agent-wire` is installed and the boolean `defcustom` `macher-agent-wire-buffer-mode` is non-nil (default `t`), `macher-agent` maintains a hidden **shadow wire buffer** for each chat session within the active Emacs session.

### Why a shadow wire buffer?

- Your visible chat buffer stays clean and readable: you can set `(setq gptel-include-tool-results nil)` and `(setq gptel-include-reasoning nil)` (or any `gptel` display setting) without losing tool call history on the wire.
- Every request lifecycle (`INIT` → `WAIT` in `gptel`'s request state machine), tool call, tool result, and reasoning trace is faithfully replayed to the model from the shadow wire buffer.
- Partial context edits (`drop_turns`, `drop_tool_steps`, `drop_current_tool_steps`, `compact_turns`) rewrite only the shadow wire buffer (and Zero-Mem) without mutating your user-facing chat transcript. Full compaction (`replace_all` / `@compact`) replaces **both** the shadow wire buffer and the user-facing chat buffer (in a single undoable step, preserving Org headers, Markdown `Local Variables:` footers, and any unsent trailing user draft) so saved `.org`/`.md` sessions persist the compacted conversation.

### Inspecting and clearing the wire buffer

- `M-x macher-agent-wire-inspect-buffer` — open the hidden shadow wire buffer for the current chat to see exactly what will be sent on the next request.
- `M-x macher-agent-wire-clear-buffer` — clear committed spans and markers in the current buffer's shadow wire history.

### Compacting and editing context (`@compact`, `inspect_context`, `edit_context`)

Long sessions can prune wire history invisibly or compact the entire session in place on demand:

- **Manual one-shot compaction**: send `@compact` in your chat buffer (e.g. `### @compact` in Markdown `gptel` buffers). The bundled `compact` command condenses the conversation into a concise summary via `edit_context` (`replace_all`), replacing **both** the shadow wire buffer and the user-facing chat buffer (preserving Org headers, Markdown `Local Variables:` footers, and any unsent trailing user draft in a single undo step; falls back to wire-only if the chat buffer is read-only) and clearing Zero-Mem so saved `.org`/`.md` files persist the compacted session.
- **Autonomous context management**: attach the bundled `context-manager` skill persistently with `M-x macher-agent-use-skill RET context-manager` (or mention `@context-manager` inline on a turn), which equips the agent with `inspect_context` and `edit_context` to prune turns as usage grows — partial pruning (`drop_turns`, `drop_tool_steps`, `drop_current_tool_steps`, `compact_turns`) updates only the shadow wire buffer and Zero-Mem, leaving your visible chat buffer untouched.

```markdown
<!-- One-shot manual compaction in chat (replaces both chat buffer and wire history with one summary, undoable in one step): -->
### @compact

<!-- Or attach context-manager persistently via M-x macher-agent-use-skill RET context-manager
     (or invoke it inline on a single turn): -->
### @context-manager Drop verbose tool output from turns 1–3, then continue implementing the parser.
```

`inspect_context` reports completed turn IDs (and any standalone `gap:N` spans), sizes, tool-step character counts, previews, and budget usage. `edit_context` supports five parameters:

| Parameter | Type | Effect (applied on turn completion) |
| --- | --- | --- |
| `drop_turns` | `[int]` or `["gap:N"]` | **Wire + Zero-Mem only (chat buffer untouched):** remove completed turns completely by integer turn ID (or standalone `"gap:N"` span IDs reported by `inspect_context`). |
| `drop_tool_steps` | `[int]` | **Wire + Zero-Mem only (chat buffer untouched):** remove verbose tool traces from completed turns while keeping user prompts and final replies (turns with tool steps but no final reply get a compact `"[Tool-step trace pruned]"` placeholder). |
| `compact_turns` | `{"from_turn": N, "to_turn": M, "summary": "..."}` | **Wire + Zero-Mem only (chat buffer untouched):** replace a contiguous range of completed turns (including interleaved gaps) with one User/Assistant summary pair (in PTC Elisp, pass a plist `'(:from_turn N :to_turn M :summary "...")`). |
| `replace_all` | `string` | **Chat buffer + wire + Zero-Mem:** replace both the shadow wire buffer and the user-facing chat buffer with a single distilled summary (preserving Org headers, Markdown `Local Variables:` footers, and any unsent trailing user draft in a single undo step; falls back to wire-only if the chat buffer is read-only) and clear Zero-Mem so saved `.org`/`.md` sessions persist the compacted state (cannot combine with partial edits). |
| `drop_current_tool_steps` | `boolean` | **Wire + Zero-Mem only (chat buffer untouched):** prune the active turn's tool trace once it finishes (cannot combine with `replace_all`). |

### API-reported utilisation signal

When `macher-agent-wire` is active, it records API token feedback (`:input`, `:cached`, `:output`) on tool-preparation (`TPRE`) and turn-completion (`DONE`) state transitions and compares total usage against the model's `:context-window`. To inject an ephemeral status line (`[context: used/window tokens (pct%), N turns, M chars in tool steps]`) into the agent's prompt so it knows when to self-compact, enable `macher-agent-wire-context-signal-enabled` (default `nil`; threshold defaults to `0.0`, emitting whenever at least one completed turn exists):

```elisp
;; Host Emacs Lisp (init.el)
(setq macher-agent-wire-context-signal-enabled t
      macher-agent-wire-context-signal-threshold 0.5) ; inject at >= 50% usage (0.0 = every turn with history)
```

### Duplicate tool pruning & `:context-window` clipping

Even without manual compaction, `macher-agent` protects against runaway token growth automatically:

| Variable or property | Kind / Default | Purpose |
| --- | --- | --- |
| `macher-agent-max-duplicate-tools` | `defcustom` / `2` | Maximum identical tool invocations retained in payload history before older duplicate outputs are pruned (never mutates the visible chat buffer; with `macher-agent-wire`, deduplication is epoch-gated until history exceeds the snip budget to preserve provider KV prefix caches). |
| `:context-window` (model property) | Provider metadata | Model context window in thousands of tokens (e.g. `200` for 200k, `32.768` for local 32k). |
| `macher-agent-chars-per-token` | `defconst` / `4` | Approximate characters per token used to derive the character snip boundary. |
| `macher-agent-default-snip-chars` | `defconst` / `2000000` | Fallback character snip boundary when a model has no positive `:context-window`. |
| `macher-agent-context-compaction-ratio` | `defcustom` / `0.25` | Fraction of the derived snip budget **reclaimed (dropped)** when advancing the truncation horizon — remaining history is trimmed to at most `(1 - ratio)` of the budget (`75%` at the default `0.25`). |

Built-in `gptel` models already carry `:context-window` metadata. For local or custom models, declare `:context-window` on your model definition — see [Recommended `gptel` settings](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration#recommended-gptel-settings) and the full [Configuration reference](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration#configuration-reference-defcustom).

---

## Long-Term Recall (`macher-agent-zero-mem`)

When a long session exceeds its `:context-window` snip boundary, `macher-agent-wire` advances the truncation horizon at turn boundaries so older turns leave the active prompt (if `macher-agent-wire` is not installed, `macher-agent-zero-mem` can also perform turn-boundary truncation on the outgoing prompt buffer). With `macher-agent-zero-mem` installed, those pre-horizon turns remain indexed in an in-memory bipartite entity-trace graph queried via **Fixed-Point Personalized PageRank (PPR)** — replacing core `macher-agent`'s default regex/Glob fallback (`macher-agent-search-glob`).

### Proactive retrieval & automatic memory tools

`macher-agent-zero-mem` combines automatic prompt-time retrieval with on-demand search tools:

- **Proactive directive injection**: on truncated sessions, `macher-agent-zero-mem` retrieves the top 5 pre-horizon traces matching the current user prompt and injects them under `<historical_context>`; for child subagents, it similarly injects up to 5 sanitized read-only excerpts from the parent buffer under `<parent_conversation_context>`.
- **`search_conversation_history`**: automatically injected when a buffer's history exceeds its snip budget or has an active truncation horizon, allowing the agent to query earlier facts, decisions, or code snippets from pre-horizon turns.
- **`search_parent_conversation_history`**: automatically available to child subagents so they can look up background facts, definitions, or constraints from their parent orchestrator's history in read-only mode.

### Event horizon vs explicit pruning

`macher-agent-wire` and `macher-agent-zero-mem` enforce a strict distinction between **horizon rollover** and **explicit deletion**:

- **Rolled behind the event horizon**: older turns clipped by `:context-window` stay searchable through `search_conversation_history` (and `search_parent_conversation_history` for children).
- **Explicitly pruned or replaced**: partial edits (`drop_turns`, `drop_tool_steps`, `drop_current_tool_steps`, `compact_turns`) purge removed content from the shadow wire buffer and Zero-Mem (including parent-history recall) while leaving your visible chat buffer untouched. Full compaction (`replace_all` / `@compact`) purges the shadow wire buffer, clears Zero-Mem, **and** replaces the user-facing chat buffer (preserving Org headers, Markdown `Local Variables:` footers, and any unsent trailing user draft in a single undo step) so saved `.org`/`.md` sessions persist the compacted conversation and forgotten secrets or superseded context never leak back into search results.

### Zero-Mem configuration & reset

| Setting / Command | Default | Description |
| --- | --- | --- |
| `macher-agent-zero-mem-damping-factor` | `0.6` | PPR damping factor balancing multi-hop traversal against query-seed restart. |
| `macher-agent-zero-mem-entity-transition-ratio` | `0.7` | Probability weight given to entity transitions during graph walks. |
| `M-x macher-agent-zero-mem-clear` | — | Clear the Zero-Mem graph, entity mappings, and trace vectors for the current buffer. |

See [References and Benchmarks](https://github.com/elij/macher-agent/wiki/References-and-Benchmarks) for Zero-Mem Fixed-Point PPR (compared against a Float PPR baseline and core's Glob fallback) latency/GC benchmarks up to 10,000 traces (100,000 tokens).
