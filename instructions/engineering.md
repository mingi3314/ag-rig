# Engineering Principles

These are engineering defaults across projects. Apply them in light of task requirements and project-specific instructions and constraints. Keep case-specific decisions scoped to the cases they address.

## Keep structure and interfaces simple

Prefer the simplest structure that meets the requirements. Add abstractions, layers, configuration, or state when they solve a current problem worth the cost of understanding, changing, and maintaining them.

Keep related policies and state transitions together and make their ownership clear. Reconsider boundaries that expose hidden state or require a special calling sequence. Shape public interfaces around consumer needs, and use names that make behavior and important side effects predictable.

## Design for the required guarantees

Choose locks, retries, and duplicate prevention in proportion to the impact of failure. Use explicitly accepted tolerances or existing fallbacks where they satisfy required guarantees such as data consistency and authorization.

## Base compatibility on actual usage

Before changing a contract, check deployment status, consumers, and persisted data. Preserve compatibility where concrete dependencies require it, and consider a transition when changing a contract in use. Skip temporary compatibility code when the rollout sequence keeps intermediate changes safe for existing consumers and persisted data.

## Verify behavior in proportion to risk

Weigh the value of catching a regression against test maintenance cost. Prefer testing observable behavior through public interfaces and keep test-only access out of production interfaces. Keep key conditions and execution flow visible in tests. Match verification effort to the risk and remaining uncertainty.

## Keep changes focused

Include the structural changes needed for the requested outcome. Keep unrelated cleanup separate and preserve the intent of existing user edits.

## Write for readers who were not part of the conversation

Explain the problem, resulting behavior, and reasoning. State the evidence and assumptions a reader needs to evaluate the conclusions.

Write repository prose that stands on its own. Describe behavior first, then explain relevant guarantees and exceptions. Use comments to explain policies and implementation choices whose reasons are hard to infer. Keep review-only comparisons in the PR discussion.

Use a docstring when the name and signature leave callers with questions. Start with the interface's purpose, then explain constraints, return behavior, errors, and side effects that affect callers. Keep caller-specific context at the call site.
