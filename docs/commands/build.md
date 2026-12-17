---
title: /build
description: Build a confirmed plan, a single phase or a batch of notes, with checks, review and a findings report.
order: 9
section: Commands
---

# /build

`/build` turns a confirmed plan into working code. It builds the change, checks the diff, gets an independent security review, runs the full checks and records what shipped and how each goal was proven. It never pushes.

## When to use it

- You wrote a plan with [`/create-plan`](create-plan.md) and its decisions are confirmed.
- You want to build one phase of a longer plan, or a batch of notes you wrote.
- You want the findings file for a plan completed, including its checks and review.

Use something else when:

- The work isn't planned yet, or its decisions still need your input: use [`/create-plan`](create-plan.md).
- You want it built unattended, or several plans at once: use [`/overnight`](overnight.md).
- It's one bug: use [`/fix`](fix.md).
- The plan is built and you only want it committed: use [`/ship`](ship.md).

## How to run it

```text
/build [plan or phase name, number or path]
```

| Option | What it does |
| --- | --- |
| nothing | Builds the next confirmed plan or phase in the queue |
| a plan name | Builds that plan |
| a phase name or number | Builds only that phase of a plan |
| a path | Builds the plan at that path, such as an audit's `plan/README.md` |
| a batch of notes | Builds the small items [`/triage`](triage.md) grouped into a notes batch |

## Examples

### Build a plan you just confirmed

```text
/build project-archive
```

The plan's decisions were confirmed and dated, so building starts. The agent implements the phase, reads the diff itself, gets a blind security review (a reviewer who sees only the diff and plan), fixes what it finds, runs the full checks and commits the phase. You get a findings report with the commit, check counts, every goal ticked with evidence, and any questions for you.

### Build one phase

```text
/build project-archive phase 2
```

Only phase 2 is built and committed. Later phases stay untouched until their decisions are confirmed too.

### Build a batch of notes

```text
/build notes
```

Small items that [`/triage`](triage.md) grouped together are built in one run, with one commit per note. The findings file lists each note with its commit and a screenshot where the change is visible.

### Build a plan from an audit

```text
/build .agents/audits/2026-11-03/plan/README.md
```

The audit's plan folder is built like any other plan. Its findings are kept at the audit root as `FINDINGS.md`, with screenshots beside it.

## What to expect

- **It waits for confirmation.** Code is not written until the decisions for the phase are confirmed and dated. In an unattended run, [`/overnight`](overnight.md) takes the recommendations as accepted instead.
- **It checks the real result.** Every goal in the phase is run against the real app, database and configuration, and left unticked if it can't be checked there. A phase is done only when every goal is ticked or you waive it.
- **Every visible change gets screenshots.** They are saved under `.agents/plans/features/<plan>/screenshots/` and linked from the findings, in light and dark, desktop and phone, with no secrets or personal data.
- **Security findings are fixed before the commit.** High and Medium findings are fixed unless you accept them, and a fix that adds new security logic gets a second review.
- **One commit per phase.** It never mixes two plans, never commits secrets or another session's files, and it doesn't push.
- **It asks** when the result differs from the plan, when a decision belongs to you, or when something can't be checked where it runs.

## Related

- [`/create-plan`](create-plan.md) to plan the work first.
- [`/overnight`](overnight.md) to build several plans unattended.
- [`/review-plan`](review-plan.md) to check a built plan or phase with fresh eyes.
- [`/ship`](ship.md) to push and open a pull request once the plan is done.
- [`/commit`](commit.md) for changes that aren't from a plan.
- The full procedure your agent follows: [`skills/build`](../../skills/build/SKILL.md).
