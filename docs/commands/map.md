---
title: /map
description: Connect the skills to your project's folders and repair rules that have drifted.
order: 2
section: Commands
---

# /map

`/map` maps your project's folders to the skills that apply to them. It writes the rule files in `.ai/rules/`, their index, the managed block in `AGENTS.md` and the Claude Code wiring, so your agent knows which skills to load for each file it touches. It also repairs rules that have drifted. It works offline from the installed copy of the skills.

## When to use it

- You've just installed or updated the skills. `/update-skills` runs it for you.
- A folder was added, moved or renamed, or a skill or reference changed.
- Your rules no longer describe the project: a folder has no rule, a rule points at a folder that moved, or a block is from an older version.

Use something else when:

- Your agent has drifted from the rules during a session: use [`/realign`](realign.md).
- You want the whole app checked against the skills: use [`/audit`](audit.md).
- Your docs no longer match the code: use [`/docs`](docs.md).

## How to run it

```text
/map [--check]
```

| Option | What it does |
| --- | --- |
| nothing | Maps the project. Mechanical drift is fixed directly. Changes to the map itself are shown as one diff and wait for your OK. |
| `--check` | Read-only. Reports every finding and writes nothing. `/audit` runs it this way. |

## Examples

### Map a new project

```text
/map
```

It reads what your project contains and matches it to areas such as HTTP endpoints, database migrations or pages. On the first map it shows the whole map as one diff and asks once whether the areas, globs and skills are right. If the project has no public docs folder, it also asks where public docs should go, suggesting `docs/public/` or none.

It writes:

| Path | Content |
| --- | --- |
| `.ai/rules/<area>.md` | One rule file per area the project has |
| `.ai/rules/index.md` | An index built from the `paths:` of every rule file, so your agent can find the rule for a file |
| `AGENTS.md` | The shared rules block, between `<!-- harrisonclewis/skills:start -->` and `<!-- harrisonclewis/skills:end -->` |
| `CLAUDE.md` | `@AGENTS.md` when the file is missing, or the same block if the file doesn't import it. Only when Claude Code is installed. |
| `.claude/rules/ai-rules` | A relative link to `../../.ai/rules`. Only when Claude Code is installed. |

### Check without writing

```text
/map --check
```

This reports what `/map` would find and writes nothing. Findings include a source folder no glob covers, a glob that matches no tracked file, a folder that now fits a specific area, an index out of sync, a managed block that differs from the current version, and missing Claude Code wiring.

### Repair a folder that moved

You renamed `app/Http/Controllers` to `app/Http/Resources`. Run:

```text
/map
```

`/map` shows the glob change as a diff and waits for your OK. Once you approve, it updates the rule's glob, rebuilds the index and refreshes the managed blocks. It never drops a glob your project added.

## What to expect

- It reads `.ai/skills.json` first. Without that file it stops and tells you to run `/update-skills`.
- Map changes wait for your OK. Mechanical fixes, such as rebuilding the index or refreshing a managed block, are applied directly after that.
- It never changes text outside its markers in `AGENTS.md`, `CLAUDE.md` or a rule file. Project notes and project globs stay intact.
- It never writes a lasting convention for you. If it finds one in a plan, findings file or audit, it proposes it in the report.
- Nothing else is written: not `.gitignore`, not the skills, not your code. It never commits.
- A skill from a bundle you didn't install is expected. An area for an uninstalled bundle still gets its rule file, and the report names the bundle and suggests `/update-skills` to add it.

## Related

- [`/update-skills`](update-skills.md) to install or update the skills.
- [`/docs`](docs.md) to set up or sync your docs.
- [`/audit`](audit.md) to check your app against the skills.
- [`/realign`](realign.md) to bring a drifted session back to the rules.
- The full procedure your agent follows: [`skills/map`](../../skills/map/SKILL.md).
