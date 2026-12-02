# AGENTS.md

This file is the single source of guidance for coding agents working in this repository, so put repository facts here.

## What this repository is

A collection of agent skills for building production web apps, plus the per-project rules that tell agents which skills to load. Users install and update both through the prompt in `README.md`, which reads from the default branch on GitHub and records the commit SHA it installed in each project's `.ai/skills.json`. It is documentation, with no build, lint or test tooling.

`opencode.json` registers `skills/` so opencode loads the collection while this repository is open.

## Structure

Skills live in `skills/<name>/`, one folder deep, with `SKILL.md` as the entry point. There are three kinds:

- **Groups** (`backend`, `accounts`, `security`, `production`, `frontend`, `design`, `testing`, `codebase`): a short `SKILL.md` (a References table and an Always list) plus one file per job in `references/<reference>.md`. A reference's own supporting files go in `references/<reference>/`. Each reference starts with its `# Title` and a "Read when …" line, and keeps its own numbered rules and Pre-merge checklist.
- **Standalone skills** (`ai-features`): a single job too distinct to group.
- **Commands** (`audit`, `plan`, `build`, `overnight`, `ship`, `release`, `triage`, `rename`, `incident`, `ui-verify`): `disable-model-invocation: true`; the user runs them.

Conventions:

- Frontmatter carries `name` (matching the directory) and `description`. Each skill has an `agents/openai.yaml` with `display_name` and `short_description` for Codex; a command also sets `policy.allow_implicit_invocation: false` so Codex doesn't load it on its own.
- Descriptions lead with the trigger ("Use when…", or "Run when the user…" for commands), then a short "Covers…" clause, in at most 200 characters. Agents decide from the description alone, and the listing budget is small, which is why jobs are grouped.
- Refer to a reference as `group/reference` in backticks (`backend/database`), to a standalone skill or command by name (`ai-features`, `plan`). Never link across skills with a relative path, because each skill directory ships on its own.
- Adding a reference: the file in the group's `references/`, a row in the group's References table, a line in `README.md`, and an area in `rules/areas.md` that names it. Renaming one means changing all four, then `grep`ing for the old `group/reference`.
- A skill's name appears in its directory, its frontmatter `name` and its `display_name`; renaming means changing all three.

## Rules

`rules/` holds what the README's install/update prompt writes into each project. It ships from GitHub with the skills; every change to `skills/` or `rules/` reaches projects the next time they run the prompt.

- `rules/base.md` becomes the managed block in a project's `AGENTS.md`. Every agent loads it every session, so keep it under 4 KB.
- `rules/areas.md` maps folders to skills and references. Every reference and standalone skill must be named by an area or by `base.md`, or no project will route to it. Adding, renaming or removing one means updating `areas.md` in the same commit.
- Project rule files follow Laravel Boost's `.ai/rules/` format (`paths:` frontmatter, the same `index.md` table) so the two share the folder.
