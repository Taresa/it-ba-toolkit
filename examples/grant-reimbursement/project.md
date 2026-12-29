# Project: Grant reimbursement requests

**Phase:** Initiation (proposed, BA to confirm)
**Set up:** 2026-12-27
**Sponsor:** Program Director (`sources/business-case.md`)

## Problem
Community partners email reimbursement requests as spreadsheets with receipts. Program staff retype them into a tracking spreadsheet and forward them to finance. Partners call to ask where their payment is. Leadership wants partners paid faster and less staff time spent on status calls. An online way to submit and track requests has been asked for.

## So far
- Business case received
- Interview 1: Program Coordinator
- Interview 2: Program Manager and Finance Analyst

## Stakeholders (proposed, BA to confirm)
| Role | Interest | Influence | How to engage | Interviewed |
|---|---|---|---|---|
| Program Director | Sponsor; faster payment, less time on calls | High | Measures, scope, decisions | No |
| Program Manager | Approvals, process rules | High | Interviews; SME review | Yes |
| Program Coordinator | Runs the inbox and tracker | Medium (knows the daily work best) | Interviews; walkthroughs; SME review | Yes |
| Finance Analyst | Payment, finance system | High for payment status | Interviews; SME review | Yes |
| Community partners | Submit requests and wait for payment | Low on decisions, high on adoption | Interview a few, including phone and screen reader users | No |
| Records retention contact (role unclear in audio) | How long records are kept | Medium | One question | No |
| IT, security, accessibility (inferred - confirm) | Sign-in, data protection, access | Medium | Before detailed requirements | No |

## Approach (proposed, BA to confirm)
Mixed: agree epics and business rules up front, then write and test detailed requirements one epic at a time with a prototype. The reason is that approval and payment rules need to be settled early, while the partner experience is better learned by trying it.

## Approvers
- Gate 1 (business view and epics): business SMEs. Proposed: Program Manager, Program Coordinator, Finance Analyst. Program Director's role in this gate is open (Q-19).
- Gate 2 (detailed requirements and prototype): business SMEs.

## Where things are
| Artifact | File | State |
|---|---|---|
| Gaps, questions, interview guide | `analysis/gaps-and-questions.md` | Draft |
| One-pager | `business-view/one-pager.md` | Draft, not reviewed |
| Epics | `business-view/epics.md` | Approved (Gate 1, Program Manager, 2026-12-27) |
| Current-state process | `diagrams/reimbursement-process-current.md` | Draft, not reviewed |
| Detailed requirements | `requirements/requirements.md` | Draft, not reviewed (Gate 2 pending) |
| Traceability | `requirements/traceability.md` | Draft, not reviewed |
| Context diagram | `diagrams/` | Not started (due in Initiation) |
| Future-state process | `diagrams/` | Not started |

## Approvals log
| Date | What | Role | File | Conditions |
|---|---|---|---|---|
| 2026-12-27 | Gate 1: epics EP-01 to EP-04 approved (reported by the BA) | Program Manager | `business-view/epics.md` | None stated. No approval recorded from the Program Coordinator or Finance Analyst, who were also proposed as approvers. |
| 2026-12-27 | EP-05 removed as its own epic; record keeping becomes a non-functional requirement (NFR-03) | Program Manager | `requirements/requirements.md` | EP-05 is not in the project's copy of the epics; confirm which version was reviewed (Q-49). |
