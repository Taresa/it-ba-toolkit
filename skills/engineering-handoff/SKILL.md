---
name: engineering-handoff
description: Package approved requirements, diagrams and the prototype into a starting point for the engineering team. Use when a BA is ready to present to developers or engineering, or asks for engineering requirements.
---

# Engineering handoff

Follow [data rules](../ba-project/references/data-rules.md) and the [project layout](../ba-project/references/project-layout.md).

1. Check Gate 2 in `project.md`. If it is missing, label the handoff **NOT YET ACCEPTED BY BUSINESS**.
2. Check `requirements/review.md`. State its verdict, date and any blockers still open at the top of the handoff. If there is no review, or the requirements changed after it, label the handoff **REQUIREMENTS NOT REVIEWED** and offer to run `review-requirements`.
3. Compare the prototype, requirements and diagrams. List every disagreement and resolve it with the BA first.
4. Write `handoff/engineering-handoff.md`:
   - Problem, outcome and scope, in a few lines
   - Users and main workflows
   - Requirements by epic, with priority and acceptance criteria
   - Business rules, data items, integrations, non-functional and transition requirements
   - Diagrams
   - Prototype: how to open it, what it shows, **what is faked**, what must not be copied
   - Decisions made and why
   - Open questions and risks
5. List questions for engineering: feasibility, constraints, design options, effort.

The BA describes needs; engineering chooses the design. Do not present the prototype's code as a design.
