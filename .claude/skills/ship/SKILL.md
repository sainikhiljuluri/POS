---
name: ship
description: Prepare a clean Conventional Commit for the current staged changes
disable-model-invocation: true
allowed-tools: Bash(git status) Bash(git status:*) Bash(git diff) Bash(git diff:*) Bash(git log) Bash(git log:*) Bash(git add src/*) Bash(git add tests/*) Bash(git add docs/*) Bash(git add scripts/*) Bash(git add public/*) Bash(git add .github/*) Bash(git add .claude/*) Bash(git add *.md) Bash(git add *.json) Bash(git add *.ts) Bash(git add *.tsx) Bash(git add *.js) Bash(git add *.yml) Bash(git add *.yaml) Bash(git add Dockerfile*) Bash(git add .gitignore) Bash(git add .editorconfig) Bash(git add .nvmrc) Bash(git add .env.example) Bash(git commit -m *)
---

Prepare a commit for the current changes.

1. `git status` to see what is staged and unstaged.
2. `git diff --staged` and `git diff` to understand the changes.
3. `git log -n 10 --oneline` to match the repo's commit style.
4. Decide on a Conventional Commit type:
   - `feat:` new user-facing capability
   - `fix:` bug fix
   - `refactor:` behavior-preserving code change
   - `chore:` tooling, deps, config
   - `test:` tests only
   - `docs:` docs only
5. Stage the right files (do **not** use `git add -A`; add by name so you
   don't sweep in `.env` or secrets).
6. Write a commit message:
   - Subject: `type(scope): short imperative summary` (≤ 70 chars)
   - Body: the **why** of the change, not the what. Reference any issue.
7. Run `git commit` with the message via a HEREDOC.
8. `git status` to confirm clean.

Do **not** push. The user decides when to push.
