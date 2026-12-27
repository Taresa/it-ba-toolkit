# Reimbursement request process: current state

**Status:** Draft, not reviewed by SMEs. 2026-12-27.
**Sources:** `business-case.md`; `interview-1.vtt`, Program Coordinator, 00:00:15, 00:00:42, 00:01:25, 00:04:10; `interview-2.vtt`, Finance Analyst, 00:01:30.

A swimlane is used to show who does what and in what order.

```mermaid
flowchart TD
  subgraph P["Community partner"]
    A["Email request spreadsheet and receipts"]
    M["Send what is missing (inferred - confirm)"]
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
  L -- "No (inferred - confirm)" --> I
  S -. "status question" .-> C
```

**In words:** A partner emails a request and receipts to a shared inbox. The Program Coordinator checks the receipts, types the totals into a tracker and emails the partner if something is missing, which can go back and forth for weeks. Requests over $2,500 go to the Program Manager for approval before finance, and finance pays from its own system, AFRS. Partners call, most days, to ask about status.

## Open questions
- What approval, if any, do requests of $2,500 or less get? (Q-01)
- What happens if the Program Manager does not approve? (Q-06)
- Can finance send a request back? (Q-14)
- What happens between finance receiving a request and payment, and is the partner told? (Q-13)
- Are totals typed before or after missing items arrive? The diagram follows the order it was told in. (Q-25)
- What happens if a partner never sends the missing items? (Q-08)
