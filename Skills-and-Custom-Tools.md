# Skills and Custom Tools

Skills are reusable Markdown presets (`SKILL.md`) that bundle system instructions, allowed tools, optional model/backend overrides, and PTC primitives. Commands (`commands/*.md`) work the same way for one-shot inline routines like `@compact`.

## Discovery and precedence

Skills, commands, and custom Elisp tool scripts (`skills/scripts/*.el`) are discovered from four tiers in descending priority order:

```
workspace (<project>/skills/)  >  user (macher-agent-skill-directories)  >  plugin packages  >  bundled core
```

Call `M-x macher-agent-initialize-skills` after adding or editing skill directories. Workspace-local `SKILL.md` files staged inside the VFS are picked up automatically without saving to disk first.

## Built-in skills and CLI tools

### Bundled skills (`macher-agent-skills` & `macher-agent-wire`)

| Skill / Command | Invocation | Role |
| --- | --- | --- |
| `plan` | `@plan` | Read-only planner that consults `skill-creator`, delegates implementation workers, and runs verification |
| `swarm` | `@swarm` | Zero-VFS message-passing swarm coordinator spawning workers, `*verifier*`, and `*monitor*` |
| `swarm-verifier` / `swarm-monitor` | Used by `@swarm` | Fail-fast verifier and stall/deadlock monitor (`swarm_watch`, `swarm_nudge`) |
| `ratchet-router` / `ratchet-synthesiser` | `@ratchet-router` | Vertical-slice delegation with metacognitive preset evolution |
| `skill-creator` | `@skill-creator` | Discovers existing presets/tools and authors JIT `SKILL.md` files or tools |
| `tool-creator` | `@tool-creator` | Creates, edits, and statically verifies workspace-local Elisp tools |
| `skill-converter` | `@skill-converter` | Converts Claude-style skills and scripts into `macher-agent` format |
| `compact` | `@compact` | Compacts or replaces completed turns via `edit_context` without modifying the visible chat buffer |
| `inkscape-multipage-presentation` | `@inkscape-multipage-presentation` | Native Inkscape multi-page SVG authoring |

### Bundled allow-listed CLI tools (`macher-agent-skills`)

All bundled CLI tools execute directly without a shell against a temporary hydrated VFS copy (so uncommitted VFS edits are visible to builds/tests) and automatically hand off to async push after 10 seconds:

- **Rust**: `cargo`, `rustc`, `rustup`, `ruskel`
- **Build & VCS**: `git`, `make`
- **JS/TS, Python, Lean, Cloudflare**: `deno`, `uv`, `lean`, `wrangler`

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
- `allowed-tools` — tool names permitted when this skill is active.
- `ptc-primitives` — subset exposed as PTC functions when `macher-agent-sandbox-ptc-only` is `nil`.
- `boot-directive` — injected on the buffer's first turn only (omitted on subsequent turns).
- `exclusive: true` — replaces baseline tools rather than merging with them.
- `model`, `backend` — optional model/backend override for this skill.
- `disable-local-tools: true` — omits all local tools/PTC and forwards `allowed-tools` as provider-hosted remote tools.

Invoke any skill inline for one turn (`@elisp-reviewer ...`) or attach it to the current buffer with `M-x macher-agent-use-skill`.

---

## Use-case: Auto skills via `use_skill`

Instead of loading every tool upfront, enable `use_skill` on a general assistant buffer. `macher-agent` injects a compact `<available_skills>` catalogue into the system prompt so the model can switch into a specialist preset mid-turn and restore its baseline automatically when done:

```elisp
;; Activate a skill mid-turn (direct tool call or inside ptc_execution)
(use-skill "elisp-reviewer")

;; Restore original buffer presets once the subtask finishes
(use-skill nil t)
```

Commands (such as `@compact`) and remote-tool skills (`disable-local-tools: true`) are excluded from mid-turn `use_skill` switching and should be invoked inline or via `delegate_tasks_to_subagents`.

## Use-case: Self-evolving agent (JIT skill creation)

An orchestrator can author a brand-new `SKILL.md` directly inside the VFS and immediately spawn a sub-agent equipped with it — no restart or manual disk save required:

1. Write `skills/test-worker/SKILL.md` via `write-region` (with VFS shims) or `write_file_in_workspace`:

```markdown
---
name: "test-worker"
description: "Focused worker that implements changes and submits its summary."
boot-directive: "Verify workspace dependencies before starting."
allowed-tools:
  - submit_task_result
---
Complete the assigned task and submit your result with `submit_task_result`.
```

2. Delegate immediately using `:presets (vector "test-worker")`:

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
- Prior local tool blocks in wire history are flattened into plain text automatically so the remote backend never sees local `functionCall` / `functionResponse` parts alongside server tools.
- When delegated to a sub-agent (`:presets (vector "google-search")`), `submit_task_result` is omitted and the worker completes cleanly by replying in plain text:

```elisp
(delegate-tasks-to-subagents
 (vector (list :buffer_name "*web-search*"
               :presets (vector "google-search")
               :instructions "Find the latest release notes and cite the official announcement.")))
```

## Use-case: Custom hydrated CLI tools and sandboxed compute (PAL)

Program-Aided Language Models (PAL) offload exact calculations, parsing, or builds to deterministic runtimes instead of token prediction.

### Preferred pattern: `macher-agent-sandbox-make-cli-function`

To wrap any allow-listed CLI tool (non-blocking, VFS-hydrated, cancel-scope safe, 10s sync-then-async push), place a script in `<skills-dir>/scripts/<name>.el`:

```elisp
;;; pytest.el --- Allow-listed pytest CLI tool over hydrated VFS -*- lexical-binding: t; -*-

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

For evaluating ad-hoc TypeScript/JavaScript snippets (when you want a custom code-eval tool in addition to the bundled `deno` CLI tool):

```elisp
(setq macher-agent-eval-deno-tool
      (gptel-make-tool
       :name "eval_deno"
       :description "Evaluate JavaScript or TypeScript code and return stdout."
       :category "execution"
       :args '((:name "code" :type "string"
                :description "Code to evaluate; use console.log() for output."))
       :async t
       :function (macher-agent-with-presentation-context (code)
                   (let ((temp-file (make-temp-file "macher-eval-" nil ".ts")))
                     (with-temp-file temp-file (insert code))
                     (unwind-protect
                         (with-temp-buffer
                           (call-process "deno" nil t nil "run" temp-file)
                           (format "EVALUATION RESULT:\n%s" (string-trim (buffer-string))))
                       (delete-file temp-file))))))
```

For pure Emacs Lisp compute, `ptc_execution` already provides a built-in yielding PAL sandbox with zero external processes.

## Use-case: Agent-native artefacts (Org-Babel visual recaps)

For reviewing large diffs or UI changes, a `visual-recap` skill can read workspace diffs and write a structured `.org` recap containing:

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
