# Handoff: it-ba-toolkit

Last updated: 2026-12-29

## Start on another computer
1. `git clone https://github.com/Taresa/it-ba-toolkit`
2. Set your commit email to your GitHub no-reply address so contributions count: `git config user.email "<your no-reply address>"`
3. Open Claude Code in the folder and say "read HANDOFF.md".
4. To try the skills from the local copy, start Claude Code with `claude --plugin-dir <path to the clone>` from a separate project folder. Files cannot be written inside the plugin's own folder.

Saved assistant memory and personal instructions stay on the old computer. Copy your global `CLAUDE.md` and `AGENTS.md` across if you want the same working rules.

## Where it stands
- Claude Code plugin with ten skills for business analysts in IT departments, pre-initiation to project close, aligned to BABOK v3.
- Published at https://github.com/Taresa/it-ba-toolkit. On the first computer the folder is still named `ba-toolkit`.
- Microsoft Copilot: early draft only, in `copilot/agent-instructions.md`.
- Product decisions are in `PRODUCT.md`; test data and sample output are in `examples/`.

## Rules to keep
- Keep it generic: no employer, agency or state names.
- BAs cannot run Python, so no skill may depend on scripts.
- Ask before pushing; the repository is public.

## Tested
On made-up transcripts: project setup, gap finding, business view, diagrams, requirements, the approval gate and review (including the new line-by-line checks).

## Not tested
- `coach-prototype`, `manage-changes`, `engineering-handoff`, `close-project` when loaded as a plugin or used by a real BA. Their instructions were walked through on 2026-12-29 with simulated replies (findings below)
- The shorter one-pager and the revised Visio table
- Importing the table into Visio
- Installing the plugin from GitHub on a BA's machine
- The Copilot instructions

The sample one-pager in `examples/` predates the length fix.

## Walkthrough findings (2026-12-29)
- Gate 2 means "requirements approved" in some places and "prototype accepted" in others.
- `engineering-handoff` does not mention the requirements review verdict.
- `coach-prototype` has no rule for disputed or undecided points.
- `manage-changes` impact list omits the handoff and one-pager, and does not add new questions to the gaps list.
- `close-project` names no file for UAT scenarios or readiness.

## Questions to answer
1. Can BAs get Claude Code, install Git and add plugins from public GitHub?
2. Answered 2026-12-29: SMEs and engineering prefer Word files. The toolkit writes Markdown only.
3. Answered 2026-12-29: project files live in SharePoint.
4. Projects only, or also enhancements and support tickets?
5. Agile, waterfall or both?
6. What must engineering receive to accept a handoff?
7. Should others be free to reuse this? There is no license.

## Still needed
- Artifacts by phase (current list is a placeholder in `skills/ba-project/references/artifacts.md`)
- Data classifications (placeholder in `skills/ba-project/references/data-rules.md`)
- Requirements templates, Visio edition, a pilot BA and project

## Next steps
1. Test the install on a BA machine (question 1).
2. Fix the walkthrough findings and add a Word output route that needs no Python.
3. Replace the placeholder artifact list.

## Related
- Research doc on other BA repos: https://claude.ai/artifact/L51UdPAMLbHmHq5LbajHtL (not shared)
- Old history: rewritten on 2026-12-28. GitHub may still serve the replaced commit by its ID; left as is by choice. Branch `backup-before-rewrite` on the first computer holds the old history; do not push it.
