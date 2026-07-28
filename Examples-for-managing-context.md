### Configuring and extending the pipeline

You can adjust limits, remove individual steps, or register custom transformation functions in your Emacs configuration.

To adjust thresholds:

```elisp
(setq macher-agent-max-duplicate-tools 2)
(setq macher-agent-max-context-chars 24000)
```

To remove a specific transformer from the pipeline:

```elisp
(setq macher-agent-prompt-transformers
      (remove 'macher-agent-transformer-deduplicate-tools
              macher-agent-prompt-transformers))
```

To define and attach a custom prompt transformer:

```elisp
(defun my-custom-prompt-cleaner (_fsm)
  "Remove debug markers from the prompt buffer before transmission."
  (save-excursion
    (goto-char (point-min))
    (while (re-search-forward "\\[DEBUG\\]" nil t)
      (replace-match ""))))

(add-to-list 'macher-agent-prompt-transformers
             'my-custom-prompt-cleaner
             t)
```