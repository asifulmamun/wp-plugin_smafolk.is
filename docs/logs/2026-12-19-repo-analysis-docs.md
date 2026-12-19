> **Do not read this file unless you need it.** Reach it only through `docs/logs/index.md`.

# 2026-12-19 - Repo analysis and documentation

## What was done

- Read every file: `smafolk.is.php`, `woo_extra_functions.php`, `assets/js`, `assets/sass`, compiled CSS and git history (13 commits, 2021-08-06 to 2021-09-30).
- Checked files and history for committed secrets (keys, passwords, tokens, credentials). None found.
- Wrote the documentation set and agent files.

## Files added

- `README.md` (replaced the two-line README)
- `AGENTS.md`, `CLAUDE.md`
- `skills/task-log-manage/SKILL.md`
- `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`
- `docs/tasks/index.md`, `docs/plans/README.md`
- `docs/logs/index.md`, this log

## Result

Documentation only. No PHP, JS, SCSS or CSS changed.

## Open issues

See "Known issues" in `docs/analysis.md` (hook to an undefined function, dependency on the theme's `_S_VERSION`, JS on every page, placeholder plugin header, hard-coded minimum order).
