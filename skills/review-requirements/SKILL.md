---
name: review-requirements
description: Verify and validate detailed requirements for gaps, vague wording, conflicts, untestable statements and missing traceability before they go further. Use when a BA asks to review, check, critique or sanity-test requirements. For a summary that business SMEs can approve, use business-view instead.
---

# Review requirements

Report problems; do not rewrite the document unless asked.

Follow [data rules](../ba-project/references/data-rules.md).

If the BA also provides the meeting transcripts, read them in full and check the requirements against them: anything missed, misstated or not said by anyone.

## Check
- **Testable:** could a tester say pass or fail? Flag vague words.
- **Single:** one requirement per statement.
- **Complete:** error cases, empty states, permissions, volumes, reporting, data migration, integrations, accessibility, security, retention.
- **Consistent:** conflicts, duplicates, one term used two ways.
- **Traceable (verify):** has an ID, a source and a link to an epic and business requirement. Flag epics with no requirement.
- **Valuable (validate):** serves an approved epic. Flag scope that the business never approved.
- **Solution-free:** design decisions presented as requirements.

## Output
Save the full review to `requirements/review.md` (dated) and repeat the verdict and blockers in your reply.

1. A verdict: ready, or not ready and why.
2. A table ordered by severity: ID | problem | why it matters | suggested fix or question.
   - **Blocker:** dev would have to guess, or two readers would build different things.
   - **Fix:** unclear or incomplete but recoverable.
3. Questions for the business team, and separately for the dev team.

Only report real problems. Do not pad the list.
