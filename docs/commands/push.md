---
title: /push
description: Push your current branch commits after checking them for secrets, without forcing.
order: 16
section: Commands
---

# /push

`/push` pushes the current branch's commits to the same-named branch on your remote. Before anything leaves your machine it lists the outgoing commits and checks them for secrets, env files and build output. It never forces, pushes tags or touches another branch.

## When to use it

- You ran [`/commit`](commit.md) and want the commits on the remote.
- You have existing commits to push without opening a pull request.

Use something else when:

- You want a pull request opened or updated too: use [`/create-pr`](create-pr.md), which commits, checks and pushes by itself.
- You finished a plan: use [`/ship`](ship.md), which commits it and pushes only with your go-ahead.

## How to run it

```text
/push
```

`/push` takes no options or arguments. Running it is your approval to push the current branch once, including the default branch, and nothing else.

## Examples

### Push the commits you just made

```text
/push
```

The agent finds your branch and remote, fetches, then lists the commits that will go out. It checks their contents for secrets, pushes to the same-named branch and sets its upstream. You get the remote, branch and the commits pushed. Any uncommitted changes are named and left for `/commit`.

### Push when the remote has newer commits

```text
/push
```

The branch's remote copy has commits yours lacks. It stops, shows them and asks whether to rebase or merge. It never rebases or merges on its own.

### A secret is found in an outgoing commit

```text
/push
```

It stops and names the commit and file without printing the value. Deleting the secret in a new commit isn't enough, because the old commit still carries it. It offers to rewrite the unpushed commits and waits for your answer.

### The push is rejected

```text
/push
```

It stops and reports the error. A protected branch means the change needs a pull request, so it suggests `/create-pr`. A failing pre-push hook is reported with its output, and it never skips hooks.

## What to expect

- **Outgoing commits are checked, not just the latest one.** Secrets, env files, credentials and build output block the push until you decide.
- **Only the current branch is pushed.** It never force-pushes (even with a lease), pushes tags, pushes another branch, merges, rebases or deletes a branch.
- **It never commits and doesn't run your test suite.** If the session already knows a check is failing, it says so before pushing and asks.
- **It addresses the same-named branch.** Even when a new branch tracks `main`, it pushes to `refs/heads/<branch>`, so it can't land on `main` by accident.
- **It reports what stayed behind.** Uncommitted changes are listed with a suggestion to commit, and if the branch has an open PR you are told its description may now be out of date.

## Related

- [`/commit`](commit.md) to commit changes first.
- [`/create-pr`](create-pr.md) to push and open or update a pull request.
- [`/ship`](ship.md) for a finished plan.
- The full procedure your agent follows: [`skills/push`](../../skills/push/SKILL.md).
