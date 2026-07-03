# Project Context

This document is the local BMAD project context for Oliver's personal Hermes
development branch. It complements `AGENTS.md`; when they overlap, follow the
stricter rule.

## Repository Role

- `origin` is the official Hermes upstream: `NousResearch/hermes-agent`.
- `fork` is Oliver's personal fork: `0662x/hermes-agent`.
- `main` must stay clean and track `origin/main`.
- Personal implementation work happens on task branches and is pushed to
  `fork`.

## Required Git Flow

Before changing files:

```bash
git status --short --branch
git switch main
git pull --ff-only origin main
git switch -c <type>/<short-description>
```

Before pushing:

```bash
git status --short --branch
git log --oneline --left-right --cherry-pick origin/main...HEAD
git push -u fork <branch>
```

When a personal branch falls behind upstream:

```bash
git fetch origin
git switch <branch>
git rebase origin/main
git push --force-with-lease fork <branch>
```

Do not use plain `git push --force`.

## Agent Operating Rules

- Explain branch-changing operations before performing them.
- Do not push to `origin`.
- Do not commit generated or unrelated files unless the task explicitly calls
  for them.
- Keep changes scoped to the user's request.
- Prefer small commits with Conventional Commit messages.
- Run the smallest meaningful verification for the touched area.
- For Python changes, prefer `scripts/run_tests.sh <target>` when tests exist.
  Use `python3 -m py_compile <file>` only as a lightweight syntax check.
- For broad or risky changes, summarize the planned files before editing.

## Hermes-Specific Constraints

- Preserve prompt caching and stable conversation context.
- Avoid adding core model tools unless every smaller option has been ruled out.
- Prefer plugins, skills, CLI commands, or service-gated tools for new
  capabilities.
- Put non-secret behavior settings in `config.yaml`; reserve `.env` for
  credentials.
- Tests must not write to the real `~/.hermes`.

## PR Readiness

A personal branch is ready to push or open as a PR only when:

- The branch is based on current `origin/main`.
- `git status --short` is clean.
- The diff contains only task-related files.
- The verification command and result are recorded.
- Any force-push used `--force-with-lease`.

