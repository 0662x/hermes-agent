# Personal Development Workflow

This file is Oliver's quick reference for working on Hermes without mixing
personal code with official upstream updates.

## Update Official Hermes

```bash
cd ~/.hermes/hermes-agent
git switch main
git pull --ff-only origin main
hermes update
```

Expected shape:

```text
## main...origin/main
```

## Start Personal Work

```bash
cd ~/.hermes/hermes-agent
git switch main
git pull --ff-only origin main
git switch -c fix/my-change
```

Work on the branch, then commit:

```bash
git status --short
git add <files>
git commit -m "fix(scope): describe the change"
```

Push to the personal fork:

```bash
git push -u fork fix/my-change
```

## Refresh a Personal Branch

Use this when upstream moved after the branch was created:

```bash
git fetch origin
git switch fix/my-change
git rebase origin/main
git push --force-with-lease fork fix/my-change
```

## Open a PR

```bash
gh pr create \
  --repo NousResearch/hermes-agent \
  --base main \
  --head 0662x:fix/my-change
```

## After the PR Is Done

```bash
git switch main
git pull --ff-only origin main
git branch -d fix/my-change
git push fork --delete fix/my-change
```

## Local Safety Checks

The local pre-push hook installed from `scripts/git-hooks/pre-push-personal-guard`
blocks two common mistakes:

- pushing directly to `origin`
- pushing `main`

If it blocks a command, stop and check the branch/remotes instead of bypassing
it.

