---
title: /create-pr
description: Commit, check, push and open or update a GitHub pull request with a structured, reviewer-friendly body.
order: 18
section: Commands
---

# /create-pr

`/create-pr` turns your current branch and any uncommitted changes into a published GitHub pull request. It commits cleanly, runs the project's checks on the final head, writes the title and body from the diff and commits, verifies every symbol it cites, pushes and publishes. Re-running it updates an existing pull request to match the new head.

## When to use it

- You want a branch pushed and a pull request opened for review.
- You want a draft pull request.
- You added commits to a branch that already has a pull request and want its title and body brought up to date.

Use something else when:

- You only want commits made: use [`/commit`](commit.md).
- You only want commits pushed: use [`/push`](push.md).
- The change is a finished plan: use [`/ship`](ship.md), which commits it and calls this procedure when you authorise a pull request.

## How to run it

```text
/create-pr [--draft] [base branch]
```

| Option | What it does |
| --- | --- |
| nothing | Opens a ready-for-review pull request against the default branch |
| `--draft` | Opens it as a draft instead |
| a base branch | Targets that branch instead of the default branch |

## Examples

### Open a pull request for your branch

```text
/create-pr
```

On the default branch with changes, the agent creates a branch named from the change first, then commits only this change and leaves another session's files alone. It fetches the base, checks for conflicts, runs the checks and reads the whole diff. It then pushes with [`/push`](push.md)'s secret check and opens the pull request. You get the PR URL.

### Open a draft pull request

```text
/create-pr --draft
```

The same steps, published as a draft. Ready for review stays the default unless you pass `--draft`.

### Target another base branch

```text
/create-pr release
```

The pull request is opened against `release` instead of the default branch. If no base can be resolved, it stops and asks.

### Update an existing pull request

```text
/create-pr
```

After new commits, running `/create-pr` again rewrites the existing pull request's title and body to match the new head. It never appends to the old body.

### When the base has moved

```text
/create-pr
```

If the branch conflicts with the fetched base, it stops and asks how you want to proceed. It never merges or resolves the conflict on its own. If checks or tests fail, it reports the failure and does not push or publish.

## What to expect

- **The body has every section, in order.** Summary with plan links and `Closes #n`, a repo impact map, what changed, a step-by-step review guide, a code-path diagram, safety sections, how it was verified, risk and rollback, and a checklist. A section that doesn't apply says `N/A - <reason>`. Only "What you must configure" is left out when there is nothing to configure.
- **Every cited file, function and test exists on head.** The agent greps the head before publishing. It never writes the body from memory or a summary.
- **Checks run on the exact head.** If a check fails, nothing is pushed. Heavy end-to-end tests run only when the project requires them; otherwise the body says plainly that they were not run.
- **It never claims a run that didn't happen.** Exact commands, results and counts go under How I verified.
- **It never pushes to the default branch, force-pushes, merges, rebases a shared branch or deletes a branch.** No secrets or personal data go in the body.

## Related

- [`/commit`](commit.md) for committing without pushing.
- [`/push`](push.md) for pushing without a pull request.
- [`/ship`](ship.md) to commit a finished plan and open its pull request.
- The full procedure your agent follows: [`skills/create-pr`](../../skills/create-pr/SKILL.md).
