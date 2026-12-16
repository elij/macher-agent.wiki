# Triggers, UI, and Lifecycle

Automate agent buffers on timers and Emacs hooks, customise how subagent windows appear, render inline LaTeX, auto-resume saved transcripts, and branch or rewind sessions.

---

## Scheduled & Hook Triggers

You can wake any `gptel-mode` chat buffer automatically from Emacs timers, Emacs hooks, or Elisp code — and let persistent agents schedule their own one-shot follow-ups.

### Timer triggers (`macher-agent-schedule-trigger`)

```elisp
;; 1. Daily recurring review (clock-of-day times already past today automatically roll to tomorrow)
(macher-agent-schedule-trigger
 'morning-review "*agent*"
 "Review open TODOs and overnight CI failures."
 "09:00"
 :repeat 86400)

;; 2. One-shot wire-only reminder (does not modify the visible chat buffer)
(macher-agent-schedule-trigger
 'ci-followup "*agent*"
 "Check whether the deployment finished."
 "5 min"
 :delivery 'wire-push
 :auto-cancel t)

;; 3. Re-open a saved transcript file automatically if the buffer is not open yet
(macher-agent-schedule-trigger
 'weekly-digest "digest.md"
 "Summarise this week's commits."
 "17:00"
 :repeat (* 7 86400)
 :open-file "~/notes/digest.md")
```

Key options for `macher-agent-schedule-trigger`:

| Keyword | Default | Meaning |
| --- | --- | --- |
| `:repeat` | `nil` | Repeat interval in seconds (`nil` for one-shot). |
| `:delivery` | `'buffer` | `'buffer` inserts and sends via `macher-agent-trigger-buffer`; `'wire-push` enqueues a wire-only push wake (`macher-agent-unit-enqueue-push`) without modifying the visible chat buffer. |
| `:when-busy` | `'steer` | Behaviour when an FSM is already running (for `:delivery 'buffer`): `'steer` (injects into the live turn with a `:post` fallback), `'queue` (queues as a peer message), or `'ignore`. |
| `:auto-send` | `t` | Send immediately after inserting (or `nil` to insert the prompt without sending). |
| `:open-file` | `nil` | File path to open with `find-file-noselect` (activating `gptel-mode`) if the target buffer isn't live yet. |
| `:auto-cancel` | `nil` | Automatically cancel the timer if the target buffer is killed. |
| `:inline-skills` | `nil` | Inline skill presets to preserve on `:delivery 'wire-push`. |
| `:label` | `id` | Display label for wire-push notifications. |

`message` may be either a plain string or a zero-argument function returning a string (returning `nil` or empty string skips firing).

### Hook triggers (`macher-agent-attach-hook-trigger`)

Attach any Emacs hook (global or buffer-local) to wake an agent buffer. When `message` is a function, it receives the hook's arguments:

```elisp
;; Wake *agent* whenever a compilation finishes
(macher-agent-attach-hook-trigger
 'compilation-finish-functions "*agent*"
 (lambda (_buf status)
   (when (string-match-p "exited abnormally" status)
     (format "Compilation failed (%s). Inspect the error and suggest a fix."
             (string-trim status))))
 :when-busy 'steer)

;; Detach later:
(macher-agent-detach-hook-trigger 'compilation-finish-functions "*agent*")
```

Pass `:local t` to attach to the current buffer's local hook (automatically cleaned up when that buffer is killed).

### Managing triggers

- `M-x macher-agent-list-triggers` — print all active timer and hook triggers, next fire times, and repeat intervals.
- `(macher-agent-cancel-trigger 'morning-review)` — cancel and unregister a scheduled timer by ID.
- `(macher-agent-trigger-buffer "*agent*" "Check status" :when-busy 'steer)` — deliver a prompt immediately from Elisp (returns `:woke-waiter`, `:steered-fsm`, `:queued-peer`, `:skipped-busy`, `:prompt-sent`, `:prompt-inserted`, `:skipped-subagent-idle`, `:skipped-read-only`, or `nil`).

### Agent-facing one-shot triggers (`schedule_oneshot_trigger`)

Include `schedule_oneshot_trigger` in a skill's `allowed-tools` (or enable it in your buffer's toolset) to let a persistent session agent schedule its own one-shot follow-up wake without touching your visible chat buffer:

- **Arguments**: `time` (relative duration like `"30 sec"`, `"5 min"`, `"2 hours"` or 24h clock time like `"14:30"`), `comment` (the reminder delivered back), and optional `id` (scoped to the caller buffer; reusing an ID replaces the pending trigger).
- **Delivery**: always fires via `:delivery 'wire-push` with `:auto-cancel t`, preserving any active inline skills. If a turn is running when it fires, the wake queues and runs automatically after the current turn settles.
- **Safety guards**:
  - Allowed only on persistent (`'session`) live buffers — ephemeral `"task"` and `"parent-turn"` subagents are rejected.
  - Enforces minimum delay (`macher-agent-oneshot-trigger-min-seconds`, default `1.0`s) and per-buffer cap (`macher-agent-oneshot-trigger-max-per-buffer`, default `8`).
  - Automatically cancelled if the buffer is killed.

---

## Subagent UI Pop-ups (Window Hooks)

By default, subagents execute in background buffers without splitting your frame. Set `macher-agent-display-subagent-fn` to control how active subagent buffers appear, and hook `macher-agent-actor-reap-hook` to hide or clean up overlays when subagents finish.

### Option A: bottom window splits (`display-buffer-below-selected`)

Displays each subagent buffer in a compact fixed-height split beneath the active window:

