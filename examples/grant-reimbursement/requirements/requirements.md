# Grant reimbursement requests: detailed requirements

Status: Draft, not yet approved (Gate 2) | Approved epics: EP-01 to EP-04, Gate 1, Program Manager, 2026-12-27 (`project.md`, approvals log) | Date: 2026-12-27

Gate 1 approved the epics. It did not settle the open questions below or confirm anything marked `(inferred - confirm)`.

**How to read it**
- Sources are cited as file, speaker role and timestamp. `BC` = `business-case.md`, `I1` = `interview-1.vtt`, `I2` = `interview-2.vtt`, all in `sources/`.
- `(inferred - confirm)` marks what no one said. A criterion without the mark follows from the cited source.
- "Not yet defined (Q-nn)" means the behavior is unknown and has not been filled in.
- Priority is "not stated" throughout because no stakeholder has given one.

## Scope
**In:** online submission of requests and receipts, saving drafts, showing request status, returning and resubmitting, approval by the right person.

**Not decided:** showing "paid" (Q-16), handling costs without receipts (Q-07), reading receipts automatically (Q-38).

**Out (proposed, confirm):** changing how finance makes payments.

## Business requirements
| ID | Epic | Requirement | Measure | Source |
|---|---|---|---|---|
| BUS-01 | EP-01, EP-02, EP-03 | The program shall pay community partners faster than it does today. | Not yet defined: no starting figure or target (Q-17, Q-18) | BC |
| BUS-02 | EP-04 | The program shall reduce the staff time spent on status calls. | Not yet defined: no starting figure or target (Q-11, Q-18) | BC; I1, Program Coordinator, 00:01:25 |

## Stakeholder requirements
| ID | Traces to | Role | Need | Source |
|---|---|---|---|---|
| STK-01 | BUS-01, EP-01 | Community partner | As a community partner, I want to send a request and receipts online so that I do not have to email a spreadsheet. | BC |
| STK-02 | BUS-01, EP-01 | Community partner | As a community partner, I want to save a draft and return to it so that I can wait for a receipt without losing my work. | I1, Program Coordinator, 00:05:02 |
| STK-03 | BUS-01, EP-01 | Community partner | As a community partner, I want to claim a real cost that has no receipt so that a legitimate request is not blocked. | I2, Finance Analyst, 00:00:31; Program Manager, 00:00:51 |
| STK-04 | BUS-01, EP-02 | Community partner | As a community partner, I want to know why a request was rejected so that I can fix it. | I2, Finance Analyst, 00:03:40 |
| STK-05 | BUS-01, EP-02 | Community partner | As a community partner, I want to fix a rejected request without starting over so that I do not repeat work. | I2, Finance Analyst, 00:03:40 |
| STK-06 | BUS-01, EP-03 | Program Manager | As the Program Manager, I want to approve requests over the limit so that they are approved before they reach finance. | I1, Program Coordinator, 00:00:42, 00:04:10 |
| STK-07 | EP-03 | Program Manager | As the Program Manager, I want approval kept separate from entry and checking so that no one approves their own work. | I2, Program Manager, 00:02:15 |
| STK-08 | BUS-01, EP-03 | Program Coordinator | As the Program Coordinator, I want to work from what the partner entered so that I do not retype it (inferred - confirm). | BC; I1, Program Coordinator, 00:00:15 |
| STK-09 | BUS-02, EP-04 | Community partner | As a community partner, I want to see where my request is so that I do not have to call. | I1, Program Coordinator, 00:01:25 |
| STK-10 | BUS-01, EP-03 | Program Coordinator | As the Program Coordinator, I want to pass a checked request to finance so that it can be paid. | BC |

STK-01 to STK-05 and STK-09 are what staff said about partners. No partner has been interviewed (Q-21 to Q-23).

## Functional requirements

### FR-01: Send a request online
Requirement: The system shall let a community partner send a reimbursement request with its receipts online.
Traces to: EP-01, STK-01 | Priority: not stated | Source: BC
- Given a partner has entered a request and attached its receipts, when the partner sends it, then program staff can open the request and every attached receipt, and its status is "received".
- Exception: Given a receipt fails to attach, when the partner is still preparing the request, then the partner is told which file failed and what was already entered is kept (inferred - confirm).

Fields, file types and file sizes are not yet defined (Q-26, Q-46).

