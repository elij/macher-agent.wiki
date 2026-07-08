citation: [PAL: Program-aided Language Models](https://arxiv.org/abs/2211.10435)

## macher-agent-sandbox-run
```elisp
(macher-agent-make-tool macher-agent-eval-elisp-tool
    "Evaluate Emacs Lisp code to perform maths operations, string manipulation, or data generation."
  :category "compute"
  :args '((:name "code" :type string :description "The Emacs Lisp code to evaluate. The final form will be returned to you."))
  :command-fn (lambda (payload)
                (let* ((code (plist-get payload :code))
                       (expression (condition-case nil
                                       (car (read-from-string (format "(progn %s)" code)))
                                     (error nil)))
                       (result (if expression
                                   (condition-case err
                                       (let ((res (macher-agent-sandbox-run expression '(message))))
                                         (format "%S" res))
                                     (error (error-message-string err)))
                                 "ERROR: Failed to parse code.")))
                  (make-macher-agent-lisp-result-response
                   :payload (format "EVALUATION RESULT:\n%s" result)))))
```

## deno
```elisp
(macher-agent-make-tool macher-agent-eval-deno-tool
    "Evaluate JavaScript or TypeScript code to perform maths operations, string manipulation, or data generation."
  :category "compute"
  :args '((:name "code" :type string :description "The JavaScript or TypeScript code to evaluate. Use console.log() to output the final result."))
  :command-fn (lambda (payload)
                (let* ((code (plist-get payload :code))
                       (temp-file (make-temp-file "macher-eval-" nil ".ts"))
                       (result nil))
                  
                  (with-temp-file temp-file
                    (insert code))
                  
                  (unwind-protect
                      (with-temp-buffer
                        (call-process "deno" nil t nil "run" 
                                      temp-file)
                        (setq result (string-trim (buffer-string))))
                    (delete-file temp-file))
                  
                  (make-macher-agent-lisp-result-response
                   :payload (format "EVALUATION RESULT:\n%s" result)))))
```