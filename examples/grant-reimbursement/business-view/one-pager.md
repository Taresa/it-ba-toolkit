# Grant reimbursement requests: for your review

**Draft, 2026-12-27.** Please tell us whether we understood you and whether this is worth doing. Sponsor: Program Director.

## The problem today
- Partners email spreadsheets and receipts to a shared inbox. Staff check them and retype totals into a tracker.
- When something is missing, the back and forth can take weeks.
- Partners call most days to ask about their request.

<sub>Business case; interview 1, Program Coordinator, 00:00:15, 00:01:25</sub>

## What will be better
- **Partners:** send requests online, save and come back, see where a request stands, and fix a rejected one without starting over. The aim is faster payment.
- **Program staff:** less time on status calls, and less retyping (inferred - confirm).

<sub>Business case; interview 1, 00:01:25, 00:05:02; interview 2, Finance Analyst, 00:03:40</sub>

## How we will know
Leadership wants **partners paid faster** and **less staff time on status calls**. We do not yet have today's figures or targets. **How long does payment take now, how much time do calls take, and what change would count as success?**

## What is in and what is out
| In | Not decided | Out (proposed, please confirm) |
|---|---|---|
| Submitting requests and receipts online | Showing "paid" | Changing how finance makes payments |
| Saving a draft | Handling costs with no receipt | |
| Seeing status | Reading receipts automatically (an idea only) | |
| Returning, fixing and resubmitting | | |
| Approval by the right person | | |

## Main risks
- Requiring a receipt for everything would block real costs such as mileage.
- "Paid" may be late or missing if it depends on someone marking it by hand or on a weekly file.
- Keeping entry, checking and approval separate may be hard with few people available.
- Partners are small organizations. If it does not work on phones and with screen readers, some cannot use it.
- We have not yet heard from partners.

<sub>Interview 1, 00:02:02; interview 2, 00:00:31, 00:01:30, 00:02:15, 00:03:00</sub>

## Decisions we need from you
1. How should costs with no receipt be handled?
2. Is **$2,500** the current limit for Program Manager approval? We first heard $5,000, then that it changed in July.
3. Who approves requests of $2,500 or less?
4. Should partners see "paid"? If so, would finance mark it by hand, send a weekly file, or do something else?
5. Is automatic reading of receipts part of this project?
6. How will we measure success?

## The work, in four parts
| Epic | Outcome |
|---|---|
| EP-01 | Partners send complete requests |
| EP-02 | Problems are fixed without starting over |
| EP-03 | The right people check and approve |
| EP-04 | Partners can see where their request is |

Details and your sign-off are in [epics.md](epics.md).

---

## How it works today
```mermaid
flowchart TD
  subgraph P["Community partner"]
    A["Email request spreadsheet and receipts"]
    M["Send what is missing (please confirm)"]
    S["Call to ask where the payment is"]
  end
  subgraph C["Program Coordinator"]
    B["Check that receipts are there"]
    T["Type totals into tracker"]
    D{"Anything missing?"}
    E["Email partner back"]
    L{"Over $2,500?"}
  end
  subgraph G["Program Manager"]
    H["Approve request"]
  end
  subgraph F["Finance"]
    I["Pay from AFRS"]
  end

  A --> B --> T --> D
  D -- "Yes" --> E --> M --> B
  D -- "No" --> L
  L -- "Yes" --> H --> I
  L -- "No (please confirm)" --> I
  S -. "status question" .-> C
```

**In words:** The partner emails the request. The Program Coordinator checks receipts, types totals into the tracker and emails back if anything is missing. Requests over $2,500 go to the Program Manager, then to finance, which pays. Partners call to ask about status.

**Not shown because we do not know yet:** what happens when a request is not approved, and what finance does before paying.
