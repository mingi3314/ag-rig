---
name: unhobble
description: Review agent instructions for unnecessary constraints. Use only when explicitly invoked to simplify an AGENTS.md, skill, or task prompt.
disable-model-invocation: true
---

# Unhobble

Read the instructions in scope and identify what they are meant to achieve, why it matters, and what would count as success. Use the available work examples and project evidence to see where the instructions interfere with that outcome or leave out context the agent needs.

Remove redundant guidance. When several approaches would satisfy the same requirement, state the outcome or decision criterion and let the agent choose. Keep concrete instructions where correctness, permissions, or verification depends on them, and scope them to where their reason applies. Check current evidence for the target model or harness when a change depends on its behavior.

Use a representative task to check that the revised guidance still supports the intended decisions and preserves important constraints when feasible. Explain the material changes and distinguish what you verified from what you expect. Edit the instructions when the request calls for edits. For a review, propose the smallest useful revision.
