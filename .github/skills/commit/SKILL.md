---
name: commit
description: Run the repository and Git read-only audit, then (only after explicit confirmation) commit staged changes with the existing progression changelog workflow. Use only when the user invokes /commit or explicitly asks to run this repository's commit workflow.
argument-hint: "[optional commit message]"
user-invocable: true
disable-model-invocation: true
---

# Repository Commit and Progression Changelog

Run this workflow only when explicitly invoked. The audit is read-only. Never expose credentials, secrets, environment variable values, or keylogger log contents. Preserve the existing `setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py` helper and its changelog format.

## 1. Read-only audit

Do not modify, stage, unstage, commit, or push anything during this audit.

### Repository file inventory

Print file paths (not file contents) under `Source-Code/`, `apk/`, `assets/`, and `setup/`. Exclude any `.dart_tool/`, `build/`, or `.idea/` directory, all `*.iml` files, and `android/local.properties`. Do not print secret values from any files.

### Required files and configuration

Report `PASS` or `MISSING` for:

- `.github/skills/commit/SKILL.md`
- `setup/AGENTS.md`
- `setup/COMMIT_COMMAND.md`
- `opencode.json`
- `.agents/skills.json`
- `setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`
- `setup/keylogger/Windows/logs/.gitkeep`

Validate that the Copilot skill has valid YAML frontmatter, its `name` is `commit`, and its directory is `.github/skills/commit/`. Validate that `opencode.json` and `.agents/skills.json` parse as JSON and reference the current skill location. Report Copilot registration as configured on disk; do not claim the skill is visible in Chat unless the `/` menu has actually been checked in GitHub Copilot Chat.

### Development tool status

Check and report `PASS` / `MISSING` for:

- Flutter (`flutter --version`)
- Git (`git --version`)
- Python (`python --version`)
- ADB (`adb devices`)
- OpenCode CLI (`opencode --version`, if installed)
- OpenCode configuration validity and skill/command wiring
- Copilot skill file and frontmatter validity

If a command is unavailable or errors, report that accurately; do not substitute a success-shaped result.

### Keylogger metadata

Report whether `setup/keylogger/Windows/logs/` exists and, if present, the newest `.log` filename and file size only. Never open, print, reconstruct, summarize, or compare log contents.

### Git status

Read and report:

- Current branch (`git branch --show-current`)
- `origin` remote, with any embedded credentials, query strings, and fragments removed
- Staged paths (`git diff --cached --name-status`)
- Unstaged paths (`git diff --name-status`)
- Untracked paths (`git ls-files --others --exclude-standard`)
- Overall status (`git status --short`)

Do not print diff contents. If reviewing paths or diffs reveals a likely credential or secret, do not repeat its value; report only the affected path and that it needs attention.

### Audit report and confirmation

Display the complete report with these sections:

1. Repository structure
2. Development tools status
3. Agent configuration status
4. Git status
5. PASS / MISSING summary
6. Issues requiring attention

End with this exact question and wait:

**Commit these files?**

If the user does not explicitly confirm, stop without changing any files or Git state.

## 2. Confirmed commit workflow

Proceed only after the user explicitly confirms the audit. If they decline, stop. A confirmation does not authorize staging arbitrary files: never stage user files automatically.

1. Run `git diff --cached --name-only`. If no files are staged, stop and ask the user to stage the intended files themselves.
2. List the staged paths without displaying their contents. Ask for the commit message and wait unless the user already supplied one; if supplied, confirm it before using it. Never repeat any suspected secret values.
3. Review the staged change only as needed to write an accurate summary. Do not expose secret values. If a likely credential or secret is staged, stop before committing and report its path without the value.
4. Preserve the two-commit sequence. If `CHANGELOG.md` is staged, unstage only that path after the user has confirmed the workflow so it can remain a separate changelog commit; do not discard its contents.
5. Commit the already-staged user files with the confirmed message. Capture the new hash and IST timestamp.
6. Prepare 3–4 concise, factual Progression Summary lines. For the Keylogger Report, do not inspect the log; use truthful lines stating that log contents were not inspected and no content-based comparison was performed. If there is no log, say so without inventing one.
7. Run the existing helper from the repository root, supplying the actual summary and privacy-preserving report:

   ```powershell
   python setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py `
     --changelog CHANGELOG.md --from-git `
     --keylog-dir setup/keylogger/Windows/logs `
     --summary "<3-4 factual lines>" `
     --keylog-comparison "<3-4 factual lines>" `
     --auto-commit --auto-push
   ```

   The helper updates `CHANGELOG.md`, creates the separate `docs(changelog): record progression for <hash>` commit, and pushes the commits. Do not change or replace the helper. Surface any helper, commit, or push error; do not claim success if it fails.
8. Report the primary commit hash, changelog commit hash, push result, and the added changelog entry. Do not include secrets or keylogger contents.
