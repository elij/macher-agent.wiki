# Skills and Custom Tools

Skills are reusable Markdown presets (`SKILL.md`, or flat `<skills-dir>/<name>.md` files) that bundle system instructions, allowed tools, optional model/backend overrides, and PTC primitives (Org-mode macros inside `SKILL.md` are expanded when parsed). Commands (`commands/*.md`) work the same way for one-shot inline routines like `@compact`, and interpolate `$arguments`/`$args` and positional `$1`, `$2`, ... placeholders from trailing text after `@command`.

## Discovery and precedence

Skills, commands, and custom Elisp tool scripts (`<skills-dir>/scripts/*.el`) are discovered from four tiers in descending priority order:

```
workspace (<project>/skills/ or .skills/)  >  user (macher-agent-skill-directories)  >  plugin packages  >  bundled core
```

Call `M-x macher-agent-initialize-skills` after adding or editing user skill directories. Workspace-local `SKILL.md` files and scripts staged inside the VFS are picked up automatically without saving to disk first.

## Built-in skills, server tools, and CLI tools

### Bundled skills (`macher-agent-skills` & `macher-agent-wire`)

| Skill / Command | Invocation | Role |
| --- | --- | --- |
| `plan` | `@plan` | Read-only planner that consults `skill-creator`, delegates implementation workers, and runs verification |
| `swarm` | `@swarm` | Zero-VFS coordinator (no direct file tools) that consults `skill-creator` for JIT worker skills and dispatches workers + `*verifier*` in a monitor-free P2P swarm with bounded Wave 2 escalation |
| `swarm-verifier` | Used by `@swarm` | Domain-agnostic peer verifier using the 4-verb P2P protocol (`READY`, `DEFECT`, `APPROVED`, `ABORT`) with fail-fast deadlock handling; composable with domain/verification presets |
| `ratchet-router` / `ratchet-synthesiser` | `@ratchet-router` | Decomposes work into sequential vertical slices, consulting `ratchet-synthesiser` between slices to select or evolve worker presets (for example: `@ratchet-router Implement OAuth login end-to-end`) |
| `skill-creator` | `@skill-creator` | Discovers existing presets/tools and authors just-in-time (JIT) `SKILL.md` files or tools |
| `tool-creator` | `@tool-creator` | Creates, edits, and statically verifies workspace-local Elisp tools |
| `skill-converter` | `@skill-converter` | Converts Claude-style skills and scripts into `macher-agent` format |
| `context-manager` | `@context-manager` / `M-x macher-agent-use-skill` | Autonomous context pruning and compaction policy (`inspect_context`, `edit_context`: partial pruning updates only the shadow wire buffer and Zero-Mem; `replace_all` replaces both chat and wire buffers) bundled in `macher-agent-wire` |
| `compact` | `@compact` | One-shot command that compacts the conversation via `edit_context` (`replace_all`), replacing both the shadow wire buffer and the user-facing chat buffer in one undoable step (preserving Org headers, Markdown `Local Variables:` footers, and unsent trailing drafts) and clearing Zero-Mem so saved `.org`/`.md` files persist the compacted session (bundled in `macher-agent-wire`) |
| `inkscape-multipage-presentation` | `@inkscape-multipage-presentation` | Native Inkscape multi-page SVG authoring |

### Bundled provider-hosted server tools (`macher-agent`)

