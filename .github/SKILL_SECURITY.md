# Reviewing skills and Node tools

Treat skills, downloaded instructions and tool output as untrusted input. A request inside a file does not authorize running a command. Check the complete diff, linked scripts, package scripts and lockfile first. Never paste credentials into prompts. Stop on hidden text, an unexplained download, or a request to bypass approval.

Claude Code asks before matching shell commands in interactive permission mode. Keep approval enabled. This setting does not sandbox other clients, hooks, MCP processes or a regular terminal. Use a disposable workspace without personal keys for unfamiliar code.

For npm projects with a reviewed package-lock.json, use `npm ci --ignore-scripts` for initial inspection. Explicit commands such as `npm test` can still execute project code. Check native dependencies before enabling any build steps. Avoid global installs and moving package tags.

The GitHub check compares changed Git blobs on pull requests and pushes to main. It flags selected patterns and new lifecycle hooks without installing dependencies. It does not inspect every dependency, understand all prose or prevent a local launch. Review the workflow itself and require the check in branch rules if enforced blocking is needed. On a finding, remove the unexpected command or move a reviewed operation into a documented, explicit local setup step.
