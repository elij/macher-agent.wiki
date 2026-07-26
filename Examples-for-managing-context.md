Naive snip (takes into account boundaries and leaves conversations intact)

```elisp
(defcustom my/max-context-chars 16000
  "The approximate maximum character length of the context history to send.
The actual length will be slightly shorter to ensure it snaps to a safe message boundary.
16,000 characters is approximately 4,000 tokens."
  :type 'integer
  :group 'macher-agent)

(defun my/nip-by-length-transformer (_fsm)
  "Truncate the hidden prompt buffer to `my/max-context-chars`.
Safely snaps to the exact boundary of a user turn to prevent cutting mid-message."
  (when-let* (((numberp macher-agent-max-context-chars))
              ((> (buffer-size) macher-agent-max-context-chars)))
    (save-excursion
      (let* ((target-pt (max (point-min) (- (point-max) macher-agent-max-context-chars)))
             (safe-pt (point-min)))
        
        (goto-char target-pt)
        
        ;; Search backwards for the nearest gptel response block
        (if-let* ((match (text-property-search-backward 'gptel 'response t)))
            ;; The exact end of the previous response is the start of the next user prompt
            (setq safe-pt (prop-match-end match))
          ;; If no response is found before the cutoff, we are inside the very first user prompt
          (setq safe-pt (point-min)))
        
        (when (> safe-pt (point-min))
          (delete-region (point-min) safe-pt)
          ;; Clean up any orphaned leading whitespace or newlines left behind
          (goto-char (point-min))
          (when (looking-at "^[ \t\n\r]+")
            (replace-match "")))))))

;; Register the transformer locally or globally
(add-hook 'gptel-prompt-transform-functions #'my/snip-by-length-transformer)

```

Max conversations to send
```elisp
(setq-local gptel--num-messages-to-send 3)
```

Other recommendations are ephemeral file reading and test fixture running subagents.