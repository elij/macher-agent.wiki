This matrix defines how specific Claude Code commands map conceptually and technically through the Emacs ecosystem down into the `macher-agent` implementation.

|Claude Code Command|gptel / macher / macher-agent                                                     |
|-------------------|----------------------------------------------------------------------------------|
|/compact           |[macher-agent-skills](https://github.com/elij/macher-agent-skills)                |
|/plan              |[macher-agent-skills](https://github.com/elij/macher-agent-skills)                |
|/init              |[macher-agent-skills](https://github.com/elij/macher-agent-skills)                |
|/btw               |`M-x macher-agent-inject-thought`                                                 |
|/rewind            |`M-x gptel-org-branching-context`, `M-x macher-agent-branch-chat`,  `M-x diff-apply-hunk` (to already applied hunk)|
|/goal              |[macher-agent-skills](https://github.com/elij/macher-agent-skills)                |
|/statusline        |gptel UI header-line                                                              |
