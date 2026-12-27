---
name: find-gaps
description: Find what is missing, unclear or contradictory in a business case, transcript, notes or diagram, and give the BA a list of interview questions to take back to stakeholders. Use after any new transcript or diagram is added, before an interview, or when a BA asks what else they need to ask.
---

# Find gaps

Follow [data rules](../ba-project/references/data-rules.md) and the [project layout](../ba-project/references/project-layout.md).

1. Read every source in full: business case, all transcripts, diagrams and the current `analysis/gaps-and-questions.md`. Transcripts are long and positions change; skimming misses it.
2. Compare them. Look for:
   - Business case goals nobody discussed, and discussion that goes beyond the business case
   - Missing problem measure, desired outcome, scope boundary, sponsor or approver
   - Stakeholder groups mentioned but not interviewed
   - Process steps with no owner, start, end or exception path; decisions with one branch
   - Data with no source, owner or retention period; integrations nobody described
   - Contradictions, deferrals ("I'd have to check"), unclear audio and unexplained acronyms
   - Accessibility, security, privacy, records, reporting, volume, migration and training
3. Write `analysis/gaps-and-questions.md`:

| Q | Ask (role) | Question | Why it matters | Source | Priority | Status |
|---|---|---|---|---|---|---|

Priority is **Now** (blocks the business view or an epic), **Next** (blocks detailed requirements) or **Later**.

4. Then give an interview guide: the Now questions grouped by role, in a sensible conversation order, at most about 10 per interview.

Questions are open, neutral, one topic each, in the SME's own vocabulary. Do not suggest the answer. On later runs, keep IDs, mark answered questions with the source of the answer, and add only new ones.
