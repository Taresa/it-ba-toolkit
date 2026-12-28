# it-ba-toolkit

An assistant for business analysts who work in IT departments, from pre-initiation to project close, aligned to BABOK v3.

It helps a BA work between the business teams who need something and the engineering team who builds it. This is an early draft.

You need Claude Code. The skills do not need Python. Installing from GitHub may need Git on your machine.

## Install (Claude Code)
```
/plugin marketplace add Taresa/it-ba-toolkit
/plugin install it-ba-toolkit@it-ba-toolkit
```
Open Claude Code in a folder for your project, put transcripts and documents in `sources/`, and say what you need.

## Skills
| Skill | Ask for it like this |
|---|---|
| `ba-project` | "Start a new project", "What do I do next?" |
| `find-gaps` | "What do I still need to ask?" |
| `business-view` | "Make the one-pager and epics for the SMEs" |
| `draw-diagrams` | "Draw the current process", "Add a rejection path" |
| `write-requirements` | "Write the detailed requirements" |
| `review-requirements` | "Review the requirements" |
| `coach-prototype` | "Help me build a prototype" |
| `manage-changes` | "Finance wants a new field. What does it affect?" |
| `engineering-handoff` | "Package this for engineering" |
| `close-project` | "Write UAT scenarios", "Close the project" |

A typical run: transcripts, then gaps and interview questions, then the business view (SMEs approve), then detailed requirements, prototype and SME changes (SMEs accept), then engineering handoff, build support and closure.

## Rules
- Use only AI tools your organization has approved. People review everything before it is shared.
- No names or sensitive personal details in outputs. Prototypes use made-up data.
- Keep real project files out of this repository.
- The artifact list and data classifications in `skills/ba-project/references/` are placeholders.

## Microsoft Copilot
A separate setup is planned. [copilot/agent-instructions.md](copilot/agent-instructions.md) is an early draft covering requirements, review and diagrams only.

`examples/` holds a made-up project for testing.
