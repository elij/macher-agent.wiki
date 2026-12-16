# Skills and Custom Tools

Skills are reusable Markdown presets (`SKILL.md`, or flat `<skills-dir>/<name>.md` files) that bundle system instructions, allowed tools, optional model/backend overrides, and PTC primitives (Org-mode macros inside `SKILL.md` are expanded when parsed). Commands (`commands/*.md`) work the same way for one-shot inline routines like `@compact`, and interpolate `$arguments`/`$args` and positional `$1`, `$2`, ... placeholders from trailing text after `@command`.

## Discovery and precedence

Skills, commands, and custom Elisp tool scripts (`<skills-dir>/scripts/*.el`) are discovered from four tiers in descending priority order:

```
workspace (<project>/skills/ or .skills/)  >  user (macher-agent-skill-directories)  >  plugin packages  >  bundled core
```

Call `M-x macher-agent-initialize-skills` after adding or editing user skill directories. Workspace-local `SKILL.md` files and scripts staged inside the VFS are picked up automatically without saving to disk first.

## Built-in skills and CLI tools

### Bundled skills (`macher-agent-skills` & `macher-agent-wire`)

| Skill / Command | Invocation | Role |
| --- | --- | --- |
| `plan` | `@plan` | Read-only planner that consults `skill-creator`, delegates implementation workers, and runs verification |
| `swarm` | `@swarm` | Coordinator with no direct file tools; spawns workers (on isolated CoW VFS clones), `*verifier*` (which receives peer-synced VFS edits), and `*monitor*` |
| `swarm-verifier` / `swarm-monitor` | Used by `@swarm` | Fail-fast verifier and stall/deadlock monitor (`swarm_watch`, `swarm_nudge`) |
| `ratchet-router` / `ratchet-synthesiser` | `@ratchet-router` | Decomposes work into sequential vertical slices, consulting `ratchet-synthesiser` between slices to select or evolve worker presets (for example: `@ratchet-router Implement OAuth login end-to-end`) |
| `skill-creator` | `@skill-creator` | Discovers existing presets/tools and authors just-in-time (JIT) `SKILL.md` files or tools |
| `tool-creator` | `@tool-creator` | Creates, edits, and statically verifies workspace-local Elisp tools |
| `skill-converter` | `@skill-converter` | Converts Claude-style skills and scripts into `macher-agent` format |
| `context-manager` | `@context-manager` / `M-x macher-agent-use-skill` | Autonomous context pruning and compaction policy (`inspect_context`, `edit_context`: partial pruning updates only the shadow wire buffer and Zero-Mem; `replace_all` replaces both chat and wire buffers) bundled in `macher-agent-wire` |
| `compact` | `@compact` | One-shot command that compacts the conversation via `edit_context` (`replace_all`), replacing both the shadow wire buffer and the user-facing chat buffer in one undoable step (preserving Org headers, Markdown `Local Variables:` footers, and unsent trailing drafts) and clearing Zero-Mem so saved `.org`/`.md` files persist the compacted session (bundled in `macher-agent-wire`) |
| `inkscape-multipage-presentation` | `@inkscape-multipage-presentation` | Native Inkscape multi-page SVG authoring |

### Bundled allow-listed CLI tools (`macher-agent-skills` & `macher-agent-vfs`)

- **VFS-hydrated with automatic 10-second async handoff** (built via `macher-agent-sandbox-make-cli-function`; run directly without a shell against a temporary on-disk copy reflecting uncommitted VFS edits):
  - **Rust**: `cargo`, `rustup`, `ruskel`
  - **Build**: `make`
  - **JS/TS, Python, Lean, Cloudflare**: `deno`, `uv`, `lean`, `wrangler`
  - **Search (`macher-agent-vfs`)**: `search_in_workspace` (powered by `rg` via `macher-agent-sandbox-run-cli`)
- **Non-hydrated read-only inspection**: `rustc` runs with `:vfs nil` (15-second timeout) for read-only queries (`--version`, `-V`, `-vV`, `--explain`, `--print`).
- **Direct workspace-root Git**: `git` runs allow-listed read-only subcommands plus `pull` directly in the physical workspace root (60-second timeout, no VFS hydration or 10-second async handoff), and **refuses to run** whenever the VFS holds uncommitted edits covering git-tracked files.

## Writing a `SKILL.md`

Place a `SKILL.md` file under `<skills-dir>/<skill-name>/SKILL.md`:

```markdown
---
name: "elisp-reviewer"
description: "Reviews Emacs Lisp files for lexical binding, warnings, and test coverage."
allowed-tools:
  - read_file_in_workspace
  - search_in_workspace
  - ptc_execution
ptc-primitives:
  - read_file_in_workspace
  - search_in_workspace
boot-directive: "Inspect the workspace layout before starting your review."
---
You are a strict Emacs Lisp code reviewer. Report concrete defects with file paths and line numbers.
```

Supported frontmatter keys:

