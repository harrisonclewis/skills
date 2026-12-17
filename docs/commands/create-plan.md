---
title: /create-plan
description: Plan a feature and agree its decisions before any code is written.
order: 8
section: Commands
---

# /create-plan

`/create-plan` writes a plan folder for a feature, splits it into phases, adds it to the project's build queue, and puts the open questions to you with a recommendation on each. No code is written until you confirm the decisions.

## When to use it

- You hand over an idea or a notes file, or ask for "a plan for X".
- You want to write, confirm or close a plan or one of its phases.
- You want to pick the next plan to build, add a plan to the queue, or split a plan into phases.

Use something else when:

- Your raw notes still need sorting into items: use [`/triage`](triage.md).
- The decisions are confirmed and you want the work built: use [`/build`](build.md).
- You want the queue built while you're away: use [`/overnight`](overnight.md).
- You're fixing one bug: use [`/fix`](fix.md).

## How to run it

```text
/create-plan [feature name or request]
```

The argument can be the feature, your notes, or a plan name. It takes no options.

## Examples

### Plan a feature

```text
/create-plan add CSV export to the projects list
```

Your agent reads your request, the docs for the areas it touches and any open plans in the same area. It creates a folder:

```text
.agents/plans/features/csv-export/
  README.md
  phases/01-csv-export.md
```

The README holds the overview with your words quoted and dated, the shared design, the phases table, plan-level decisions and Goals. Each phase file is one reviewable commit and ends with its own **Goals**. It adds a row to `.agents/plans/README.md` with a number, the plan link and a one-line summary, any plans it needs first, and Status `draft, decisions to confirm`.

It then sends you the Decisions table in one round, with a recommendation and its reason on every row, including what you would notice.

### Confirm the decisions

You reply:

```text
Go with your recommendations except 3.
```

Your agent records the decisions with the date and keeps your override shown against the original recommendation, marked replaced. The plan is now confirmed and ready for [`/build`](build.md). The README's decisions are confirmed before the first phase, and each later phase's decisions before that phase is built.

### Queue a plan behind another

```text
/create-plan workspace billing
```

If billing needs the plan for payments first, its index row says `Needs` that plan number, and it uses the names earlier plans introduce. The next plan to build is the first row whose needs have all shipped and whose decisions are confirmed. Numbers never change, and shipped rows stay in the table.

### Park a larger direction

```text
/create-plan a public API for projects, as a future direction
```

For something bigger that isn't in the build order yet, your agent writes `.agents/plans/future/<plan>/README.md` with a **Starts after** column instead of Needs. Once its decisions are confirmed and it is next, it moves into `features/`, gets a number and grows a `phases/` folder.

## What to expect

- Every plan is a folder: a `README.md` and one file per phase in `phases/`, numbered `01-`, `02-` and so on. A small plan has one phase; there is no single-file plan.
- Every section is present. An empty one says `None.` with the reason, so you can tell "considered" from "forgotten".
- Every phase and the README end in **Goals** someone other than the builder can check, with a command or behaviour and the result that means pass. They cover every MVP feature and every security risk's control.
- Your own asks are marked "Decided (your note)" instead of being asked again. Anything the docs already answer isn't asked either.
- No production code is written before the decisions are confirmed and dated, except in auto mode where every default is recorded.
- A phase file never moves once it exists. When the plan ships, its goals are ticked, an **As built** section is added, and the whole folder is moved to `.agents/plans/features/implemented/<name>/`.
- Implemented plans, findings and `read/` notes are history. Later renames never rewrite them.
- The plans index is the build queue: one row per plan with `#`, Plan, Needs and Status. It is updated when the plan is drafted.

## Related

- [`/triage`](triage.md) to sort raw notes before planning.
- [`/build`](build.md) to build a plan phase by phase.
- [`/overnight`](overnight.md) to run the queue unattended.
- [`/review-plan`](review-plan.md) to check a built plan or phase really matches it.
- [`/ship`](ship.md) to commit a finished plan.
- [`/rename-code`](rename-code.md) for renames that need their own plan.
- The full procedure your agent follows: [`skills/create-plan`](../../skills/create-plan/SKILL.md).
