---
name: draw-diagrams
description: Create process flows, swimlanes, context diagrams, sequence diagrams, data models and state diagrams from a description, notes or requirements. Use when a BA asks for a diagram, flowchart, process map, current state or future state, or wants to show how something works.
---

# Draw diagrams

## Pick the diagram
| The question | Diagram | Mermaid type |
|---|---|---|
| Who does what, in what order? | Swimlane process | `flowchart` with one `subgraph` per role |
| What connects to our system? | Context | `flowchart` |
| What happens between systems over time? | Sequence | `sequenceDiagram` |
| What information do we keep and how is it related? | Data model | `erDiagram` |
| What statuses can a record have? | State | `stateDiagram-v2` |

If the BA did not name one, pick it and say why in a sentence.

## Rules
- The source may be a raw meeting transcript. Read all of it, use the latest version of any step that was corrected, and list disagreements as questions.
- Draw only what the source says. List gaps (a decision with one branch, a step with no owner, a dead end) as questions under the diagram.
- Label current state or future state. Never mix them in one diagram.
- One diagram answers one question. Split anything over about 15 nodes.
- Use business terms in business-facing diagrams; system names in dev-facing ones.
- Label every decision branch. Do not rely on color to carry meaning.
- Quote labels that contain punctuation: `A["Review (manual)"]`.
- Give a two or three sentence text description below each diagram, for accessibility and for readers who cannot render it.

## Delivering
Return a fenced `mermaid` block. It renders in GitHub and many Markdown tools. For Word or Visio users, tell them to paste it into a Mermaid editor approved by their organization and export an image. Mermaid has no true BPMN; if BPMN is required, say so and give a numbered step list with roles and gateways to build in their BPMN tool.

## In a project
Follow [data rules](../ba-project/references/data-rules.md). Save each diagram as `diagrams/<name>-<current|future>.md` with its status, sources, the diagram, the text description and open questions.

## Editing by talking
The BA will ask for changes in plain language ("add a rejection path after review"). Edit the saved file, say what changed in one or two sentences, and keep the rest stable so they can compare. A change the BA requests that no source supports is recorded as `(per BA)`.

After a new or changed diagram, list the questions it raises (missing owner, exception, start or end) and offer `find-gaps`.

## For Visio
Most BAs share diagrams in Visio. When asked, give a step table they can redraw from or load into Visio's Data Visualizer: `Process Step ID | Process Step Description | Next Step ID | Connector Label | Shape Type | Function`. `Function` is the swimlane; list multiple next steps with commas. Save as `.csv`. The table and the Mermaid diagram must have the same steps; if you find a missing step while making the table, fix both and say so. Do not state which Visio license is needed. Say this import is untested on their edition and to check the result.
