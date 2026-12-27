---
name: write-requirements
description: Generate detailed requirements with acceptance criteria and traceability from approved epics and transcripts, for the BA to build engineering requirements and a prototype. Use when a BA asks for requirements, user stories, acceptance criteria, a BRD, or detail for an epic.
---

# Write detailed requirements

Follow [data rules](../ba-project/references/data-rules.md) and the [project layout](../ba-project/references/project-layout.md).

## Check Gate 1
Look in `project.md` for business approval of the epics. If it is not there, **stop before writing any requirements**. Say that the epics are not approved, point to `business-view`, and ask whether to wait or to write an unapproved draft. Asking for requirements is not by itself a choice to skip approval. Only if the BA says to proceed without approval, write it and mark it **UNAPPROVED DRAFT** at the top.

## Steps
1. Read the approved epics, the business case, every transcript in full and the diagrams. Use the latest position where something changed. Treat unagreed suggestions and disagreements as open questions.
2. Write `requirements/requirements.md` using [template.md](template.md), or the team's template if given.
3. Write `requirements/traceability.md`: Epic | Business requirement | Stakeholder requirement | Solution or transition requirement | Source.
4. Add gaps to `analysis/gaps-and-questions.md`.
5. Recommend `review-requirements`.

## Rules
- Never invent a requirement, rule, number or deadline. A gap is an open question; an inference is marked `(inferred - confirm)`. Invented detail gets built.
- One requirement per statement: "The system shall ..." or "As a <role>, I want <action> so that <benefit>."
- Every requirement traces to an epic. Put anything that does not under "Proposed scope additions" for the business to decide.
- Every functional requirement has Given / When / Then acceptance criteria, including a failure or exception case. If the behavior is unknown, ask.
- Replace vague words with something testable, or ask.
- Say what is needed, not how to build it. Keep design ideas in their own section.
- Include transition requirements: migration, training, running old and new side by side.
