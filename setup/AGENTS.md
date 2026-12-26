# AGENTS.md

## Commit workflow — required for every commit

Every commit in this repository **must** use the
[`commit`](../.github/skills/commit/SKILL.md)
skill. Begin with its read-only audit and wait for an explicit **"Commit these files?"** confirmation:

> `.github/skills/commit/SKILL.md`

After confirmation, for each commit:

1. **Ask me for the commit message** before committing anything.
2. Commit the files already staged (do not stage files on your own).
3. **Prepend the progression entry to `CHANGELOG.md`** (3–4 line Progression Summary plus
   privacy-preserving Keylogger Report; never inspect log contents).
4. Commit `CHANGELOG.md` **separately** as `docs(changelog): record progression for <hash>`.
5. **Push both commits to `origin`.**

The single skill lives at `.github/skills/commit/SKILL.md`. The root `opencode.json` wires it up:
`skills` points at `./.github/skills`, `instructions` loads this file, and `commands.commit`
defines OpenCode's `/commit` from `setup/COMMIT_COMMAND.md`.

Keylogger sessions live in `setup/keylogger/Windows/logs/`; never inspect or expose log contents.
The bundled helper is
`setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`
(`--from-git --summary "..." --keylog-comparison "..." --auto-commit --auto-push`, with
`--keylog-dir setup/keylogger/Windows/logs` if needed).

Never force-push. Never commit secrets or `android/local.properties`.
