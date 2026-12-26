# Installation and Configuration

`macher-agent` is structured as a six-package monorepo. Only the core `macher-agent` package is required; the other five packages are optional plugins that register into the core pipeline when installed (respecting the inter-plugin dependencies below).

## Package matrix

| Package | Required? | Depends on | Provides |
| --- | --- | --- | --- |
| `macher-agent` | Core | `emacs` 30.1+, `gptel` 0.9.9.6+ | `macher-agent-mode`, unit lifecycle, A2A dispatch, skills/presets, triggers, stateless server-tool shims (`search_web`, `google_search`, `url_context`, `macher-agent-make-server-tool`), `use_skill`, `submit_task_result`, `schedule_oneshot_trigger`, `log_harness_issue`, `list_available_tools`, `read_tool_schema`, `read_context_audit_log` |
| `macher-agent-wire` | Optional | `macher-agent` | Lossless shadow wire buffer, wire-only async push turns, `@compact`, `context-manager` skill, `inspect_context`, `edit_context`, API token utilisation signals |
| `macher-agent-zero-mem` | Optional | `macher-agent` (pairs with `macher-agent-wire` for automatic horizon rollover) | Pre-horizon Fixed-Point PPR associative memory recall (`search_conversation_history`, `search_parent_conversation_history`) |
| `macher-agent-sandbox` | Optional | `macher-agent` | Cooperative yielding Elisp sandbox (`ptc_execution`), PTC-only mode, `delegate_tasks_to_subagents`, `execute_subagents`, `spawn_subagent`, `send_message`, `wait_for_message`, allow-listed CLI runner |
| `macher-agent-vfs` | Optional | `macher` 0.5.2+, `macher-agent`, `macher-agent-sandbox` | Copy-on-Write VFS isolation, diff/patch review, VFS Elisp file shims, advisory locks, `wait_for_vfs_semaphore`, `search_in_workspace`, `read_media_in_workspace`, buffer scoping (`list/read/write/multi_edit/commit_buffer`) |
| `macher-agent-skills` | Optional | `macher-agent`, `macher-agent-sandbox`, `macher-agent-vfs` | Bundled skills (`plan`, `swarm`, `swarm-verifier`, `ratchet-router`, `ratchet-synthesiser`, `skill-creator`, `tool-creator`, `skill-converter`, `inkscape-multipage-presentation`), preset discovery tool (`list_available_presets`), and CLI tools (`cargo`, `rustc`, `rustup`, `ruskel`, `git`, `make`, `uv`, `deno`, `lean`, `wrangler`) |

## Installing packages

### Prerequisites

