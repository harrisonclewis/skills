# AGENTS.md

This file is the single source of guidance for coding agents working in this repository, so put repository facts here.

## What this repository is

A collection of agent skills for building production web apps, plus the per-project rules that tell agents which skills to load; the `map` command writes those rules. Users install and update both through `update-skills`, which the `README.md` prompt runs from a fresh clone of the default branch on GitHub, and which records the commit SHA it installed in each project's `.ai/skills.json`. It is documentation, with no build, lint or test tooling.

`opencode.json` registers `skills/` so opencode loads the collection while this repository is open.

## Structure

Skills live in `skills/<name>/`, one folder deep, with `SKILL.md` as the entry point. There are three kinds:

- **Groups** (`backend`, `accounts`, `security`, `production`, `frontend`, `seo`, `design`, `testing`, `codebase`): a short `SKILL.md` (a References table and an Always list) plus one file per job in `references/<reference>.md`. A reference's own supporting files go in `references/<reference>/`. Each reference starts with its `# Title` and a "Read when …" line, and keeps its own numbered rules and Pre-merge checklist.
- **Standalone skills** (`ai-features`): a single job too distinct to group.
- **Commands** (`update-skills`, `map`, `docs`, `audit`, `review`, `fix`, `realign`, `create-plan`, `build`, `overnight`, `review-plan`, `commit`, `push`, `ship`, `create-pr`, `release`, `triage`, `rename-code`, `incident`, `review-ui`): `disable-model-invocation: true`; the user runs them.

Conventions:

- Frontmatter carries `name` (matching the directory) and `description`. Each skill has an `agents/openai.yaml` with `display_name` and `short_description` for Codex; a command also sets `policy.allow_implicit_invocation: false` so Codex doesn't load it on its own.
- Descriptions lead with the trigger ("Use when…", or "Run when the user…" for commands), then a short "Covers…" clause, in at most 200 characters. Agents decide from the description alone, and the listing budget is small, which is why jobs are grouped.
- Refer to a reference as `group/reference` in backticks (`backend/database`), to a standalone skill or command by name (`ai-features`, `create-plan`). Never link across skills with a relative path, because each skill directory ships on its own.
- Adding a reference: the file in the group's `references/`, a row in the group's References table, a section in the group's `docs/skills/` page, a line in `README.md`, and an area in `skills/map/references/areas.md` that names it. Renaming one means changing all five, then `grep`ing for the old `group/reference`.
- A skill's name appears in its directory, its frontmatter `name` and its `display_name`; renaming means changing all three. A command whose name needs two words puts the action first (`create-plan`, `review-ui`).

## Docs

`docs/` holds the public pages for people using the skills: one per group or standalone skill in `docs/skills/`, one per command in `docs/commands/`. They don't ship with the skills.

- They follow `codebase/public-docs`, and each page also opens with an H1 that repeats its title, because they are read on GitHub.
- **A change to what a skill or command does updates its page in the same commit**: a new flag, argument, mode, output or limit. Adding, renaming or removing one also updates `docs/_nav.md`, `docs/README.md` and `README.md`.
- Each reference has a `###` section in its group's page, headed with the exact reference name, because `README.md` links to those anchors.
- Write for someone who has never opened a `SKILL.md`: plain words, every use case with an example to copy, and nothing the skill doesn't do. `docs/skills/backend.md` and `docs/commands/commit.md` are the models.

## Mapping

`skills/map/` holds what `map` writes into each project. It ships with the skills, so every change reaches projects on their next update, and `map` works offline from the installed copy.

- `skills/map/assets/base.md` becomes the managed block in a project's `AGENTS.md`. Every agent loads it every session, so keep it under 4 KB.
- `skills/map/references/areas.md` maps folders to skills and references. Every reference and standalone skill must be named by an area or by `base.md`, or no project will route to it. Adding, renaming or removing one means updating `areas.md` in the same commit.
- `skills/map/SKILL.md` holds the procedure.
- Project rule files follow Laravel Boost's `.ai/rules/` format (`paths:` frontmatter, the same `index.md` table) so the two share the folder.
