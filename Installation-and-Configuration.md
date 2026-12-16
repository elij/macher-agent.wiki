# Installation and Configuration

`macher-agent` is structured as a six-package monorepo. Only the core `macher-agent` package is required; the other five packages are optional plugins that register into the core pipeline when installed.

## Package matrix

| Package | Required? | Provides |
| --- | --- | --- |
| `macher-agent` | Core | `macher-agent-mode`, unit lifecycle, A2A dispatch, skills/presets, triggers, `use_skill`, `submit_task_result`, `schedule_oneshot_trigger`, `log_harness_issue` |
| `macher-agent-wire` | Optional | Lossless shadow wire buffer, wire-only async push turns, `@compact`, `inspect_context`, `edit_context`, API token utilisation signals |
| `macher-agent-zero-mem` | Optional | Pre-horizon associative/PPR memory recall (`search_conversation_history`, `search_parent_conversation_history`) |
| `macher-agent-sandbox` | Optional | Cooperative yielding Elisp sandbox (`ptc_execution`), PTC-only mode, `delegate_tasks_to_subagents`, `execute_subagents`, `spawn_subagent`, `send_message`, `wait_for_message`, allow-listed CLI runner |
| `macher-agent-vfs` | Optional | Copy-on-Write VFS isolation, diff/patch review, VFS Elisp file shims, advisory locks, `wait_for_vfs_semaphore`, `search_in_workspace`, buffer scoping |
| `macher-agent-skills` | Optional | Bundled skills (`plan`, `swarm`, `ratchet-router`, `skill-creator`, `tool-creator`, `skill-converter`) and CLI tools (`cargo`, `git`, `make`, `uv`, `deno`, `lean`, `wrangler`) |

## Installing packages

### Prerequisites

- Emacs 30.1 or higher
- `gptel` and `macher` (ensure `(macher-install)` and `(macher-enable)` run before `macher-agent`)
- `git` and `rsync` (used by VFS hydration)
- `rg` (optional, used by `search_in_workspace`)

### Installing via `package-vc-install`

Run this once (or re-run to update all packages from `main`):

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

1. **Global installation**: call `(macher-agent-install)` plus the `*-install` entry points for each plugin package you installed, followed by `(macher-agent-initialize-skills)` once at the end.
2. **Buffer-local activation**: enable or disable `macher-agent-mode` explicitly from `gptel-mode-hook` based on `gptel-mode` (avoid passing `#'macher-agent-mode` directly to the hook, since calling a minor mode with no argument toggles it):

```elisp
(use-package macher-agent
  :after (gptel macher)
  :custom
  (macher-agent-skill-directories '("~/.config/emacs/skills"))
  :config
  (macher-agent-install)
  (add-hook 'gptel-mode-hook
            (lambda ()
              (if gptel-mode
                  (macher-agent-mode 1)
                (macher-agent-mode -1)))))

(use-package macher-agent-wire
  :after macher-agent
  :custom
  (macher-agent-wire-context-signal-enabled t)
  :config
  (macher-agent-wire-install))

(use-package macher-agent-zero-mem
  :after macher-agent
  :config
  (macher-agent-zero-mem-install))

(use-package macher-agent-sandbox
  :after macher-agent
  :custom
  (macher-agent-sandbox-ptc-only t)
  :config
  (macher-agent-sandbox-install))

(use-package macher-agent-vfs
  :after (macher-agent macher-agent-sandbox)
  :custom
  (macher-agent-vfs-elisp-shims-mode t)
  :config
  (macher-agent-vfs-install))

(use-package macher-agent-skills
  :after (macher-agent macher-agent-vfs)
  :config
  (macher-agent-skills-install)
  (macher-agent-initialize-skills))
```

### Recommended `gptel` settings

```elisp
(setq gptel-include-tool-results nil   ; wire buffer still replays full tool calls & results
      gptel-include-reasoning t        ; optional: show fenced reasoning blocks in chat buffer
      gptel-track-media t)
```

For local or custom `gptel` models, attach `:context-window` (in thousands of tokens) so wire snipping and API context-utilisation signals calculate accurate limits:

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
| `macher-agent-async-handoff-timeout` | `10.0` | Seconds before `delegate_tasks_to_subagents` or hydrated CLI tools hand off to async push |
| `macher-agent-wait-message-timeout` | `120.0` | Bounded timeout (seconds) for `wait_for_message` (`nil` disables timeout) |
| `macher-agent-max-duplicate-tools` | `2` | Max identical tool invocations retained in outgoing prompt history |
| `macher-agent-max-tool-output-chars` | `30000` | Maximum characters retained per tool output |
| `macher-agent-sandbox-command-timeout` | `60` | Default timeout (seconds) for sandboxed CLI commands |
| `macher-agent-display-subagent-fn` | `nil` | Function `(buf)` called to display foreground sub-agent buffers |
| `macher-agent-oneshot-trigger-max-per-buffer` | `8` | Maximum active agent-scheduled one-shot triggers per buffer |
| `macher-agent-oneshot-trigger-min-seconds` | `1.0` | Minimum delay in seconds for agent-scheduled one-shot triggers |
| `macher-agent-harness-issue-log-file` | `~/.config/emacs/macher-agent-harness-issues.org` | Log file written by `log_harness_issue` |

### Wire, Sandbox, VFS, and Zero-Mem

| Variable | Default | Purpose |
| --- | --- | --- |
| `macher-agent-wire-buffer-mode` | `t` | Enable lossless shadow wire buffer replay |
| `macher-agent-wire-context-signal-enabled` | `nil` | Append ephemeral token-utilisation signal to outgoing requests |
| `macher-agent-wire-context-signal-threshold` | `0.0` | Minimum utilisation ratio (`0.0`–`1.0`) before emitting context signal |
| `macher-agent-sandbox-ptc-only` | `nil` | Expose only `ptc_execution` and turn all other tools into PTC functions |
| `macher-agent-sandbox-async-yield` | `t` | Cooperatively yield long PTC scripts back to the Emacs event loop |
| `macher-agent-sandbox-time-slice-seconds` | `0.015` | Cooperative yield slice duration in seconds |
| `macher-agent-sandbox-max-cpu-seconds` | `30.0` | Cumulative interpreter CPU budget per PTC execution (excludes async waits) |
| `macher-agent-vfs-elisp-shims-mode` | `nil` | Replace verbose file tools with VFS-backed Elisp shims (`insert-file-contents`, `write-region`, etc.) |
| `macher-agent-vfs-rsync-timeout` | `60.0` | Timeout (seconds) for temporary VFS sandbox `rsync` hydration |
| `macher-agent-zero-mem-damping-factor` | `0.6` | Personalized PageRank damping factor for associative recall |
| `macher-agent-zero-mem-entity-transition-ratio` | `0.7` | Entity vs turn transition weight in Zero-Mem PPR |

## Translating Claude Code commands to Macher

If you are coming from terminal-based coding assistants, here is how common slash commands map to idiomatic Emacs / `macher-agent` workflows:

| Claude Code command | `gptel` / `macher-agent` equivalent |
| --- | --- |
| `/compact` | `@compact` (`packages/macher-agent-wire/commands/compact.md`) |
| `/plan` | `@plan` (`packages/macher-agent-skills/skills/plan/SKILL.md`) |
| `/btw` | `M-x gptel-send` (or send a follow-up while parked — queued async pushes fold in automatically) |
| `/rewind` | `M-x macher-agent-branch-chat`, `gptel-org-branching-context`, `M-x diff-apply-hunk` |
| `/statusline` | `gptel` header-line (displays active model, tool call, parked/waiting status) |
