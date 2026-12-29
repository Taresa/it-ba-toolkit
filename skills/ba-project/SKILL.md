---
name: ba-project
description: Start a business analysis project, check where it stands, or find out what to do next, from pre-initiation through closure. Use when a BA says they have a new project or business case, asks what phase they are in, what artifacts are missing, what comes next, or to record an approval.
---

# BA project

Read [references/project-layout.md](references/project-layout.md), [references/artifacts.md](references/artifacts.md) and [references/data-rules.md](references/data-rules.md).

## Start a project
1. Ask for the project name, the business case or problem statement, and what has happened so far.
2. Create the folder layout and `project.md`. Put source files in `sources/`.
3. Plan the approach with the BA (BABOK Business Analysis Planning): predictive, adaptive or mixed; stakeholder roles, their influence and how to engage them; who approves what; where artifacts are kept.
4. Suggest running `find-gaps` on the business case to prepare the first interviews.

## Status and next step
1. Read `project.md` and look at which files exist.
2. Report the phase, artifacts done, artifacts due in this phase, open questions and pending approvals.
3. Recommend one next step and the skill for it.

Before moving to a new phase, list what is still missing. The BA decides whether to move on; record the decision.

## Gates
- **Gate 1:** business SMEs approve the business view and epics.
- **Gate 2:** business SMEs accept the detailed requirements together with the prototype. If no prototype was built, they accept the requirements, and the approvals log says so.

Agreeing the requirements before a prototype exists is not Gate 2.

## Approvals
Record only what the BA tells you happened: what was approved, by which role, the date, the file and any conditions. Never mark something approved yourself. If an approved file changes later, say the approval needs to be confirmed again.
