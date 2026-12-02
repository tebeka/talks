---
name: lgtm
description: Commit the changes and open a pull request. Use when the user says LGTM, or asks to commit, open a PR or ship changes.
---

# LGTM

The work is in a git worktree, already on its own branch.

1. Run `typos` on the changed files and fix any spelling mistakes.
2. Stage only the files related to the change.
3. Commit with a message following [reference.md](reference.md).
4. Do not add a `Co-Authored-By` line or mention the agent.
5. Merge the latest main: `git fetch origin main && git merge origin/main`.
   On conflicts, stop and ask the user. Do not resolve them yourself.
6. Push the branch: `git push -u origin HEAD`.
7. Create the PR: `gh pr create --fill`. Title is the commit summary, body is the commit body.
8. Print the PR URL. Do not merge the PR, leave that to the user.
