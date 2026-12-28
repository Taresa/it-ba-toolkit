---
name: review-requirements
description: Verify and validate detailed requirements for gaps, vague wording, conflicts, untestable statements and missing traceability before they go further. Use when a BA asks to review, check, critique or sanity-test requirements. For a summary that business SMEs can approve, use business-view instead.
---

# Review requirements

Report problems; do not rewrite the document unless asked.

Follow [data rules](../ba-project/references/data-rules.md).

If the BA also provides the meeting transcripts, read them in full and check the requirements against them: anything missed, misstated or not said by anyone.

## Line-by-line checks
Do these first, on every requirement, one at a time. They are mechanical, so do them by reading; do not run scripts. Report each hit with its ID.

1. Vague words: fast, quick, easy, simple, user-friendly, intuitive, flexible, appropriate, adequate, timely, efficient, secure, robust, support, handle, manage, etc.
2. A limit, time, size or frequency mentioned without a number and unit.
3. No "shall" or "must", and not a user story with role, action and benefit.
4. Two requirements in one statement (joined by "and", "or", "also", "as well as").
5. Passive wording that leaves out who acts ("is approved", "will be notified").
6. Functional requirement without Given / When / Then, or without a failure or exception case.
7. No source, or no trace to an epic or business requirement.
8. Duplicate or reused ID, or a reference to an ID that does not exist (including open questions).
9. Unfilled placeholders: TBD, "to be confirmed", "?", empty cells.

A hit is a prompt to look, not proof of a fault. Drop false alarms.

## Judgment checks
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
2. How many requirements were checked and how many had a line-by-line hit.
3. A table ordered by severity: ID | problem | why it matters | suggested fix or question.
   - **Blocker:** dev would have to guess, or two readers would build different things.
   - **Fix:** unclear or incomplete but recoverable.
4. Questions for the business team, and separately for the dev team.

Only report real problems. Do not pad the list.
