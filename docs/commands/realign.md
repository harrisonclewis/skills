---
title: /realign
description: Put an agent that has drifted back on the project's rules and catch what it missed.
order: 6
section: Commands
---

# /realign

`/realign` puts a session back on the rules. It re-reads every rule from disk, checks the current change against all of them, fixes the housekeeping that was missed, and ends by restating the rules in force. It is a fast in-session correction, not a bug hunt.

## When to use it

- Mid-session, when your agent stopped loading rules, updating docs or keeping a plan's bookkeeping current.
- A long context or a weaker model has lost track of what the skills require of the files it touches.
- You want to check a change against the rules before you trust the agent's report.

Use something else when:

- You want a thorough pre-ship audit with verified issues and an audit folder: use [`/audit --changes`](audit.md).
- You want the whole project's folder rules checked: use [`/map --check`](map.md).
- You have a bug to fix: use [`/fix`](fix.md).

## How to run it

```text
/realign [--check] [--skip-code] [base]
```

| Option | What it does |
| --- | --- |
| nothing | Covers everything not yet on the default branch, plus uncommitted and untracked work. Same scope as `/audit --changes` |
| a base ref, such as `main`, `HEAD` or a commit SHA | Covers the change since that ref, plus uncommitted and untracked work. `HEAD` is uncommitted work only |
| `--check` | Read-only. Reports the checklist and writes nothing |
| `--skip-code` | Housekeeping only: skips the code checks, code fixes and project check run |

The flags combine, for example `/realign --check --skip-code main`.

## Examples

### Get a drifted agent back on track

```text
/realign
```

Your agent re-derives the change from `git status` and the diff, re-reads the managed block in `AGENTS.md`, the rules index, every covering rule and the references they name. It checks its work against a nine-row checklist covering rules, conventions, docs, related files, plan bookkeeping, the Always rules, the references' rules, tests and the project's own checks. It fixes what it can and reports every row with evidence.

The report ends with a short **Rules in force** block of about 12 lines or fewer, written as instructions for the rest of the session, such as:

```text
Bound SQL values; varying identifiers come from fixed maps. `backend/database`
```

### Check without writing

```text
/realign --check
```

This runs the same checklist against the change and reports it, but writes nothing, including housekeeping fixes. Use it when you want to see what was missed before changing any files.

### Fix only the bookkeeping

```text
/realign --skip-code
```

This skips the four code checks: the Always list, the loaded references' rules and checklists, the test checks and the project's format, lint, type and test commands. It still checks and fixes rules, docs, related files and plan or audit bookkeeping.

### Check only uncommitted work

```text
/realign HEAD
```

This limits the change to files in your working tree that aren't committed yet, including untracked files that git doesn't ignore.

## What to expect

- Your agent never trusts memory or the conversation's account of what it read. It re-derives everything from disk and re-reads every rule in full.
- Each checklist row ends as done, fixed now, not applicable or needs user, with evidence such as `file:line` or a command and its result. A bare "all good" isn't allowed.
- It fixes housekeeping directly. It fixes a code violation directly only when the fix is small, local to the change and needs no decision. Anything needing a design decision, new table, endpoint family or dependency, or a change users would notice is listed with `file:line` and pointed at `/fix`, `/create-plan` or `/audit --changes`.
- Security-sensitive fixes are listed for `/fix`, which has a blind review. `/realign` doesn't fix them itself.
- It never edits a managed block, commits, pushes or changes git state. It creates no audit folder and no new files in `.agents/`.
- Without `.ai/rules/index.md`, it stops and tells you to run `/map`, or `/update-skills` if `.ai/skills.json` is missing.
- It reports the checklist, the files changed, the items left for you, and the skills and references it loaded, then ends with **Rules in force**.

## Related

- [`/fix`](fix.md) to fix a bug with a failing test first.
- [`/create-plan`](create-plan.md) to plan work that needs a decision.
- [`/audit --changes`](audit.md) for a verified audit of the change.
- [`/map`](map.md) to repair the project's folder rules.
- The full procedure your agent follows: [`skills/realign`](../../skills/realign/SKILL.md).