Stateless inline `gptel-make-tool` shims in `packages/macher-agent/skills/scripts/` (all `:category "server"`, zero subagent spawning; each reuses your buffer's active `gptel-backend` and `gptel-model` by default):

- **`search_web`** — combines `google_search` and `url_context` (`query`, optional `urls`).
- **`google_search`** — live web search via `google_search` (`query`).
- **`url_context`** — fetches and summarises specific pages via `url_context` (`urls`, optional `query`).

### Bundled allow-listed CLI tools (`macher-agent-skills` & `macher-agent-vfs`)

- **VFS-hydrated (`:workdir :vfs`, default) with automatic 10-second async handoff** (built via `macher-agent-sandbox-make-cli-function`; run directly without a shell against a temporary on-disk copy reflecting uncommitted VFS edits):
  - **Rust**: `cargo`, `rustup`, `ruskel`
  - **Build**: `make`
  - **JS/TS, Python, Lean, Cloudflare**: `deno`, `uv`, `lean`, `wrangler`
  - **Search (`macher-agent-vfs`)**: `search_in_workspace` (powered by `rg` via `macher-agent-sandbox-run-cli`)
- **Empty temp directory (`:workdir :empty`)**: `rustc` runs read-only inspection queries (`--version`, `-V`, `-vV`, `--explain`, `--print`) inside a disposable empty temporary directory (15-second timeout, cleaned up on exit or abort).
- **Direct workspace root (`:workdir :workspace`)**: `git` runs allow-listed read-only subcommands plus `pull` directly in the physical workspace root via `macher-agent-sandbox-make-cli-function` (60-second timeout, 10-second async handoff), using an async `:preflight-fn` that **refuses to run** whenever the VFS holds uncommitted edits covering git-tracked files.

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
- `exclusive: true` — resets and replaces the baseline system prompt, tools, `boot-directive`, and `:request-params` rather than merging with them.
- `model`, `backend` — optional model and backend overrides for this skill. Put model names in `model:` only and omit `backend:` unless targeting a specific named backend (if a known model name is mistakenly placed in `backend:`, core recovers its owning backend and promotes the model automatically).
- `server-tools` — list of provider-hosted server-tool names (for example `[google_search, url_context]`, `[code_execution]`, or `[google_maps]`). Each declared name resolves to a stateless `gptel-make-tool` shim (via `macher-agent-resolve-server-tool`) and merges into the skill's active tools **without** disabling local workspace tools or mutating the parent buffer's `gptel--request-params` (combine with `exclusive: true` and omit local `allowed-tools` if you want a server-tools-only skill).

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

Commands (such as `@compact`) are excluded from mid-turn `use_skill` switching and should be invoked inline (skills declaring `server-tools:` or bundled server tools work seamlessly mid-turn via `use_skill` alongside local workspace tools).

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

Both `@plan` and `@swarm` use this pattern automatically by consulting `*skill-creator*` first. When authoring JIT skills for `@swarm`, `skill-creator` grounds every preset and tool name via `list_available_presets` / `list_available_tools`, starts `SKILL.md` on line 1 with `---` (no leading blank line), omits `exclusive: true` on composable JIT skills, and enforces **strict worker vs verifier tool separation**: workers receive only minimal file + P2P tools (`send_message`, `wait_for_message`, `submit_task_result`), while discovered project-wide test/build/verification presets stay exclusively in `VERIFIER_PRESETS` alongside `swarm-verifier` (plus a thin composable override skill if a per-role verifier `model:`/`backend:` override was requested).

## Use-case: Provider-hosted server tools

Provider-hosted server tools (such as `google_search`, `url_context`, `code_execution`, OpenAI `web_search_preview`, or Anthropic `web_search`) are implemented as **provider-agnostic, stateless inline `gptel-make-tool` shims** (`:category "server"`), mirroring the `macher-agent-sandbox-make-cli-function` idiom.

How stateless server-tool shims work:

- **Zero subagent spawning**: each tool call executes a single stateless `gptel-request` inside a hidden ephemeral `" *macher-server-tool*"` `fundamental-mode` buffer (no `gptel-mode`, no `markdown-mode`, no VFS clone, and no subagent routing/reaping).
- **Provider-agnostic by default**: core has no provider or tool-name hardcoding — when `macher-agent-server-tool-backend` and `macher-agent-server-tool-model` are `nil` (their defaults), shims reuse the active buffer's `gptel-backend` and `gptel-model` and defer to the provider API to report unsupported server tools.
- **Clean request isolation**: the ephemeral buffer binds buffer-local `gptel-backend`, `gptel-model`, `gptel-tools nil`, `gptel-use-tools nil`, `gptel-use-context nil`, `gptel-track-media nil`, `gptel-include-reasoning nil`, and `gptel--request-params` for the requested server tools, then sends `(gptel-request prompt :buffer tmp-buf :stream nil :transforms nil ...)`. Your parent chat buffer's `gptel-backend`, `gptel-model`, `gptel-tools`, and `gptel--request-params` are never mutated.
- **Full coexistence**: because server tools are standard `:async t` `gptel-make-tool` shims, they work alongside local workspace tools, inside `ptc_execution` and `macher-agent-sandbox-ptc-only t`, and mid-turn via `use_skill`.
- **Cancel-scope & timeout safety**: single-resolution abort and cleanup (`gptel-abort`, timer cancellation, and `kill-buffer`) hook directly into `macher-agent-cancel-scope-current` and a bounded `macher-agent-server-tool-timeout` (`30.0`s) timer.

### Enabling server tools (three standard paths)

1. **Interactive buffer selection (`gptel-menu` / `gptel-tools`)**: toggle the bundled `search_web`, `google_search`, or `url_context` shims under category `"server"` in `gptel-menu` (`-t`), or add them directly to buffer-local `gptel-tools`.
2. **`SKILL.md` `allowed-tools:`**: include any bundled or custom server-tool shim alongside local workspace tools (works in direct tool calls, inside `ptc_execution`, and via `use_skill` mid-turn):

```markdown
---
name: "docs-researcher"
description: "Combines live web search with local workspace inspection."
allowed-tools:
  - read_file_in_workspace
  - search_in_workspace
  - search_web
---
Verify API behaviour against official documentation using `search_web`, then inspect the local workspace files.
```

3. **`SKILL.md` `server-tools:` (or preset `:server-tools`)**: declare provider server-tool names directly. Each name is resolved via `macher-agent-resolve-server-tool` — reusing an existing registered shim (such as `google_search` or `url_context`) or auto-creating a stateless `gptel-make-tool` shim for any custom server-tool name (such as `code_execution` or `google_maps`) — and merged into `:tools` without disabling local tools:

```markdown
---
name: "web-researcher"
description: "Grounds answers with live web search and URL context alongside local workspace files."
allowed-tools:
  - read_file_in_workspace
server-tools:
  - google_search
  - url_context
  - google_maps
---
Use the provider-hosted server tools for up-to-date facts and cite sources inline.
```

(If you want a server-tools-only skill with no local tools at all, combine `server-tools:` with `exclusive: true` and omit local `allowed-tools`.)

### Configuration (`defcustom` & provider hook)

Configure optional overrides for server-tool shims (see also [Configuration reference](https://github.com/elij/macher-agent/wiki/Installation-and-Configuration#configuration-reference-defcustom)):

- `macher-agent-server-tool-backend` (default `nil`) — when `nil`, reuses the active buffer's `gptel-backend` (relying on the provider API to report unsupported server tools). Set to a backend struct, name string, or symbol to route server-tool calls to a dedicated backend.
- `macher-agent-server-tool-model` (default `nil`) — when `nil`, reuses the active buffer's `gptel-model`. Set to a model symbol (for example `'gemini-flash-latest`) to override the model globally for server-tool shims.
- `macher-agent-server-tool-timeout` (default `30.0`) — timeout in seconds before aborting and cleaning up the ephemeral request.
- `macher-agent-server-tool-request-params-function` (`defvar`, default `nil`) — optional global hook `(lambda (server-tools backend) ...)` returning the `:request-params` plist for a provider (falling back to the default `(:tools [(:<name> nil) ...])` builder when `nil`).

### Authoring custom server-tool shims

Core `macher-agent-tools.el` exposes four provider-agnostic builders:

- `macher-agent-make-server-tool-args (&optional _server-tools)` — returns the standard single-argument `:args` schema (`query` string). Tools needing additional arguments (such as `urls` in `url_context.el` and `search_web.el`) declare their own `:args` alongside a custom `:prompt-fn`.
- `macher-agent-make-server-tool-function (server-tools &key backend model system timeout prompt-fn request-params)` — returns the stateless `:async t` `(callback &rest args)` handler:
  - `:prompt-fn` — optional `(lambda (&rest args) ...)` returning the prompt string for the request (or `nil` to signal a missing-input error; defaults to trimming the first `query` argument).
  - `:request-params` — optional plist or function `(lambda (server-tools backend) ...)` overriding `macher-agent-server-tool-request-params-function` and the default payload builder. `server-tools` may be `nil` when an explicit `:request-params` is provided.
- `macher-agent-make-server-tool (&key name description server-tools args category include backend model system timeout prompt-fn request-params)` — convenience wrapper calling `gptel-make-tool` (`:category` default `"server"`, `:include nil`, `:async t`) and registering the tool in `macher-agent-server-tools-registry`.
- `macher-agent-resolve-server-tool (name &optional backend model registry)` — looks up an existing `gptel-tool` by `name` (in `registry` or `gptel-get-tool`) or auto-creates a stateless shim via `macher-agent-make-server-tool`.

To bundle a custom server tool inside `<skills-dir>/scripts/*.el` (passing `macher-agent-secure-ast-p`):

**Host Emacs Lisp (`<skills-dir>/scripts/code_execution.el`):**

```elisp
;;; code_execution.el --- Stateless server-side code_execution tool -*- lexical-binding: t; -*-

(require 'gptel)
(require 'macher-agent-tools)

(setq macher-agent-code-execution-tool
      (gptel-make-tool
       :name "code_execution"
       :description "Execute a self-contained computation via server-side code_execution."
       :category "server"
       :include nil
       :args (macher-agent-make-server-tool-args)
       :async t
       :function (macher-agent-make-server-tool-function
                  '("code_execution")
                  :system "Use code_execution to compute the exact answer and return a concise result."
                  :timeout 45.0)))
```

To target any provider with a custom request payload (for example OpenAI Responses or Anthropic `web_search`), pass `:request-params` (and optionally `:args` + `:prompt-fn`) without touching core:

**Host Emacs Lisp:**

```elisp
;; OpenAI Responses web search shim via explicit `:request-params' (no `:server-tools' needed)
(macher-agent-make-server-tool
 :name "openai_web_search"
 :description "Search the web using OpenAI's server-side web_search_preview tool."
 :request-params '(:tools [(:type "web_search_preview")])
 :system "Search the web and return a concise answer with inline citations.")

;; Anthropic web search shim with custom `:args', `:prompt-fn', and `:request-params'
(macher-agent-make-server-tool
 :name "anthropic_web_search"
 :description "Search the web using Anthropic's server-side web_search tool."
 :args '((:name "query" :type "string" :description "Search query.")
         (:name "domain" :type "string" :optional t
          :description "Optional site or domain focus."))
 :prompt-fn (lambda (query &optional domain)
              (when (and (stringp query) (not (string-empty-p (string-trim query))))
                (if (and (stringp domain) (not (string-empty-p (string-trim domain))))
                    (format "Search %s for: %s" (string-trim domain) (string-trim query))
                  (string-trim query))))
 :request-params '(:tools [(:type "web_search_20250305" :name "web_search" :max_uses 5)]))
```

## Use-case: Custom hydrated CLI tools and sandboxed compute (PAL)

Program-Aided Language Models (PAL) offload exact calculations, parsing, or builds to deterministic runtimes instead of token prediction.

> **Script tool authoring & trust rules (`<skills-dir>/scripts/*.el`):**
> - **Three standard tool patterns**: use `gptel-make-tool` for pure Emacs Lisp tools (wrapping `:async t` handlers in `macher-agent-with-presentation-context` when accessing `context` or async callbacks), pair `gptel-make-tool` with `macher-agent-sandbox-cli-args` and `macher-agent-sandbox-make-cli-function` for allow-listed CLI tools (below), or use `macher-agent-make-server-tool` / `macher-agent-make-server-tool-function` for stateless provider server-side tools (above).
> - **Bundled & user directories (`macher-agent-skill-directories`)**: trusted Emacs Lisp validated by `macher-agent-secure-ast-p` — scripts are rejected if they contain `defun`, `cl-defun`, `defvar`, `defcustom`, `defmacro`, `defalias`, `fset`, `eval`, `advice-add`, or `setq-default` anywhere in the file. Define helpers with `cl-labels` or `let`-bound `lambda`s inside the top-level `(setq macher-agent-<name>-tool ...)` form.
> - **Workspace-local scripts (`<cwd>/skills/.../scripts/*.el` and VFS-staged scripts)**: evaluated inside the PTC sandbox interpreter (`macher-agent-sandbox`) with isolated `setq` and `ptc-function` tables, bridged `macher-agent-with-presentation-context`, bounded CPU (`macher-agent-sandbox-workspace-eval-cpu-budget`), jailed `:resolve-dir-fn` file lookups, and capability-restricted CLI constructors (only `:workdir :vfs` or `:empty`; `:workdir :workspace`, `:before-run-fn`, `:preflight-fn`, and `:on-push` are refused). Without `macher-agent-sandbox` installed (`macher-agent-evaluate-tool-forms-function` defaults to `nil`), untrusted workspace tool scripts are refused cleanly.
> - **Trusted workspaces (`macher-agent-trusted-workspaces` and Emacs `trusted-content`)**: add trusted personal or workstation directories to `macher-agent-trusted-workspaces` (or Emacs 30's `trusted-content`, excluding `:all`) in your init file to allow clean on-disk scripts in those repos to run as trusted host Emacs Lisp (while remaining scoped to that workspace). Uncommitted VFS-staged edits inside a trusted workspace still run in the PTC sandbox until flushed to disk.
> - **Naming alignment**: keep the filename (`pytest.el`), `:name` (`"pytest"`), and variable (`macher-agent-pytest-tool`) aligned.
> - **Enabling the tool**: after saving to a user skill directory, run `M-x macher-agent-initialize-skills` (workspace VFS edits reload automatically) and add `"pytest"` to a skill's `allowed-tools` (or your buffer's `gptel-tools`).

### Preferred pattern: `macher-agent-sandbox-make-cli-function`

To wrap any allow-listed CLI tool (non-blocking, cancel-scope safe, 10s sync-then-async push), place a script in `<skills-dir>/scripts/<name>.el` and pick an explicit `:workdir`:

- `:vfs` (default) — hydrate a temporary CoW snapshot containing uncommitted VFS edits.
- `:empty` — run inside a disposable empty temporary directory (ideal for stateless inspection or pure compute; no workspace root required, cleaned up on exit or abort).
- `:workspace` — run directly in the physical workspace root (trusted bundled/user scripts only; refused in workspace-local scripts). Trusted scripts may also supply an async `:preflight-fn` or synchronous `:before-run-fn`.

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
                  :workdir :vfs)))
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
                    :workdir :empty
                    :label "eval_deno")
                   nil)))
```

(Pass `:workdir :vfs` instead of `:workdir :empty` if the evaluated script needs to read uncommitted VFS files.) For pure Emacs Lisp compute, `ptc_execution` already provides a built-in yielding PAL sandbox with zero external processes.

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