### FR-02: Save a draft
Requirement: The system shall let a community partner save an unsent request as a draft and return to it later.
Traces to: EP-01, STK-02 | Priority: not stated | Source: I1, Program Coordinator, 00:05:02
- Given a partner has entered part of a request, when the partner saves it and returns later, then the saved entries and attachments are there.
- Exception: Given a save does not succeed, when the partner tries to save, then the partner is told it was not saved (inferred - confirm).

How long drafts are kept and who at the partner organization can open them: not yet defined (Q-43).

### FR-03: Show what is missing before sending
Requirement: The system shall show a community partner which required items are missing before the request is sent (inferred - confirm).
Traces to: EP-01, STK-01 | Priority: not stated | Source: I1, Program Coordinator, 00:00:15; I2, Program Manager, 00:00:08
- Given a draft lacks a required item, when the partner reviews it before sending, then each missing item is named (inferred - confirm).
- Exception: Given a cost has no receipt for a legitimate reason, when the partner reviews the request, then the outcome follows FR-04.

Whether a missing item blocks sending is **disputed and unresolved** (Q-07). The list of required items is not yet defined (Q-46).

### FR-04: Claim a cost that has no receipt
Requirement: The system shall let a community partner claim a cost that has no receipt.
Traces to: EP-01, STK-03 | Priority: not stated | Source: I2, Finance Analyst, 00:00:31; Program Manager, 00:00:51
- Given a partner has a cost with no receipt, such as mileage, when the partner sends the request, then the missing receipt alone does not stop it from being sent.
- Exception: Not yet defined (Q-07, Q-15): which costs qualify, what the partner must give instead, and what happens when a claim does not qualify.

**Not ready to build.**

### FR-05: Ask the partner for missing items
Requirement: The system shall let program staff send a request back to the partner with a statement of what is missing (inferred - confirm).
Traces to: EP-01, EP-02, STK-05 | Priority: not stated | Source: I1, Program Coordinator, 00:00:15
- Given a received request is incomplete, when the Program Coordinator sends it back and states what is missing, then the partner can see that statement and add the items to the same request (inferred - confirm).
- Exception: Given the partner never sends the missing items, when time passes, then the outcome is not yet defined (Q-08).

Today this is done by email. How the partner is told of a return is not yet defined (Q-34).

### FR-06: Show why a request was rejected
Requirement: The system shall show the community partner the reason a request was rejected.
Traces to: EP-02, STK-04 | Priority: not stated | Source: I2, Finance Analyst, 00:03:40
- Given a request has been rejected, when the partner opens it, then the reason is shown.
- Exception: Given a staff member tries to reject a request without a reason, when they submit the rejection, then it is not accepted (inferred - confirm).

Who may reject, at which steps, and whether "rejected" differs from "sent back as incomplete": not yet defined (Q-06, Q-08, Q-14).

### FR-07: Correct and resend a rejected request
Requirement: The system shall let a community partner correct a rejected request and send it again without re-entering what is unchanged.
Traces to: EP-02, STK-05 | Priority: not stated | Source: I2, Finance Analyst, 00:03:40
- Given a rejected request, when the partner opens it to correct it, then the earlier entries and receipts are already there, and the corrected request can be sent.
- Exception: Given a rejection that cannot be corrected, when the partner opens the request, then the outcome is not yet defined (Q-08).

Whether a corrected request is checked and approved again is not yet defined (Q-44).

### FR-08: Require Program Manager approval over the limit
Requirement: The system shall require Program Manager approval before a request over $2,500 goes to finance (RULE-01).
Traces to: EP-03, STK-06 | Priority: not stated | Source: I1, Program Coordinator, 00:00:42, 00:04:10
- Given a request totals more than $2,500, when it passes the completeness check, then it goes to the Program Manager and not to finance until approved.
- Given a request totals exactly $2,500, when it passes the completeness check, then this approval is not required, reading "over" literally (inferred - confirm).
- Exception: Given the Program Manager does not approve, when that decision is recorded, then the request does not go to finance. What happens to it next is not yet defined (Q-06).

The path for requests of $2,500 or less is not yet defined (Q-01). Cover for an absent approver is not yet defined (Q-04).

