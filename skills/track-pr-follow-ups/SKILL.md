---
name: track-pr-follow-ups
description: Decide what belongs in the current change and track separate work to do before, alongside, or after it. Use during design discussion, implementation, or PR review.
---

# Track PR Follow-Ups

Judge each discovery against the current change's acceptance criteria, affected contracts, and actual release conditions. Keep work needed for the requested outcome or safe use in the current change unless it has its own verifiable outcome and can land first. Work with its own outcome can proceed in parallel or later when the current change can be reviewed and used as intended while it is pending.

Explain whether a separate change must land first or whether that order is preferable. A behavior-preserving refactor is a good candidate to land first when it can be verified on its own and materially simplifies the feature diff.

For work tracked separately, prefer the repository responsible for it. An unresolved product rule belongs where the team tracks policy decisions. For GitHub issues, use the `create-github-issue` skill to check for duplicates and to draft or file the issue. Link the filed or reused issue to the relevant PR, parent issue, or established project as appropriate.

For implementation tasks, continue through verification and summarize the change and checks in the handoff. Include links and explain why separately tracked work has its own scope. Identify any remaining dependencies that affect rollout.

For example, a PR that starts a product subscription after its first paid purchase can meet that goal while a separate policy issue decides whether the product should offer free trials. Keep the paid purchase guarantees in the PR and record the unresolved eligibility decision in the policy tracker.
