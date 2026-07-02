```elisp
(defun my/markdown-pgtel-mode-switch ()
  "Switch mode if a gptel-model variable exists."
    (when (local-variable-p 'gptel-model)
      (gptel-mode)))

(add-hook 'hack-local-variables-hook #'my/markdown-pgtel-mode-switch)
```