### FR-09: Block approval by whoever entered or checked
Requirement: The system shall prevent a person who entered or checked a request from approving it (RULE-02).
Traces to: EP-03, STK-07 | Priority: not stated | Source: I2, Program Manager, 00:02:15
- Given a user did not enter or check a request and is authorized to approve it, when they approve it, then the approval is recorded.
- Exception: Given a user entered or checked a request, when they try to approve it, then the approval is refused and the request stays unapproved.
- Exception: Given no eligible approver is available, when a request needs approval, then the outcome is not yet defined (Q-04).

What counts as "entered" once partners enter their own requests is not yet defined (Q-41).

### FR-10: Use the partner's entries without retyping
Requirement: The system shall make what the partner entered available to program staff for checking and approval without retyping (inferred - confirm).
Traces to: EP-03, STK-08 | Priority: not stated | Source: BC; I1, Program Coordinator, 00:00:15
- Given a partner has sent a request, when the Program Coordinator opens it, then the entered amounts and receipts are shown together (inferred - confirm).
- Exception: Given an entered amount does not match its receipt, when the Program Coordinator checks the request, then they can send it back under FR-05 (inferred - confirm).

### FR-11: Show request status
Requirement: The system shall show a community partner whether each of their requests is received, in review or sent to finance.
Traces to: EP-04, STK-09 | Priority: not stated | Source: I1, Program Coordinator, 00:01:25
- Given a partner has sent a request, when the partner opens it, then its current status is shown.
- Given a request is passed to finance, when the partner next opens it, then the status is "sent to finance".
- Exception: Given a request has been sent back or rejected, when the partner opens it, then it is not shown as "in review" (inferred - confirm). Status names for these cases are not yet defined (Q-08).

What moves a request from "received" to "in review" is not yet defined (Q-47). How it reaches finance is covered by FR-14.

### FR-12: Show "paid" (depends on Q-16)
Requirement: The system shall show a community partner when a request has been paid.
Traces to: EP-04, STK-09 | Priority: not stated | Source: I1, Program Coordinator, 00:01:25; I2, Finance Analyst, 00:01:30
- Given payment of a request has been recorded, when the partner opens it, then the status is "paid".
- Exception: Given no payment has been recorded, when the partner opens a request sent to finance, then it stays "sent to finance" (inferred - confirm).

**Not ready to build.** Finance cannot promise anything automatic. Marking by hand and a weekly file were raised only as possibilities.

### FR-13: Record the completeness check
Requirement: The system shall record who completed the completeness check on each request (inferred - confirm).
Traces to: EP-03, STK-07 | Priority: not stated | Source: I1, Program Coordinator, 00:00:15; I2, Program Manager, 00:02:15
- Given the Program Coordinator has found a request complete, when they record the check, then the request shows who checked it, and FR-09 applies to that person (inferred - confirm).
- Exception: Given a request has no recorded check, when someone tries to approve it or pass it to finance, then this is refused (inferred - confirm).

What the check covers beyond receipts being present is not yet defined (Q-05, Q-46).

### FR-14: Pass a request to finance
Requirement: The system shall let program staff pass a checked request to finance.
Traces to: EP-03, STK-10 | Priority: not stated | Source: BC
- Given a checked request that has any approval it needs, when program staff pass it to finance, then its status is "sent to finance" (inferred - confirm).
- Exception: Given a request over $2,500 without Program Manager approval, when someone tries to pass it to finance, then this is refused (RULE-01).

How finance receives the request and what it needs are not yet defined (Q-50). Finance's payment process is proposed as out of scope.

## Non-functional requirements
| ID | Traces to | Requirement | How tested | Source |
|---|---|---|---|---|
| NFR-01 | EP-01, EP-02, EP-04 | Community partners shall be able to complete every partner task (FR-01 to FR-07, FR-11, FR-12) on a phone. | Run each task on the phones to be supported; which ones is not yet defined (Q-35) | I2, Program Manager, 00:03:00 |
| NFR-02 | All epics | Partners and staff who use screen readers shall be able to complete their tasks with one. Extending this to program staff is (inferred - confirm). | Run each task with a screen reader; the standard and tools are not yet defined (Q-36) | I2, Program Manager, 00:03:00 |
| NFR-03 | All epics | The system shall keep requests and receipts retrievable for the required retention period (RULE-03). Record keeping is handled here and is not an epic (Program Manager, 2026-12-27). | Retrieve a request and its receipts after it has ended (inferred - confirm). The period itself cannot be tested until confirmed (Q-28). | I1, Program Coordinator, 00:05:40; Gate 1 decision |
| NFR-04 | EP-01, EP-04 | The system shall let a partner organization see only its own requests (inferred - confirm). | Sign in as one organization and try to open another's request; access is refused | None; needs confirming (Q-29, Q-32) |

