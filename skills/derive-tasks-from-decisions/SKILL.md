---
name: derive-tasks-from-decisions
description: Identify and track work that remains after a product requirement, policy, or design decision is settled. Use when asked what needs to change after a planning issue, decision record, or spec PR is finalized.
---

# Derive Tasks From Decisions

1. **Find the accepted behavior.** Read the decision and its authoritative spec or merged diff. When an issue or PR is closed, verify the outcome and look for explicit agreement if the proposed change did not land. Report unresolved choices before treating them as implementation work.
2. **Compare with current behavior.** Trace the affected entry points and the relevant data, tests, or operating procedure. Identify what already meets the decision and what is missing. If the existing flow could meet the goal with a small change to the requirement, explain the concrete tradeoff and confirm the change before treating it as agreed.
3. **Scope the work to the requested owners.** Treat backend, frontend, design, operations, and QA as possible owners. Follow the scope in the request and surface work outside it when it affects sequencing. Group changes that share an observable outcome. Split work when it can be verified or delivered independently.
4. **Track verified gaps.** Check for existing tasks that cover the same outcome. When filing is requested or part of an agreed workflow, use [create-github-issue](../create-github-issue/SKILL.md). Link the accepted decision, describe the current gap and completion criteria, and use the established parent or project when one exists. Verify the issue and its links after filing.

Summarize the accepted behavior, what already covers it, and the actionable gaps with their dependencies or issue links. For requests limited to assessment, give the findings and suggested task boundaries. Start implementation only when requested.
