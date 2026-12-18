---
title: /review
description: "Check a change with the plan, UI and audit reviews in one command."
order: 5
section: Commands
---

# /review

`/review` is the one command to run when you want your work checked and don't want to pick which check. It looks at your change and runs the ones that apply: [`/review-plan`](review-plan.md) (was the plan really built?), [`/review-ui`](review-ui.md) (does every state of the interface hold up?) and [`/audit`](audit.md) (does the code follow the skills?). It ends with one table that says what each check found and where its report is.

It adds no checks of its own. Each review follows its own command in full, so you get the same result as running it alone.

## When to use it

- You just finished a build or a chat-driven change and want it checked before `/ship` or `/create-pr`.
- You don't know, or don't care, which review fits.
- You want a shorter way to run one review: `/review ui`, `/review plan`.

Use something else when:

- You want every option of one review: run [`/review-plan`](review-plan.md), [`/review-ui`](review-ui.md) or [`/audit`](audit.md) directly.
- You want the whole project audited, not a change: use [`/audit`](audit.md).
- You're fixing one bug: use [`/fix`](fix.md).

## How to run it

```text
/review [plan|ui|audit] [--fix] [--changes [base]] [target]
```

| Option | What it does |
| --- | --- |
| nothing | Reviews your current change and runs the checks that apply |
| `plan`, `ui` or `audit` | Runs only that check; the rest is that check's own arguments |
| `--fix` | Fixes confirmed gaps in the working tree after `plan` and `audit`. `ui` only reports. Never commits |
| `--changes [base]` | Scopes the audit to what changed since `base` (default: everything not on your default branch yet). `--changes HEAD` is uncommitted work only |
| a name or path | A plan or phase for `plan`, a component or page for `ui`, an area or skill for `audit` |

Only the exact flag `--fix` switches fixing on.

With no `plan`, `ui` or `audit`, it picks the checks like this:

| Check | Runs when |
| --- | --- |
| `review-plan` | The change belongs to a plan you're building or just finished |
| `review-ui` | The diff touches components, pages, styles or templates |
| `audit --changes` | Always |

## Where it fits

Run `/review` after a build and before you commit. If it finds issues, you choose: run `/review --fix` to fix the confirmed gaps and check again, or carry on to [`/commit`](commit.md) or [`/ship`](ship.md) and leave them (an audit's findings stay in its folder, so nothing is lost). Nothing is fixed unless you pass `--fix`. Every review ends with a last line that tells you the command, so you don't have to remember it: "To fix the confirmed gaps, run `/review --fix`."

## Examples

### Check what you just built

```text
/review
```

It says what it chose ("Reviewing this branch: the events-page plan, the UI change, and a changes audit"), runs each check one at a time, then shows:

| Check | Scope | Result | Details |
| --- | --- | --- | --- |
| review-plan | events-page, phase 02 | 1 gap, 0 fixed | in the chat above |
| review-ui | events page | 2 states broken at 375 px | in the chat above |
| audit --changes | 14 files vs main | 1 High, 2 Low | `.agents/audits/2026-12-17-changes/` |

It closes with: "To fix the confirmed gaps, run `/review --fix`."

### Run one check

```text
/review ui settings page
/review plan events-page 2
/review audit http
```

Each is the same as running that command with those arguments.

### Review and fix

```text
/review --fix
```

The plan and audit reviews fix their confirmed gaps in your working tree, one after the other, and check again. A UI problem is reported but not fixed. Nothing is committed.

### Review only uncommitted work

```text
/review --changes HEAD
```

## What to expect

- It writes no files itself. The audit still saves its folder under `.agents/audits/`; the plan and UI reviews answer in the chat.
- A check that can't run is skipped and says why: no browser for the UI review, no plan found for the plan review. It is never reported as clean.
- The checks run one at a time, because they can be heavy.

## Related

- [`/review-plan`](review-plan.md), [`/review-ui`](review-ui.md) and [`/audit`](audit.md) for one check on its own.
- [`/ship`](ship.md) or [`/create-pr`](create-pr.md) once the review is clean.
- The full procedure your agent follows: [`skills/review`](../../skills/review/SKILL.md).
