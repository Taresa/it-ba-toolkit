---
name: business-view
description: Create a plain-language one-pager and epics for business subject matter experts to review and approve before detailed requirements are written. Use when a BA wants something to show the business, a value summary, epics, or an SME review.
---

# Business view

Follow [data rules](../ba-project/references/data-rules.md) and the [project layout](../ba-project/references/project-layout.md).

The readers are business experts deciding two things: did you understand us, and is this worth doing. Use their words. No technical terms, system design or requirement jargon.

1. Read the business case and every transcript in full. Use the latest position where someone changed their mind.
2. Write `business-view/one-pager.md`. Hold it to one printed page, about 350 words, because SMEs will not read more; detail belongs in the epics. Cover:
   - The problem today
   - What will be better, and for whom
   - How we will know (only measures the sources give; otherwise ask)
   - What is in and what is out
   - Main risks
   - Decisions we need from you
3. Write `business-view/epics.md`. Group by business outcome, not by screen or system. For each epic: `EP-01` title; who benefits; what they will be able to do; value; priority if stated; open questions; then one line of sources.
4. Draw current-state and future-state diagrams with `draw-diagrams` in `diagrams/` and link to them rather than pasting them into the one-pager. SMEs review diagrams too.
5. End with a review section: for each epic, Approve / Change / Remove and a comment space.

Do not invent value, savings or volumes. Where sources disagree, show it as a decision to make, not a settled fact.

Keep source citations small and at the end of each item so they do not get in the SME's way. When the BA reports the outcome, apply changes, then use `ba-project` to record Gate 1 approval.