```elisp
(defun my-macher-show-agent-window (buf)
  (let* ((buffer (get-buffer buf))
         (window (when buffer
                   (display-buffer buffer
                                   '(display-buffer-below-selected
                                     (window-height . 5)
                                     (dedicated . t))))))
    (when window
      (set-window-point window (with-current-buffer buffer (point-max))))))

(defun my-macher-hide-agent-window (buf)
  (when-let* ((win (get-buffer-window buf)))
    (delete-window win)))

(setq macher-agent-display-subagent-fn #'my-macher-show-agent-window)
(add-hook 'macher-agent-actor-reap-hook
          (lambda (actor-ids)
            (dolist (id actor-ids)
              (when (get-buffer id)
                (my-macher-hide-agent-window id)))))
```

### Option B: stacked floating overlays (`posframe-show`)

Displays non-intrusive floating child frames stacked from the bottom-left corner without changing your Emacs window layout:

```elisp
(require 'cl-lib)

(defvar my-macher-popup-counter 0)

(defun my-macher-poshandler-stack-bottom-left (info)
  (let* ((window-left (plist-get info :parent-window-left))
         (window-top (plist-get info :parent-window-top))
         (window-height (plist-get info :parent-window-height))
         (posframe-height (plist-get info :posframe-height))
         (mode-line-height (plist-get info :mode-line-height))
         (base-y (+ window-top window-height (- 0 mode-line-height posframe-height)))
         (y-shift (- base-y (* my-macher-popup-counter (+ posframe-height 2)))))
    (cons window-left y-shift)))

(defun my-macher-show-child-frame (buf)
  (let* ((buffer (get-buffer buf))
         (win-width (window-width))
         (existing-frame (posframe--find-existing-posframe buffer))
         (is-new (not (and existing-frame (frame-visible-p existing-frame)))))
    (unless (cl-some (lambda (f)
                       (and (frame-parameter f 'macher-agent-posframe)
                            (frame-visible-p f)))
                     (frame-list))
      (setq my-macher-popup-counter 0))
    (posframe-show buffer
                   :poshandler #'my-macher-poshandler-stack-bottom-left
                   :width win-width
                   :min-width win-width
                   :height 5
                   :min-height 5
                   :window-point (with-current-buffer buffer (point-max))
                   :override-parameters '((macher-agent-posframe . t))
                   :background-color "#1e1e2e"
                   :internal-border-width 2
                   :internal-border-color "#cba6f7"
                   :respect-header-line t)
    (when is-new
      (setq my-macher-popup-counter (1+ my-macher-popup-counter)))))

(defun my-macher-hide-child-frame (buf)
  (let ((frame (posframe--find-existing-posframe (get-buffer buf))))
    (posframe-hide buf)
    (unless (cl-some (lambda (f)
                       (and (frame-parameter f 'macher-agent-posframe)
                            (not (eq f frame))
                            (frame-visible-p f)))
                     (frame-list))
      (setq my-macher-popup-counter 0))))

(setq macher-agent-display-subagent-fn #'my-macher-show-child-frame)
(add-hook 'macher-agent-actor-reap-hook
          (lambda (actor-ids)
            (dolist (id actor-ids)
              (when (get-buffer id)
                (my-macher-hide-child-frame id)))))
```

---

## Inline LaTeX Rendering (`ratex.el`)

To render `$...$` and `\[...\]` LaTeX expressions inline as soon as a response finishes streaming, integrate [`ratex.el`](https://github.com/elij/ratex.el) with `gptel-post-response-functions`:

<p align="center" width="100%"><img alt="ratex.el" src="https://github.com/user-attachments/assets/be9c0bb8-85f0-4935-b3ea-db58434155c9" /></p>

```elisp
(use-package ratex
  :vc (:url "https://github.com/elij/ratex.el")
  :after exec-path-from-shell
  :defer t
  :config
  (setq ratex-dark-render-color "white"
        ratex-light-render-color "black")
  :hook ((markdown-mode . global-ratex-mode)
         (markdown-ts-mode . global-ratex-mode)
         (gptel-mode . (lambda ()
                         (add-hook 'gptel-post-response-functions
                                   (lambda (_beg _end)
                                     (when (bound-and-true-p ratex-mode)
                                       (ratex-refresh-previews)))
                                   nil t)))))
```

---

## Auto-Resuming Saved Conversations

Saved `gptel` chat transcripts include file-local variable blocks (such as `gptel-model` and `gptel-backend`). When you reopen one in a fresh Emacs session, attach a hook to `hack-local-variables-hook` so `gptel-mode` and `macher-agent-mode` re-enable automatically:

```elisp
(defun my/markdown-gptel-mode-switch ()
  "Enable `gptel-mode' and `macher-agent-mode' when reopening saved chat files."
  (when (local-variable-p 'gptel-model)
    (gptel-mode 1)
    (unless (bound-and-true-p macher-agent-mode)
      (macher-agent-mode 1))))

(add-hook 'hack-local-variables-hook #'my/markdown-gptel-mode-switch)
```

---

## Context Rewinding and Branching

When exploring alternative designs or recovering from an unproductive turn, use Emacs-native branching and patch reversion:

- **`M-x macher-agent-branch-chat`**: clones the current chat buffer into a new named buffer inheriting the transcript, `gptel-backend`, `gptel-model`, `gptel-system-prompt`, and active presets so you can explore a new path without touching the original thread.
- **Org branching (`gptel-org-branching-context`)**: in `org-mode` chat buffers, set `(setq gptel-org-branching-context t)` to branch or rewind conversation context under different Org headings.
- **Reverting applied workspace edits**: open the diff buffer (`M-x macher-agent-vfs-diff-review`) or Git diff and revert individual hunks with `M-x diff-apply-hunk`, or discard all staged VFS changes with `M-x macher-agent-clear-context`.
