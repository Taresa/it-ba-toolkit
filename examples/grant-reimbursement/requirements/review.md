# Requirements review

Date: 2026-12-27 | Reviewed: `requirements/requirements.md` and `traceability.md`, checked against the business case, both interview transcripts, the epics and `project.md`

## Verdict: not ready for Gate 2 or for development

The draft is faithful to the sources: I found nothing stated as fact that the transcripts contradict, and inferences and unknowns are mostly marked. It is not ready because how a request moves from sent to finance is largely undefined, and some actions it depends on have no requirement at all.

EP-01 drafts (FR-02) is the closest to ready. It still needs access and retention answers (Q-43).

## Problems

| ID | Severity | Problem | Why it matters | Suggested fix or question |
|---|---|---|---|---|
| R-01 | Blocker | No requirement lets anyone approve, decline or reject a request. FR-06 shows a reason, FR-08 and FR-09 restrict approval, but the actions themselves are missing. | Dev would guess who can do what, at which step, and what gets recorded. | Add requirements for the Program Manager's decision and for rejection, including who, when, reason and record (Q-06, Q-14). |
| R-02 | Blocker | The request lifecycle is undefined. "Sent back" (FR-05) and "rejected" (FR-06, FR-07) may or may not be the same, nothing says what starts "in review", and there are no names for other statuses. | FR-05, FR-07 and FR-11 could be built in incompatible ways. | Agree a state list with each transition and who triggers it (Q-08, Q-14, Q-47). A state diagram would help. |
| R-03 | Blocker | The path for $2,500 or less is unknown, so "any approval it needs" in FR-14 cannot be tested. | This may be most requests (no volumes yet). If the checker forwards them with no approval, confirm that this is acceptable under RULE-02. | Q-01, Q-24. |
| R-04 | Blocker | Nothing says whether a corrected or changed request is checked and approved again. No requirement covers a partner editing or withdrawing a sent request. | An amount could rise above $2,500 after the check or approval and still reach finance. | Q-42, Q-44. Proposed: any change to amounts or receipts clears the check and approval (confirm). |
| R-05 | Blocker | What a request must contain is not defined: fields, attachments, file types, sizes. | FR-01, FR-03, FR-10 and FR-13 cannot be designed or tested. | Get the current spreadsheet and tracker columns (Q-26, Q-46). |
| R-06 | Blocker | No-receipt costs are unresolved (FR-04), and it is disputed whether missing items block sending (FR-03). | It decides what "complete" means for EP-01, which the Program Manager links to most delay. | Decide which costs qualify, what replaces the receipt and what blocks sending (Q-07, Q-15). |
| R-07 | Blocker | No requirement covers sign-in, partner accounts, staff roles or permissions. NFR-04 and "authorized to approve" (FR-09) assume them. | RULE-01, RULE-02 and partner privacy cannot be enforced without knowing who the user is. | Add access requirements and ask who may send for a partner organization (Q-29). |
| R-08 | Blocker | FR-09 applies to whoever "entered" a request, but that is undefined and only the checker is recorded (FR-13). | Half of RULE-02 cannot be enforced or tested, for example when staff key in an emailed request. | Define "entered" (Q-41, Q-45) and record it. |
| R-09 | Blocker | The handoff to finance has no content or method (FR-14). | "Sent to finance" could mean a status change only, an email or a file. | Q-50, Q-13. |
| R-10 | Fix | "Paid" is in approved EP-04, but scope and the one-pager call it "Not decided". | The business may believe it approved something that will not be delivered. | Ask the Program Manager to confirm whether EP-04 stands without "paid" (Q-16). Keep FR-12 out of the build until then. |
| R-11 | Fix | Cover for absence is undefined (FR-08, FR-09). | With separation of duties and few people, requests could stall with no one eligible to act. | Q-03, Q-04. |
| R-12 | Fix | No requirement for telling partners or staff that something needs action. | A returned request or one awaiting approval could sit unnoticed, working against BUS-01. | Q-34. Add notification requirements or record that there are none. |
| R-13 | Fix | BUS-01 and BUS-02 have no baseline or target. | Nobody can say whether the project succeeded. | Q-11, Q-17, Q-18. Start collecting today's figures now. |
| R-14 | Fix | NFR-01 to NFR-03 cannot yet be passed or failed: phones, accessibility standard and retention period are unnamed. | Testers have no pass mark, and accessibility is costly to add late. | Q-28, Q-35, Q-36. |
| R-15 | Fix | Not covered: reporting, security of uploaded files and personal data, duplicate claims, volumes, availability. | Each can change the design. | Q-24, Q-30, Q-32, Q-37, Q-48. Add a requirement or record "not needed". |
| R-16 | Fix | NFR-01 calls FR-01 to FR-07 "partner tasks", but FR-05 is a staff action. | Testers would disagree on whether staff screens must work on phones. | List the partner actions, including adding missing items under FR-05. |
| R-17 | Fix | Only the Program Manager's Gate 1 approval is recorded, though the Program Coordinator and Finance Analyst were also proposed as approvers. The reviewed epics version is unconfirmed. | Later disagreement could reopen scope. | Confirm the approver list and version (Q-19, Q-49). |

## Traceability
Every approved epic has at least one requirement, and every FR has an ID, source and epic. Gaps:
- NFR-04 has no source or business requirement. Confirm it with R-07.
- FR-09 and FR-13 trace to no business requirement (control rule). Either accept that or add a business requirement for separation of duties.
- FR-03 traces to STK-01, which is about sending online, not about seeing what is missing. Add a stakeholder need or reword STK-01.

## Questions for the business team
1. **Program Manager:** What happens at $2,500 or less, and at exactly $2,500? Is $2,500 written down? (Q-01, Q-02)
2. **Program Manager:** Who can send back, reject or decline, and what happens next? (Q-06, Q-08)
3. **Program Manager:** Does a changed request get checked and approved again? (Q-42, Q-44)
4. **Program Manager:** How are costs without receipts handled, and does anything block sending? (Q-07)
5. **Program Manager:** What counts as "entering", and who covers absences? (Q-41, Q-04)
6. **Program Manager:** Is EP-04 acceptable without "paid"? (Q-16)
7. **Program Coordinator:** What must a request contain, and how does it reach finance? (Q-46, Q-50)
8. **Finance Analyst:** Which costs have no receipt, when do you return a request, and how could payment be reported? (Q-15, Q-14, Q-16)
9. **Program Director:** What are the baseline, target and accessibility standard? (Q-17, Q-18, Q-36)
10. **Community partners:** How do you prepare requests, and how do you want to hear about changes? (Q-21, Q-34)

## Questions for the dev team
1. How could partner organizations sign in, and who would manage their accounts?
2. Can the system connect to AFRS, or only exchange files or manual updates?
3. What limits and security checks apply to uploaded files?
4. Which accessibility standard and phone browsers can you support and test?
5. Can records be kept, retrieved and deleted to a retention period, and can old tracker records be moved?