- `name`, `description` — preset identifier and catalogue summary (exposed to `use_skill` and `list_available_presets`).
- `allowed-tools` — tool names permitted when this skill is active. Even when `macher-agent-vfs-elisp-shims-mode` is `t`, continue listing standard workspace file tools (`read_file_in_workspace`, `write_file_in_workspace`, etc.) here — the VFS shim layer inspects `allowed-tools` to decide whether to expose read-only or read+write Elisp shims.
- `ptc-primitives` — subset of `allowed-tools` exposed as PTC functions when `macher-agent-sandbox-ptc-only` is `nil` (ignored when `macher-agent-sandbox-ptc-only` is `t`, where every enabled tool becomes a PTC function).
- `boot-directive` — injected on the buffer's first turn and once after mid-session activation via `M-x macher-agent-use-skill` or `use_skill` (omitted on subsequent turns).
- `exclusive: true` — resets and replaces the baseline system prompt, tools, `boot-directive`, `:request-params`, and `disable-local-tools` rather than merging with them.
- `model`, `backend` — optional model/backend override for this skill.
- `disable-local-tools: true` — omits all local tools/PTC and forwards `allowed-tools` as provider-hosted remote tools (currently emitting Gemini's `(:tools [(:<name> nil)])` `:request-params` shape).

Invoke any skill inline for one turn (`@elisp-reviewer ...`) or attach it to the current buffer with `M-x macher-agent-use-skill`.

---

> **How to read code blocks below:** Agent-side snippets marked **`Agent-side (ptc_execution)`** are Elisp forms that the LLM executes inside the sandboxed `ptc_execution` tool (where `snake_case` tool names become hyphenated Lisp calls such as `use-skill` and `delegate-tasks-to-subagents` — evaluating them in `*scratch*` will fail with `void-function`). Snippets marked **`Host Emacs Lisp`** are saved to `<skills-dir>/scripts/*.el` or evaluated in your Emacs session. See [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows) for full PTC syntax rules.

## Use-case: Auto skills via `use_skill`

Instead of loading every tool upfront, enable `use_skill` on a general assistant buffer. `macher-agent` injects a compact `<available_skills>` catalogue into the system prompt so the model can switch into a specialist preset mid-turn and explicitly restore its baseline when finished:

**Agent-side (`ptc_execution`):**

```elisp
;; Activate a skill mid-turn inside ptc_execution
(use-skill "elisp-reviewer")

;; Explicitly restore original buffer presets once the subtask finishes
(use-skill nil t)
```

For direct JSON tool calls (outside `ptc_execution`), the model invokes tool `use_skill` with `{"skill_name": "elisp-reviewer"}` to activate and `{"done": true}` (or `{"skill_name": "done"}`) to restore.

Commands (such as `@compact`) and remote-tool skills (`disable-local-tools: true`) are excluded from mid-turn `use_skill` switching and should be invoked inline or via `delegate_tasks_to_subagents`.

## Use-case: Self-evolving agent (JIT skill creation)

An orchestrator can author a brand-new `SKILL.md` directly inside the VFS and immediately spawn a subagent equipped with it — no restart or manual disk save required (see [Subagents and Orchestration](https://github.com/elij/macher-agent/wiki/Subagents-and-Orchestration) for full delegation options):

1. Write `skills/test-worker/SKILL.md` via `write-region` (when `macher-agent-vfs-elisp-shims-mode` is `t`) or `write_file_in_workspace`:

```markdown
---
name: "test-worker"
description: "Focused worker that implements changes and submits its summary."
boot-directive: "Verify workspace dependencies before starting."
allowed-tools:
  - read_file_in_workspace
  - write_file_in_workspace
  - edit_file_in_workspace
  - submit_task_result
---
Complete the assigned task and submit your result with `submit_task_result`.
```

(`submit_task_result` is also auto-injected for delegated subagents even if omitted from `allowed-tools`.)

2. Delegate immediately using `:presets (vector "test-worker")`:

**Agent-side (`ptc_execution`):**

```elisp
(delegate-tasks-to-subagents
 (vector (list :buffer_name "*test-worker*"
               :presets (vector "test-worker")
               :instructions "Implement the requested helper and submit your summary.")))
```

Both `@plan` and `@swarm` use this pattern automatically by consulting `*skill-creator*` first.

## Use-case: Skills with provider-hosted remote tools

When a task needs provider-hosted tools (such as Gemini `google_search` grounding or URL context), passing local workspace tools alongside server tools can cause schema conflicts. Set `disable-local-tools: true` and `exclusive: true`:

```markdown
---
name: google-search
description: Grounds responses in live Google Search results via Gemini without local workspace tools.
model: gemini-flash-latest
exclusive: true
disable-local-tools: true
allowed-tools: [google_search]
---
Answer factual and current queries using Gemini Google Search grounding. Cite sources inline and reply directly in plain text without calling local tools.
```

How isolation works:

- Inline `@google-search` applies the override only to that outgoing turn without mutating your buffer's `gptel-backend`, `gptel-model`, or `gptel-tools`.
- On `gptel-gemini` backends, `allowed-tools` is encoded into Gemini `:request-params` (`(:tools [(:google_search nil)])`) and prior local tool blocks in wire history are flattened into plain text automatically so Gemini never sees local `functionCall` / `functionResponse` parts alongside server tools.
- When delegated to a subagent (`:presets (vector "google-search")`), `submit_task_result` is omitted and the worker completes cleanly by replying in plain text:

**Agent-side (`ptc_execution`):**

```elisp
(delegate-tasks-to-subagents
 (vector (list :buffer_name "*web-search*"
               :presets (vector "google-search")
               :instructions "Find the latest release notes and cite the official announcement.")))
```

## Use-case: Custom hydrated CLI tools and sandboxed compute (PAL)

Program-Aided Language Models (PAL) offload exact calculations, parsing, or builds to deterministic runtimes instead of token prediction.

> **Script tool authoring rules (`<skills-dir>/scripts/*.el`):**
> - **AST security check (`macher-agent-secure-ast-p`)**: scripts are rejected if they contain `defun`, `cl-defun`, `defvar`, `defcustom`, `defmacro`, `defalias`, `fset`, `eval`, `advice-add`, or `setq-default` anywhere in the file. Define helpers with `cl-labels` or `let`-bound `lambda`s.
> - **Naming alignment**: keep the filename (`pytest.el`), `:name` (`"pytest"`), and variable (`macher-agent-pytest-tool`) aligned.
> - **Enabling the tool**: after saving to a user skill directory, run `M-x macher-agent-initialize-skills` (workspace VFS edits reload automatically) and add `"pytest"` to a skill's `allowed-tools` (or your buffer's `gptel-tools`).

### Preferred pattern: `macher-agent-sandbox-make-cli-function`

To wrap any allow-listed CLI tool (non-blocking, VFS-hydrated, cancel-scope safe, 10s sync-then-async push), place a script in `<skills-dir>/scripts/<name>.el`:

**Host Emacs Lisp (`<skills-dir>/scripts/pytest.el`):**

```elisp
;;; pytest.el --- Allow-listed pytest CLI tool over hydrated VFS -*- lexical-binding: t; -*-

(require 'gptel)
(require 'macher-agent-sandbox)

(setq macher-agent-pytest-tool
      (gptel-make-tool
       :name "pytest"
       :description "Run pytest directly against the hydrated VFS without a shell."
       :category "execution"
       :include nil
       :args (macher-agent-sandbox-cli-args :no-subcommand t)
       :async t
       :function (macher-agent-sandbox-make-cli-function
                  :command "pytest"
                  :subcommand-mode nil
                  :vfs t)))
```

### Custom external runtime evaluator (Deno PAL example)

When you need custom argument handling instead of the standard CLI schema (for example a dedicated snippet evaluator in addition to the bundled `deno` tool), wrap `:function` with `macher-agent-with-presentation-context` and delegate to non-blocking `macher-agent-sandbox-run-cli`. `macher-agent-with-presentation-context` binds `context` and `callback` from the active session and routes errors or non-nil return values to `callback` — return `nil` at the end when `callback` is completed asynchronously:

**Host Emacs Lisp (`<skills-dir>/scripts/eval_deno.el`):**

```elisp
;;; eval_deno.el --- Non-blocking Deno PAL evaluator -*- lexical-binding: t; -*-

(require 'gptel)
(require 'macher-agent-sandbox)
(require 'macher-agent-tools)

(setq macher-agent-eval-deno-tool
      (gptel-make-tool
       :name "eval_deno"
       :description "Evaluate JavaScript or TypeScript code via Deno and return stdout."
       :category "execution"
       :include nil
       :args '((:name "code" :type "string"
                :description "Code to evaluate; use console.log() for output."))
       :async t
       :function (macher-agent-with-presentation-context (code)
                   (macher-agent-sandbox-run-cli
                    (list "deno" "eval" code)
                    callback
                    :context context
                    :vfs nil
                    :label "eval_deno")
                   nil)))
```

(Pass `:vfs t` instead of `:vfs nil` if the evaluated script needs to read uncommitted VFS files.) For pure Emacs Lisp compute, `ptc_execution` already provides a built-in yielding PAL sandbox with zero external processes.

## Use-case: Agent-native artefacts (Org visual recaps)

For reviewing large diffs or UI changes, you can author a custom `visual-recap` skill (not bundled) in `<skills-dir>/visual-recap/SKILL.md` with `allowed-tools: [read_file_in_workspace, write_file_in_workspace, search_in_workspace]` that reads workspace diffs and writes a structured `.org` recap containing:

1. Before/after ASCII UI wireframes inside `#+begin_example` blocks.
2. A 1–3 paragraph outcome narrative.
3. Data model / API tables and `#+begin_src` snippets.
4. Changed file inventory and focused `#+begin_src diff` highlights.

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
