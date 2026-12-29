# it-ba-toolkit product file

Status: first build, 2026-12-27

## Problem
Business analysts in IT departments turn conversations with business teams into diagrams, requirements and something engineering can start from. This is manual, and business experts often cannot judge value from a detailed requirements document.

## Users
| Who | What they need |
|---|---|
| BA in an IT department (primary) | Drafts they can trust and edit |
| Business subject matter expert (SME) | Plain-language value, something to click, an easy way to change it |
| Engineering team | Detailed requirements and a prototype as a starting point |

## Workflow
1. **Capture:** BA provides meeting transcripts, notes and documents.
2. **Business view:** problem, value, who benefits, what changes for them, what is out of scope, decisions needed. Plain language, no IDs or technical terms.
3. **Gate 1:** SMEs approve or change the business view.
4. **Detailed requirements:** generated from the approved view. Functional and non-functional requirements, business rules, acceptance criteria, diagrams, traceability.
5. **Prototype:** BA builds it in Claude Code with coaching.
6. **SME feedback:** SMEs try it; the BA records changes, updates requirements and prototype together, and repeats.
7. **Gate 2:** SMEs accept the detailed requirements and prototype (requirements alone if no prototype was built).
8. **Engineering handoff:** engineering requirements, diagrams, prototype, decisions, open questions, and what is faked.

## What we will build
Claude Code first. Microsoft Copilot gets its own setup later.

| Skill | Phase | Does |
|---|---|---|
| ba-project | All | Project folder, phase, artifacts, approvals |
| find-gaps | Pre-initiation onward | Gaps and interview questions from business case, transcripts and diagrams |
| business-view | Initiation | One-pager and epics for SME approval |
| draw-diagrams | All | Mermaid drafts edited by talking; step table for Visio |
| write-requirements | Requirements and design | Detailed requirements and traceability after Gate 1 |
| review-requirements | Requirements and design | Line-by-line checks, then verify and validate |
| coach-prototype | Requirements and design | Prototype and SME change rounds |
| manage-changes | Any, after approval | Impact, priority, change log |
| engineering-handoff | Build | Starting package for engineering |
| close-project | Build to closing | UAT scenarios, readiness, evaluation, lessons |

## Requirements for the toolkit
- Aligned to BABOK v3 ([mapping](skills/ba-project/references/babok.md)).
- Covers pre-initiation through project close.
- Reads full transcripts, not only notes.
- Turns gaps into interview questions, and updates them as transcripts and diagrams are added.
- The business view is a one-pager plus epics. SMEs also review diagrams.
- Detailed requirements follow Gate 1. The BA records who approved and when.
- Every detailed requirement traces to an approved epic.
- The prototype is a starting point for engineering, not production code.
- No names or sensitive personal details in outputs. Prototypes use made-up data.

## Diagrams and Visio
BAs get Mermaid drafts from transcripts and edit them by talking to Claude Code. Many organizations standardize on Visio, so BAs can redraw there when needed, with a step table to help. Producing Visio files directly is a separate, later piece of work.

## Out of scope for now
Copilot setup beyond the early draft; Visio file output; connections to an organization's systems, Jira or Azure DevOps; production code.

## Success measures (proposed)
- Time from transcript to SME-ready business view.
- SME change rounds needed before approval.
- Questions engineering sends back after handoff.

## Constraints
- BAs cannot run Python on their work machines. No skill may depend on installed programming tools.
- BAs run this in Claude Code or Microsoft Copilot.
- Real transcripts may be used where the organization allows it.

## Waiting on
1. Artifacts by phase, and when each is created.
2. Data classifications and which AI tools may receive each. Keep an organization's internal rules out of the public repository.
3. Real interview transcripts for a trial (kept out of this repository).
4. Current requirements templates, and the Visio edition in use.
5. A pilot BA and project.