- Emacs 30.1 or higher
- [`gptel`](https://github.com/karthink/gptel) 0.9.9.6+ (required by all packages)
- `git` (used for workspace root detection and the `git` tool)
- [`macher`](https://github.com/kmontag/macher) 0.5.2+ and `rsync` (required when installing `macher-agent-vfs` / `macher-agent-skills`; ensure `(macher-install)` and `(macher-enable)` run before `macher-agent-vfs`)
- `rg` (optional, used by `search_in_workspace` in `macher-agent-vfs`)

### Installing via `package-vc-install`

Run this **once interactively** (for example in `*scratch*`, not in your init file) — or re-run it to update from `main`. For selective installs, keep only the packages you want in `pkgs` while preserving dependency order from the table above:

```elisp
(let ((url "https://github.com/elij/macher-agent.git")
      (branch "main")
      (pkgs '("macher-agent"
              "macher-agent-wire"
              "macher-agent-zero-mem"
              "macher-agent-sandbox"
              "macher-agent-vfs"
              "macher-agent-skills")))
  (cl-letf (((symbol-function 'yes-or-no-p)
             (lambda (prompt)
               (if (string-prefix-p "Overwrite previous checkout for package " prompt)
                   t
                 (y-or-n-p prompt)))))
    (dolist (pkg pkgs)
      (package-vc-install
       (cons (intern pkg)
             (list :url url
                   :lisp-dir (format "packages/%s" pkg)
                   :branch branch))))))
```

### Global installation vs buffer-local minor mode

`macher-agent` separates global framework registration from buffer-local session state:

1. **Global installation**: call `(macher-agent-install)` plus the `*-install` entry points for each plugin you install, then call `(macher-agent-initialize-skills)` once **after the last installed plugin** so plugin-registered skills and commands (such as `macher-agent-wire`'s `@compact` and `context-manager`) are indexed globally.
2. **Buffer-local activation**: enable or disable `macher-agent-mode` explicitly from `gptel-mode-hook` based on `gptel-mode` (avoid passing `#'macher-agent-mode` directly to the hook, since calling a minor mode with no argument toggles it).

`:demand t` is included below so packages load eagerly after their `:after` prerequisites even if you enable `(setq use-package-always-defer t)`:

```elisp
(use-package macher-agent
  :after gptel
  :demand t
  :custom
  ;; Resolves to ~/.config/emacs/skills or ~/.emacs.d/skills via `user-emacs-directory'
  (macher-agent-skill-directories
   (list (expand-file-name "skills" user-emacs-directory)))
  :config
  (macher-agent-install)
  (add-hook 'gptel-mode-hook
            (lambda ()
              (if gptel-mode
                  (macher-agent-mode 1)
                (macher-agent-mode -1)))))

(use-package macher-agent-wire
  :after macher-agent
  :demand t
  :custom
  (macher-agent-wire-context-signal-enabled t)
  (macher-agent-wire-context-signal-threshold 0.5) ; emit once >= 50% context used (0.0 = every turn)
  :config
  (macher-agent-wire-install))

(use-package macher-agent-zero-mem
  :after macher-agent
  :demand t
  :config
  (macher-agent-zero-mem-install))

(use-package macher-agent-sandbox
  :after macher-agent
  :demand t
  :custom
  ;; Optional power-user toggle (default nil); leave nil for smaller/local models
  (macher-agent-sandbox-ptc-only t)
  :config
  (macher-agent-sandbox-install))

(use-package macher-agent-vfs
  :after (macher macher-agent macher-agent-sandbox)
  :demand t
  :custom
  ;; Optional power-user toggle (default nil); requires `macher-agent-sandbox-ptc-only t'
  (macher-agent-vfs-elisp-shims-mode t)
  :config
  (macher-agent-vfs-install))

(use-package macher-agent-skills
  :after (macher-agent macher-agent-sandbox macher-agent-vfs)
  :demand t
  :config
  (macher-agent-skills-install)
  ;; Run once after your last installed plugin; if you omit `macher-agent-skills',
  ;; move this call into the `:config' of the last plugin you install.
  (macher-agent-initialize-skills))
```

> **Non-Git directories:** Enabling `macher-agent-mode` outside a Git/project workspace prompts `"Git init directory ...? (y or n)"` and signals a `user-error` if declined. If you also open plain non-project `gptel` chats, guard the hook with `(when (project-current) (macher-agent-mode 1))` and run `M-x macher-agent-force-enable` manually when you want to treat a non-Git directory as a workspace root.

### Recommended `gptel` settings

```elisp
(setq gptel-include-tool-results nil   ; wire buffer still replays full tool calls & results
      gptel-include-reasoning t        ; optional: show fenced reasoning blocks in chat buffer
      gptel-track-media t)             ; include images/PDFs attached via gptel-context or read_media_in_workspace
```

For local or custom `gptel` models, attach `:context-window` (in thousands of tokens) so wire snipping and API context-utilisation signals calculate accurate limits (see [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory) for how truncation epochs and token signals use this value):

```elisp
(gptel-make-openai "LocalAi"
  :host "localhost:11434"
  :endpoint "/v1/chat/completions"
  :protocol "http"
  :stream t
  :key "dummy"
  :models '((qwen-35b
             :capabilities (tool-use json media)
             :context-window 32.768)))
```

## Configuration reference (`defcustom`)

### Core (`macher-agent`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `macher-agent-skill-directories` | `nil` | Extra user directories scanned for `SKILL.md` files, `commands/`, and `scripts/` |
| `macher-agent-trusted-workspaces` | `nil` | Risky list of workspace directory prefixes whose clean on-disk tool scripts evaluate as trusted host Emacs Lisp (also honours Emacs 30 `trusted-content` entries excluding `:all`; VFS-staged edits remain sandboxed) |
| `macher-agent-async-handoff-timeout` | `10.0` | Seconds before `delegate_tasks_to_subagents` or hydrated CLI tools hand off to async push (`nil` or `0` disables) |
| `macher-agent-wait-message-timeout` | `120.0` | Bounded timeout (seconds) for `wait_for_message` (`nil` disables timeout); automatically defers while any sibling in the same delegated batch is actively working |
| `macher-agent-deadlock-check-delay` | `0.15` | Debounce delay (seconds) before checking a delegated batch for peer deadlock |
| `macher-agent-context-compaction-ratio` | `0.25` | Fraction of the derived snip budget reclaimed (dropped) on each truncation epoch (keeps `1 - ratio`, i.e. 75% at `0.25`) |
| `macher-agent-prompt-transformers` | `'(macher-agent-transformer-deduplicate-tools)` | Buffer-local prompt transformers run before transmission |
| `macher-agent-max-duplicate-tools` | `2` | Max identical tool invocations retained in outgoing prompt history |
| `macher-agent-max-tool-output-chars` | `30000` | Maximum characters retained per tool output before middle truncation |
| `macher-agent-sandbox-command-timeout` | `60` | Default timeout (seconds) for `macher-agent-sandbox-run-cli` (defined in core; note `macher-agent-sandbox-make-cli-function` defaults its own `:timeout` kwarg to `120`s unless overridden per tool, and `git.el` hardcodes `60`s) |
| `macher-agent-display-subagent-fn` | `nil` | Function `(buf)` called to display foreground subagent buffers (`nil` keeps subagents hidden) |
| `macher-agent-oneshot-trigger-max-per-buffer` | `8` | Maximum active agent-scheduled one-shot triggers per buffer |
| `macher-agent-oneshot-trigger-min-seconds` | `1.0` | Minimum delay in seconds for agent-scheduled one-shot triggers |
| `macher-agent-harness-issue-log-file` | `(expand-file-name "macher-agent-harness-issues.md" user-emacs-directory)` | Persistent Markdown log file written by `log_harness_issue` |
| `macher-agent-server-tool-backend` | `nil` | Override backend for stateless provider-hosted server tools (`nil` reuses the caller's active `gptel-backend`, deferring to the provider API to report unsupported server tools) |
| `macher-agent-server-tool-model` | `nil` | Override model for stateless server-tool shims (`nil` reuses the caller's active `gptel-model`) |
| `macher-agent-server-tool-timeout` | `30.0` | Timeout (seconds) for stateless server-tool requests before aborting and cleaning up |

### Wire, Sandbox, VFS, and Zero-Mem

> **Note:** Despite their `-mode` suffix, `macher-agent-wire-buffer-mode` and `macher-agent-vfs-elisp-shims-mode` are boolean `defcustom` variables (configure via `setq` / `:custom`), not interactive minor modes.

| Variable | Default | Purpose |
| --- | --- | --- |
| `macher-agent-wire-buffer-mode` | `t` | Boolean toggle enabling lossless shadow wire buffer replay |
| `macher-agent-wire-context-signal-enabled` | `nil` | Append ephemeral token-utilisation signal to outgoing requests |
| `macher-agent-wire-context-signal-threshold` | `0.0` | Minimum utilisation ratio (`0.0`–`1.0`) before emitting context signal |
| `macher-agent-sandbox-ptc-only` | `nil` | Expose only `ptc_execution` and turn all other tools into PTC functions |
| `macher-agent-sandbox-async-yield` | `t` | Cooperatively yield long PTC scripts back to the Emacs event loop |
| `macher-agent-sandbox-time-slice-seconds` | `0.015` | Cooperative yield slice duration in seconds |
| `macher-agent-sandbox-max-cpu-seconds` | `30.0` | Cumulative interpreter CPU budget per PTC execution (excludes async waits) |
| `macher-agent-vfs-elisp-shims-mode` | `nil` | Boolean toggle replacing verbose file tools with VFS-backed Elisp shims (`insert-file-contents`, `write-region`, etc.); requires `macher-agent-sandbox-ptc-only t` |
| `macher-agent-vfs-rsync-timeout` | `60.0` | Timeout (seconds) for temporary VFS sandbox `rsync` hydration |
| `macher-agent-zero-mem-damping-factor` | `0.6` | Personalized PageRank damping factor for associative recall |
| `macher-agent-zero-mem-entity-transition-ratio` | `0.7` | Entity vs turn transition weight in Zero-Mem PPR |
| `macher-agent-zero-mem-stop-words` | 46 common capitalised words | Stop words filtered out during Zero-Mem NER entity extraction |

### Related constants & buffer-local toggles

- `macher-agent-chars-per-token` (`defconst`, `4`) and `macher-agent-default-snip-chars` (`defconst`, `2000000`) — fallback snip-budget math when a model lacks `:context-window` (see [VFS, Context, and Memory](https://github.com/elij/macher-agent/wiki/VFS-Context-and-Memory)).
- `macher-agent-evaluate-tool-forms-function` (`defvar`, `nil`) — host protocol hook evaluating workspace-local tool scripts (`<cwd>/skills/.../scripts/*.el`). Defaults to `nil` (refusing untrusted workspace scripts); `macher-agent-sandbox-install` binds it to evaluate workspace scripts inside the PTC sandbox (bounded by `macher-agent-sandbox-workspace-eval-cpu-budget`, default `5.0`s).
- `macher-agent-sandbox-bypass` (`defvar-local`, `nil`) — per-buffer opt-in letting PTC scripts evaluate full host Emacs Lisp directly (see [PTC and Advanced Workflows](https://github.com/elij/macher-agent/wiki/PTC-and-Advanced-Workflows)).
- `macher-agent-server-tool-request-params-function` (`defvar`, `nil`) — optional global hook `(lambda (server-tools backend) ...)` overriding the default server-tool `:request-params` payload builder for custom providers (see [Skills and Custom Tools](https://github.com/elij/macher-agent/wiki/Skills-and-Custom-Tools#use-case-provider-hosted-server-tools)).

## Translating Claude Code commands to Macher

If you are coming from terminal-based coding assistants, here is how common slash commands map to idiomatic Emacs / `macher-agent` workflows:

| Claude Code command | `gptel` / `macher-agent` equivalent |
| --- | --- |
| `/compact` | `@compact` (`packages/macher-agent-wire/commands/compact.md`) |
| `/plan` | `@plan` (`packages/macher-agent-skills/skills/plan/SKILL.md`) |
| `/btw` | `M-x gptel-send` (send a follow-up even while parked awaiting background subagents/CLIs — queued async pushes fold in automatically) |
| `/rewind` | `M-x macher-agent-branch-chat`, `gptel-org-branching-context`, `M-x macher-agent-vfs-diff-review`, `C-u M-x diff-apply-hunk` (reverse hunk), `M-x macher-agent-clear-context` (reset VFS) |
| `/statusline` | `gptel` header-line (displays active model, tool call, and parked/waiting status) |
