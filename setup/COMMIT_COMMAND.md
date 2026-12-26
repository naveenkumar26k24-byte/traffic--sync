Use the `commit` skill (`.github/skills/commit/SKILL.md`) for this workflow.

Follow it exactly, starting with its read-only repository audit:

1. Display the complete audit and ask **"Commit these files?"**. Do not modify Git state during the audit.
2. Wait for explicit confirmation. If confirmed, follow the skill's staged-file check and commit-message prompt.
3. Preserve the separate progression changelog commit and existing helper workflow. Never stage arbitrary user files, expose secrets, or inspect keylogger log contents.
