# claude-portfolio-manager-skill

## Summary
A Claude Code skill that manages a developer portfolio: an Obsidian vault as source of truth, a generated public hub repo, and per-project repo clones.

## What it does
- Turns a folder into a self-maintaining portfolio: a vault of Obsidian notes for projects, skills, and dated logs; a generated public hub README + project pages; and one repo clone per project.
- Handles common requests in plain English: add a project, log today, sync to GitHub, audit skills, check which projects need polish, give a progress report.
- Runs privacy/safety checks before every push: secrets scanning across full history (not just the diff), catching a machine's default git identity leaking a sensitive email into commit metadata, and stopping to confirm before publishing anything that looks employer- or client-owned.

## How it's built
Packaged the way Claude Code skills are meant to be: a `SKILL.md` with the trigger description, core rules, and a common-requests dispatch table, plus `references/` files for the heavier, less-frequently-needed detail (first-time setup steps, note templates, hub-generation and pre-publish-check rules).

It's a direct extraction of the instructions that were already managing this portfolio — including rules added after real incidents along the way.

## What I learned
- Writing the skill from working, battle-tested instructions (instead of from scratch) meant hard-won lessons — like checking for a leaked git identity — made it straight into the skill's own rules.

## Status
Shipped and installed as an active Claude Code skill.

## Links
- Repo: https://github.com/lindholmz27/claude-portfolio-manager-skill
