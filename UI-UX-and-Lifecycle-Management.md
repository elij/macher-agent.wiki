# Part 3: UI, UX, and lifecycle management

## Subagent user interface pop-ups (window hooks)

### Problem statement
Dispatching subagents requires flexible user interface hooks to monitor active worker processes. Without hooks, background activity can obscure the primary buffer or clutter window layouts.

Default Emacs window display logic may split windows unpredictably. Subagent window hooks let users control how execution buffers appear and dismiss throughout their lifecycle.

### Option A: bottom window splits using display-buffer-below-selected
The `display-buffer-below-selected` approach presents subagent buffers in a dedicated horizontal window split beneath the active buffer. Setting fixed height constraints ensures agent progress remains visible without disrupting primary workspace navigation. Once the subagent concludes execution, the corresponding window is removed automatically:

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
  (let ((win (get-buffer-window buf)))
    (when win
      (delete-window win))))

(setq macher-agent-display-subagent-fn #'my-macher-show-agent-window)
```

### Option B: posframe overlay using posframe-show
The posframe approach displays floating child frames in the bottom-left corner of the parent frame through `posframe-show`. Multiple concurrent subagent pop-ups are stacked vertically by maintaining a counter and calculating positional offsets based on window dimensions and mode-line height. This provides a non-intrusive floating overlay that leaves buffer window configurations untouched:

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
```

## Inline LaTeX rendering (ratex.el)

### Problem statement
Language models frequently generate formulas formatted in LaTeX syntax, for example `$...$` or `\[...\]`.

Inspecting raw markup directly in output buffers degrades readability during analysis. Automatic inline rendering parses LaTeX expressions. It replaces markup with rendered graphical previews in real time as the response streams into the buffer.

<p align="center" width="100%"><img alt="ratex.el" src="https://github.com/user-attachments/assets/be9c0bb8-85f0-4935-b3ea-db58434155c9" /></p>

### Package setup and post-response rendering
The `ratex` package provides automated LaTeX preview rendering across markdown modes.

Registering a hook in `gptel-post-response-functions` ensures `ratex-refresh-previews` executes when a response completes. This renders mathematical formulas directly within `gptel-mode` interaction buffers:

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

## Auto-resuming saved conversations

### Problem statement
Saved chat transcripts often contain file-local variable declarations, such as `gptel-model` or `gptel-backend`.

When reopened in a new session, Emacs initialises the buffer in standard Markdown mode. It does not activate `gptel-mode` or `macher-agent-mode` automatically. Requiring manual mode activation creates friction during workflow restoration.

### Local variable hook implementation
Attaching a switching function to `hack-local-variables-hook` evaluates buffer-local configurations after local variables are set. If a buffer-local `gptel-model` variable is detected, the function enables `gptel-mode` and ensures `macher-agent-mode` is activated buffer-locally. With `(macher-agent-install)` called globally, enabling `macher-agent-mode` restores session management, prompt transformers, and scoped tools:

```elisp
(defun my/markdown-gptel-mode-switch ()
  "Switch mode if a gptel-model variable exists."
  (when (local-variable-p 'gptel-model)
    (gptel-mode 1)
    (unless (bound-and-true-p macher-agent-mode)
      (macher-agent-mode 1))))

(add-hook 'hack-local-variables-hook #'my/markdown-gptel-mode-switch)
```

## Interactive thought injection (/btw steering)

### Problem statement
During long-running multi-tool executions or subagent tasks, an agent may adopt a suboptimal strategy or require updated instructions before completing its active turn. Waiting for the agent to finish all remaining tool invocations before delivering guidance consumes context space and slows iteration.

### Steering mechanism and execution queue
The command `M-x macher-agent-inject-thought` (accessible through the `/btw` command) allows interactive instruction injection while the agent executes in the background. When invoked, it prompts the user for a directive string and queues it using `macher-agent-add-pending-instruction` formatted as a user override.

Upon concluding its current tool invocation, the runtime checks the pending instruction queue. `macher-agent-pipe--drain-thought-queue` injects queued user overrides directly into system directives before subsequent model turns. This provides immediate steering without interrupting process state.

## Context rewinding and branching (/rewind)

### Problem statement
When testing alternative design choices or recovering from ineffective multi-step tool calls, continuing a linear conversation thread within a contaminated context degrades model performance. Context rewinding and branching allow users to branch the chat session into isolated buffers or revert context to previous checkpoints.

### Context branching and rewind management
The command `M-x macher-agent-branch-chat` creates a cloned chat buffer. The clone inherits the conversation transcript, backend (`gptel-backend`), model (`gptel-model`), system prompt (`gptel-system-prompt`), and skill configuration. This allows independent exploration without affecting the original thread.

In Org mode environments, configuring `gptel-org-branching-context` to non-nil allows rewinding context back to specific section headings, truncating subsequent turns while preserving prior context state. Combined with patch management tools such as `M-x diff-apply-hunk`, users can revert applied workspace changes alongside chat state resets.
