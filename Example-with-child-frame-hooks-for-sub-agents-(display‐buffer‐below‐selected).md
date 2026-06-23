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
(setq macher-agent-hide-subagent-fn #'my-macher-hide-agent-window)
```