No volume, response time or availability figures have been discussed (Q-24, Q-48).

## Transition requirements
No source discusses the changeover. All of these are (inferred - confirm).

| ID | Traces to | Requirement | Source |
|---|---|---|---|
| TR-01 | EP-01, EP-04 | Each request already in progress at changeover shall have an agreed way to be finished, with none lost (inferred - confirm). | Q-33 |
| TR-02 | All epics | Existing tracker records and receipts shall remain retrievable for the required retention period (inferred - confirm). Whether they move to the new system is open. | I1, Program Coordinator, 00:05:40; Q-28, Q-33 |
| TR-03 | All epics | Community partners and program staff shall be given instructions for their tasks before they start using the system (inferred - confirm). | Q-40 |
| TR-04 | EP-01 | The program shall decide, before launch, whether emailed requests are still accepted and until when (inferred - confirm). | Q-45 |

## Business rules
| ID | Rule | Source |
|---|---|---|
| RULE-01 | A request over $2,500 needs Program Manager approval before finance. Stated as $5,000, then corrected ("changed in July"). Only one person has said it (Q-02). | I1, Program Coordinator, 00:00:42, 00:04:10 |
| RULE-02 | A person who entered or checked a request never approves it. | I2, Program Manager, 00:02:15 |
| RULE-03 | Requests and receipts are kept for a set period. "Six years?" is **unconfirmed** and is not adopted here (Q-27, Q-28). | I1, Program Coordinator, 00:05:40 |

## Design ideas (not requirements)
- Read receipts automatically. Raised as "just a thought" (I1, Program Coordinator, 00:03:15).
- Record "paid" by hand or from a weekly file from finance (I2, Finance Analyst, 00:01:30).
- Stop a request from being sent without receipts (I2, Program Manager, 00:00:08). Disputed, because some costs have no receipt.

## Proposed scope additions
For the business to decide. Not part of the requirements above.
- Automatic reading of receipts (Q-38).

## Assumptions
All need confirming.
- Partners will be able and willing to send requests online (inferred - confirm).
- Finance keeps paying from AFRS (inferred - confirm).
- The version of the epics the Program Manager approved matches `business-view/epics.md` apart from EP-05 (inferred - confirm, Q-49).

## Open questions
Full list with sources: `analysis/gaps-and-questions.md`. These affect the requirements most.

| Q | Question | Ask (role) | Blocks |
|---|---|---|---|
| Q-01 | What happens to a request of $2,500 or less? | Program Manager | FR-08, FR-09 |
| Q-02 | Is $2,500 the current limit, and where is it written? | Program Manager | FR-08, RULE-01 |
| Q-04 | Who covers checking and approval during absences? | Program Manager | FR-08, FR-09 |
| Q-06 | What happens when a request is not approved? | Program Manager | FR-06, FR-08 |
| Q-07 | How is a cost with no receipt handled? | Program Manager | FR-03, FR-04 |
| Q-08 | In what ways can a request end, other than being paid? | Program Coordinator | FR-05, FR-07, FR-11 |
| Q-13 | What happens after a request reaches finance? | Finance Analyst | FR-11, FR-12 |
| Q-16 | How would the program learn that a request has been paid? | Finance Analyst | FR-12 |
| Q-17, Q-18 | How long does payment take now, and what result counts as success? | Program Director | BUS-01, BUS-02 |
| Q-28 | What are the retention rules? | Records retention contact | NFR-03, TR-02, RULE-03 |
| Q-36 | Which accessibility standard applies? | Program Director | NFR-02 |
| Q-41 | What counts as "entering" a request once partners enter their own? | Program Manager | FR-09 |
| Q-46 | What must a request contain to be complete? | Program Coordinator | FR-01, FR-03, FR-13 |
| Q-49 | Which version of the epics was reviewed, and what did EP-05 contain? | BA, with Program Manager | Gate 1 record, NFR-03 |
| Q-50 | How does a request get to finance today, and what does finance need with it? | Program Coordinator | FR-14 |
| Q-51 | Besides requests and receipts, what must be kept, such as approval and rejection decisions? | Records retention contact | NFR-03 |
