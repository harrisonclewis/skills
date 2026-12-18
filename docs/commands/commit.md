---
title: /commit
description: Commit your changes, or just one feature, without writing the message yourself.
order: 15
section: Commands
---

# /commit

`/commit` reads your changes, splits them into sensible commits, writes the messages and commits them. It never pushes.

## When to use it

- You've finished something and want it committed.
- Your working tree holds two pieces of work and you want to commit only one.
- You want the work on a new branch.

Use something else when:

- You're finishing a plan made with `/create-plan`: use [`/ship`](ship.md).
- You want a pull request too: use [`/create-pr`](create-pr.md), which commits for you.

## How to run it

```text
/commit [what to include] [--new-branch | --branch=<name>]
```

| Option | What it does |
| --- | --- |
| nothing | Commits what your agent changed in this session. If it changed nothing, commits every change. |
| `all` | Commits every change, including ones you made by hand |
| a description | Commits only that part, such as `only the search feature` |
| `--new-branch` | Creates a branch first, named from the change |
| `--branch=<name>` | Commits to that branch, creating it if it doesn't exist |

## Examples

### Commit what you just built

```text
/commit
```

You fixed a filter bug and added CSV export in the same session. They become two commits, so either can be reverted alone:

```text
fix: keep the search filter when the page reloads
feat: export projects as CSV
```

### Commit only one feature

```text
/commit only the CSV export
```

This commits the export's code, tests and docs. The filter fix stays uncommitted, exactly as it was, and the report lists it as left out. If one file contains both changes, only the export's lines are committed.

### Commit everything except one thing

```text
/commit everything except the docs
```

### Start a branch from work you've already done

```text
/commit --new-branch
```

You started on `main` and the change grew. This creates a branch such as `feat/csv-export` and commits there. You stay on the new branch afterwards.

### Commit to an existing branch

```text
/commit only the CSV export --branch=dev
```

This switches to `dev`, taking your changes with you. If git can't switch without overwriting something, it stops and tells you.

## Message format

Every message is `kind: message`, with one kind per commit:

| Kind | Meaning |
| --- | --- |
| `feat` | Something new people can do |
| `fix` | A bug that no longer happens |
| `docs` | Documentation only |
| `refactor` | Code restructured, same behaviour |
| `perf` | Same behaviour, but faster |
| `test` | Tests only |
| `build` | Dependencies or packaging |
| `ci` | CI workflows |
| `chore` | Other upkeep |

A `!` marks a breaking change, as in `feat!: nest API errors`. If your project already has its own commit convention, `/commit` follows that instead.

## What to expect

- It doesn't ask you to approve the messages. It asks only when it can't tell which changes you mean, or when unstaging a file would lose something.
- It leaves out `.env` files, secrets and build output, and tells you if it finds a secret.
- Your git hooks run as usual. It doesn't run your test suite.
- It never edits or squashes existing commits.

## Related

- [`/push`](push.md) to push the commits.
- [`/create-pr`](create-pr.md) to commit, push and open a pull request in one go.
- [`/audit --changes`](audit.md) to check a change before you commit it.
- The full procedure your agent follows: [`skills/commit`](../../skills/commit/SKILL.md).
