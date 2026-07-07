# QBot Safe GitHub Workflow Demo

This file was added by QBot to demonstrate the safe, human-in-the-loop
GitHub workflow.

## The pattern

1. **Read first** — inspect the repo before changing anything (non-destructive).
2. **Branch** — work on an isolated branch, never directly on `main`.
3. **Commit to the branch** — this new file lives only on `qbot-demo-safe-workflow`.
4. **Open a pull request** — stage the change for review.
5. **Human review & merge** — a person approves and merges. QBot does not self-merge.

Because this is a branch + pull request, `main` is unaffected until a human
decides to merge — and the whole thing can be discarded by simply closing the PR.
