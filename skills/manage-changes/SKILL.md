---
name: manage-changes
description: Assess and record a change to requirements or scope, keep traceability current, and help prioritize. Use when something changes after approval, a stakeholder asks for something new, a BA asks what a change affects, or requirements need prioritizing.
---

# Manage changes

Follow [data rules](../ba-project/references/data-rules.md) and the [project layout](../ba-project/references/project-layout.md).

1. Log it in `changes/change-log.md`: `CR-01`, date, asked by (role), the change, reason, source.
2. Trace the impact: one-pager, epics, requirements, rules, diagrams, traceability, prototype, engineering handoff, tests, approvals, training and data. Name the IDs. Add each new question the change raises to `analysis/gaps-and-questions.md` with the next Q ID, and cite the CR ID as its source.
3. Give options (do now, defer, reject) with value, risk and what it delays. Leave effort to engineering unless they have given it.
4. The BA records the decision and approver. Only then update the affected files. If engineering already has the handoff, tell the BA to send them the change. Retire requirements by marking them, not deleting them.
5. Say which approvals need to be confirmed again.

For prioritizing, agree the basis first (value, risk, dependency, urgency, regulation), then propose Must / Should / Could / Won't with a reason for each. The business decides.
