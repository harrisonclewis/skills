---
title: /overnight
description: Build plans unattended, recording every default and leaving a read folder for your return.
order: 10
section: Commands
---

# /overnight

`/overnight` builds one or more confirmed plans without stopping to ask you questions. Every open decision is built on its recommended default and recorded, so you can read what happened when you return. It never pushes, opens a PR or merges into your default branch.

## When to use it

- You want to say "build every open plan while I sleep" and accept the recommendations.
- You want to run several plans at once, each in its own checkout.
- You're starting a run you won't be watching, or picking one up after a pause.

Use something else when:

- You're available to confirm decisions as they come up: use [`/build`](build.md).
- The plan's decisions aren't written yet: use [`/create-plan`](create-plan.md).

## How to run it

`/overnight` takes no options. You can add plan names or a scope after it, or leave it empty:

```text
/overnight [plan names or scope]
```

| What you add | What it does |
| --- | --- |
| nothing | Builds every open plan in the queue |
| a plan name | Builds only that plan |
| several plan names | Builds those plans, in parallel where they don't collide |
| a scope | Builds the plans in that area |

## Examples

### Build every open plan while you sleep

```text
/overnight build every open plan while I sleep, recommendations accepted
```

Your words and the date are recorded at the top of `read/questions.md`. Before building starts, every open question must have a default in place. During the run, a new question gets the safest reversible default and is recorded instead of blocking. You return to a `read/` folder that tells you what shipped, what to read first and what needs you.

### Run two plans in parallel

```text
/overnight project-archive and csv-export
```

If the plans touch different files, tables and shared components, each gets its own sibling checkout, branch, development database, migration number range and ports. Plans that would collide run in order on one line, or one is deferred or cancelled with the reason recorded.

### Build only part of the queue

```text
/overnight project-archive
```

Only the named plan is built. Everything else in the queue is left as it was.

### Resume after a pause

```text
/overnight
```

A run stopped by a usage limit or a crash is recorded in `read/progress.md` with times. Resuming reads `read/` and the findings files to continue where each agent stopped.

## What to expect

- **Nothing blocks.** Every question has a default now, and "Fixed or decided without you" lists choices made along the way for you to disagree with.
- **`read/` is the hand-off.** It holds `questions.md` (start here), `progress.md` (what shipped and what's in progress) and `discoveries.md` (things found that belong to no single plan). They are kept current during the run, not written at the end.
- **Auto mode only starts when you say so.** The mode is switched on only by your explicit instruction, and it records your words and the date.
- **It never pushes, opens PRs, merges into your default branch, deploys, or deletes data or branches.** Plans built in parallel are merged into the run's own branch after their checks pass. A new dependency is allowed only when the plan's confirmed recommendation includes it, and it is flagged for you.
- **It pauses safely.** Pauses and resumptions are recorded with times and whether any work was lost.
- **Each line is left in place.** Worktrees and branches stay until you say to remove them.

## Related

- [`/build`](build.md) for the loop each plan runs.
- [`/ship`](ship.md) to commit, push or open a PR with your authorisation.
- [`/create-plan`](create-plan.md) to prepare plans first.
- The full procedure your agent follows: [`skills/overnight`](../../skills/overnight/SKILL.md).
