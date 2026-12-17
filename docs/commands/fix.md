---
title: /fix
description: Fix one bug properly, starting from a failing test and ending with proof it no longer happens.
order: 12
section: Commands
---

# /fix

`/fix` takes one bug end to end: it reproduces the problem, finds the cause, makes the smallest fix, sweeps for the same mistake elsewhere and proves the fix with a test that failed before and passes after. It never commits or pushes.

## When to use it

- You found a bug and can describe how it shows.
- You have an audit issue file and want that one fix on its own.
- You want the root cause fixed, not just the place it surfaced.

Use something else when:

- It's a feature, or a fix that needs a new table, a new endpoint family, a dependency or a design decision: use [`/create-plan`](create-plan.md), and `/fix` stops and tells you so.
- Something is live and you need to contain it now: use [`/incident`](incident.md).
- You want several audit issues fixed together: use [`/audit`](audit.md).

## How to run it

```text
/fix <bug description, or an audit issue file path>
```

`/fix` takes no flags.

| Argument | What it does |
| --- | --- |
| a bug description | Starts from the symptom, with the steps or URL you give |
| a path to an audit issue file | Starts from the issue's evidence and updates its status to `fixed` at the end |
| nothing | Asks you for the bug and how it shows; it doesn't go looking for one |

## Examples

### Fix a bug you found

```text
/fix saving a project name with an apostrophe returns a 500 error
```

The agent writes a failing test that shows the error, traces the cause and makes the smallest change that fixes it. You get the cause in one sentence, the fix, the regression test, any other places with the same cause, and the check results with exact counts.

### Fix an audit issue on its own

```text
/fix .agents/audits/2026-11-03/issues/04-invite-email-expires.md
```

The issue's evidence is the starting repro. The agent confirms it still reproduces, fixes it and marks the issue `fixed` with the regression test named. The audit's other issues are left alone.

### Sweep for the same mistake

```text
/fix the members list shows another workspace's projects
```

After finding the cause, the agent searches the code for the same query, check or branch. Small repeats are fixed in the same change, each with its own repro. Larger ones are listed with `file:line` and a suggested fix.

### Fix a security-sensitive bug

```text
/fix a signed-out user can still open the reports export link
```

A bug touching sign-in, permissions, tokens, limits, secrets or workspace scoping gets a blind security review: a reviewer sees only the diff and the repro, not the agent's account of the cause. You get the review before anything is committed.

## What to expect

- **Reproduce first.** Touching the code starts after a failing test or exact repro steps exist. If no test can show it, you get the steps and the reason.
- **One bug per run.** A second bug found along the way is fixed only if it shares the same cause; otherwise it is listed for you.
- **No drive-by changes.** No refactor, rename, reformat or dependency change rides along, so the diff is easy to review and backport.
- **It stops and asks** when an existing test asserts the behaviour you called a bug, when code and docs disagree, or when the fix outgrows a bug fix.
- **It never commits, pushes, deploys or changes git state.** The report suggests `/audit --changes` and `/commit` next.

## Related

- [`/create-plan`](create-plan.md) when the fix needs a design decision or more scope.
- [`/incident`](incident.md) when something is wrong right now.
- [`/commit`](commit.md) to commit the fix.
- The full procedure your agent follows: [`skills/fix`](../../skills/fix/SKILL.md).
