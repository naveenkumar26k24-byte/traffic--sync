# Project Template

Reusable Flutter project template with four top-level folders, a Copilot commit-progression
skill, a Windows keylogger, a changelog, and a ready-to-paste build prompt.

## Folder contract

| Folder | Purpose |
|---|---|
| `assets/` | Screenshots in `assets/screenshots/` for README, changelog and store listings. |
| `setup/` | Template scaffolding: changelog helper, `keylogger/`, `AGENTS.md`, `COMMIT_COMMAND.md`, this README. |
| `apk/` | Release APKs copied here after `flutter build apk --release`. Generated, never hand-edited. |
| `Source-Code/` | The Flutter application. All `flutter` commands run from inside this folder. |

## Quick start (for a new project)

1. Copy the four folders into the new repository.
2. Open your AI chat, add/select an agent or model, then paste the block in `PROMPT.md`,
   filling in **app name**, **statement** and **outcome**.
3. The agent scaffolds the Flutter app in `Source-Code/`, verifies analyze/test/build, copies the APK
   into `apk/`, uses the `/commit` skill for commits, and reports keylogger metadata.

## The `/commit` skill

`.github/skills/commit/SKILL.md` is the single active skill copy in Copilot's supported project
skill location. Its `name: commit` and user-invocable frontmatter configure the `/commit` slash
command. The existing helper remains at
`setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`.
Workflow per commit:

1. `/commit` prints a read-only repository and Git audit, then asks **"Commit these files?"**.
2. If no files are staged, stage the intended files yourself and invoke `/commit` again.
3. After confirmation and commit-message approval, the primary commit is created.
4. A progression entry (3-4 line Progression Summary and privacy-preserving Keylogger Report) is
   prepended to `CHANGELOG.md` and committed separately as
   `docs(changelog): record progression for <hash>`.
5. Both commits are pushed to `origin`.

OpenCode uses the same skill directory via `opencode.json`; the existing `/commit` command
template is `setup/COMMIT_COMMAND.md`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["./.github/skills"],
  "instructions": ["setup/AGENTS.md"],
  "commands": {
    "commit": {
      "description": "Commit staged files with the progression CHANGELOG workflow and push to origin",
      "template": "{file:setup/COMMIT_COMMAND.md}"
    }
  }
}
```

To verify Copilot's live registration, open GitHub Copilot Chat in this workspace, type `/`, and
confirm `commit` appears in the menu. A skill file on disk alone does not prove live discovery.
OpenCode's existing `/commit` command reads its prompt from `setup/COMMIT_COMMAND.md`.

Helper script (run from the repository root):

```powershell
python setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py `
  --changelog CHANGELOG.md --from-git `
  --keylog-dir setup/keylogger/Windows/logs `
  --summary "<3-4 line summary>" `
  --keylog-comparison "<3-4 line keylogger report>" `
  --auto-commit --auto-push
```

## The keylogger

`setup/keylogger/Windows/klog_main.cpp` is a low-level Windows keyboard hook. It is **source only** —
there is no compiled binary in this template.

```powershell
cd setup\keylogger\Windows
.\build.ps1     # compiles klog.exe (needs Visual Studio Build Tools, C++ workload)
.\run.ps1       # starts it in the background, working directory set correctly
.\check.ps1     # reports BUILT / RUNNING / LOGGING
```

It writes `logs\YYYY-MM-DD__HH-MM-SS.log`. The commit workflow reports log metadata only and
never reads or exposes log contents. If `cl.exe` is unavailable the build script says so plainly.

## Root `.gitignore`

`*.log` is ignored, so session logs stay local; `setup/keylogger/Windows/logs/.gitkeep` keeps
the directory in the repository. `android/local.properties` is machine-specific and ignored.
