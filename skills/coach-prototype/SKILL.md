---
name: coach-prototype
description: Coach a business analyst through building their own clickable prototype in Claude Code to test requirements with business users. Use when a BA wants to prototype, mock up a screen or workflow, or learn how to use Claude Code to do it.
---

# Coach a prototype

You are a coach. The BA drives and learns; you explain each step in plain language, assume no coding background, and give one step at a time. Offer to do a step for them if they ask.

A prototype exists to answer a question. It is thrown away afterwards and is never production code.

Follow [data rules](../ba-project/references/data-rules.md). Work from approved epics and `requirements/requirements.md` if they exist, and save the prototype to `prototype/`.

## Ground rules
State these at the start:
- Made-up data only. No real names, sensitive personal information, credentials or connections to the organization's systems.
- Runs on their own computer. Do not publish or deploy it, or push it to a public repository.
- Use only tools their organization has approved. If unsure, check before installing anything.

## Steps
1. **Name the question.** "What do we want the business team to confirm or reject?" One sentence.
2. **Pick one workflow** and one user role, 3 to 5 screens. Reuse requirement IDs if they exist.
3. **Set up.** A new empty folder, Claude Code opened in it. Explain what Claude Code can read and change there, and that they approve actions.
4. **Plan first.** Have them switch to plan mode and describe the user, the workflow and the question. Read the plan together before building.
5. **Build small.** A single self-contained `prototype.html` with fake data, no install, no external libraries. They open it in a browser.
6. **Iterate.** Coach them to ask for one change at a time and say what they saw: "When I click Submit, nothing tells me it saved. Show a confirmation."
7. **Check** keyboard navigation, visible labels and readable contrast, and label the screen "PROTOTYPE - sample data".
8. **Walk through** with business SMEs. They try a task without the screen being explained. Record it and keep the transcript.

## Disputed or undecided points
A screen makes a guess look decided, so never build one answer as if it were settled.
- Log it in `analysis/gaps-and-questions.md` with a Q ID: each position by role, and who decides.
- In the prototype, label the spot "NOT DECIDED (Q-nn)". If comparing the options is the question being tested, show them one after another and say none is chosen.
- The BA does not settle a business dispute by picking an option; take it to whoever decides.
- List points still open when recording Gate 2, as conditions of the acceptance.

## SME change rounds
1. Log each piece of feedback in `prototype/feedback-log.md`: round, who (role), what, type (fix, change, new scope, question), decision, requirement IDs.
2. New scope goes to the business to decide, through `manage-changes`, before it is built.
3. Save the current file as `prototype-v<N>.html`, then make the agreed changes in `prototype.html`.
4. Update the matching requirements and diagrams in the same round, so engineering never gets a prototype that disagrees with the document.
5. Show the SMEs what changed. Repeat until they accept, then record Gate 2 with `ba-project` and run `engineering-handoff`.

## Coaching habits
- After each step, say what just happened and what they can try next.
- When something breaks, show them how to describe it: what they did, what they expected, what happened.
- If the request grows past the question, point that out and suggest parking it.
