---
name: commit-and-rebase
description: "Use when asked to commit current changes, create a proper commit message, sync with the base branch, or rebase a feature branch before sharing it."
---

# Commit And Rebase

Follow this short workflow when the user asks to commit changes and rebase the current feature branch.

## Steps

0. Before any Git remote operation, check for sandbox proxy overrides that break SSH. If `GIT_SSH_COMMAND`, `http_proxy`, `https_proxy`, `all_proxy`, or `ALL_PROXY` are set to `localhost` or other proxy values in a sandbox, clear them for this shell before continuing:

```bash
unset GIT_SSH_COMMAND
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY all_proxy ALL_PROXY
```

If the environment still fails with `nc: connection failed`, `SOCKS error 2`, or GitHub SSH auth hangs, treat it as a sandbox proxy issue rather than a GitHub credential problem.

1. Check `git status --short --branch`, the current branch, and recent commits. Find the base branch from `origin/HEAD`; fall back to `main` or `master`.
2. Review the diff and separate the user's intended files from unrelated or pre-existing changes. Do not stage everything automatically.
3. Group related files into logical commits. Each implementation commit should include its related tests, documentation, and changelog entry.
4. Run the most relevant test, lint, or build command available in `package.json` or the README.
5. Propose the implementation commit including all related files (code, tests, docs, and changelog), list the exact files, and ask for confirmation.
6. After confirmation, stage the approved implementation files and create the implementation commit. Optionally, create a separate changelog commit first, then use `git commit --fixup` to squash it into the implementation commit during interactive rebase if preferred.
7. Fetch the base branch, show what will be rebased, and ask for confirmation before running `git rebase <base-ref>`.
8. Verify the final status and recent log. Report the commit, validation result, rebase result, and whether a force-with-lease push is needed.

## Rules

- Never discard work with `git reset --hard` or `git checkout --`.
- Never commit, rebase, amend, or push without confirmation.
- Stop on conflicts and let the user resolve them.
- If the current branch is the base branch, stop and ask the user to switch branches.
- Do not silently stash, include unrelated files, or force-push.
- Before `git fetch`, `git pull`, or `git rebase`, verify that sandbox proxy environment variables are not overriding SSH. If they are, clear them in the current shell before proceeding.
- Create one commit per logical change. Include the related implementation, tests, documentation, and changelog entry in that change's commit.
- Do not place unrelated changes in the same commit.
- Optionally use `git commit --fixup` and interactive rebase to combine a standalone changelog commit into the implementation commit if the user prefers.
