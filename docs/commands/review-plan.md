---
title: /review-plan
description: Check that a plan, or one phase of it, was really built, with fresh eyes and evidence.
order: 11
section: Commands
---

# /review-plan

`/review-plan` checks whether a plan, or one phase of it, has really been put in place in the current tree. A fresh agent gets the plan with the builder's notes and ticks removed, checks every requirement against the code and runs the plan's Goals (its list of checks that say when it's done). It reports gaps with evidence in chat and changes nothing unless you pass `--fix`.

## When to use it

- A plan or phase was just built and you want to know whether it was really put in place.
- The plan was built by another session, or came from outside `/create-plan`.
- You want a fresh check of one phase without building it again.
- You want the confirmed gaps fixed in the working tree, without committing.

Use something else when:

- You're still building the plan: [`/build`](build.md) already runs each phase's Goals as it goes.
- You want the code checked against the installed skills: use [`/audit`](audit.md).
- You only want the interface checked: use [`/review-ui`](review-ui.md) after `/build`.
- You want changes committed or pushed: use [`/commit`](commit.md) or [`/ship`](ship.md).

## How to run it

```text
/review-plan [--fix] [plan name, number or path] [phase]
```

| Option | What it does |
| --- | --- |
| nothing | Verifies the most recently built phase; asks if that is ambiguous |
| a plan name, number or path | Verifies the whole plan |
| a phase name or number | Verifies only that phase |
| `--fix` | Fixes confirmed unrecorded gaps in the working tree, with tests, then checks again |

Only the exact flag `--fix` switches fixing on; a plan or phase name never does. Any plan file works: for one not in the `/create-plan` format, its requirements are first extracted into a numbered list.

## Examples

### Check the phase you just built

```text
/review-plan
```

The most recently built phase is checked by a fresh agent that never sees what the builder said about it. You get a chat report with a verdict, any gaps with `file:line` or command evidence, anything it couldn't check with the exact command for you, unplanned extras, and a count of Done items. Nothing in the repository changes.

### Check a whole plan

```text
/review-plan project-archive
```

Every phase's requirements are checked against the current tree, along with the README's shared rules and all the plan's Goals. Anything built that the plan didn't ask for is listed separately. Changes a later phase made deliberately are not gaps, and phases not built yet are reported as "not built yet". After the verifier reports, your agent reads the builder's notes (the plan's As built section and the findings file) to see which differences were recorded, then re-checks every gap itself before reporting it.

### Check one phase

```text
/review-plan project-archive phase 2
```

Only phase 2's requirements, its Goals and the shared rules are checked. A recorded deviation or waiver is not a gap; an unrecorded difference is.

### Check a plan file from elsewhere

```text
/review-plan docs/billing-plan.md
```

A plan not written by `/create-plan` works too. Its requirements are first extracted into a numbered list, then checked the same way.

### Fix the confirmed gaps

```text
/review-plan --fix project-archive phase 2
```

A builder fixes the confirmed unrecorded gaps in the working tree, each with tests, then a fresh verifier checks again. At most two rounds run before you get what remains. It never commits, pushes, deploys, ticks a Goal, edits the plan or loosens a check. It never removes unplanned extras or builds unbuilt phases. If it's unclear whether the plan or the code is right, it asks you. A fix that adds security logic gets `/build`'s blind security review.

## What to expect

- **The check is blind.** The verifier sees the plan as written, never the builder's account. Without sub-agents, the session checks it itself and labels the result "self-verified". For a many-phase plan, one verifier per phase may read in parallel, but heavy test runs go one at a time.
- **Each item gets one result:** Done, Partial, Missing, Different or Couldn't check, with evidence. Done needs the behaviour traced from entry point to effect or run. A matching name, a file existing, a ticked Goal or a test's title is not evidence, and a Goal is Done only if it was run.
- **It judges the current tree.** Something a later phase deliberately changed is not a gap, and unbuilt phases are not gaps.
- **Recorded differences aren't gaps.** After the verifier reports, your agent looks up which differences the builder wrote down or you waived, and re-checks every gap itself.
- **The verdict comes first:** "in place", "in place except what couldn't be checked", or "not in place: N gaps". If some phases aren't built yet, the verdict names them. Then gaps, couldn't check, unplanned extras and a count of Done.
- **It only uses local and test instances.** Never production or data that matters. A Goal whose command is destructive there is reported as Couldn't check.
- **Without `--fix`, nothing in the repository changes.** No code, no Goal ticks, no plan edits.

## Related

- [`/build`](build.md) to build a plan phase by phase.
- [`/create-plan`](create-plan.md) for the plan format it checks.
- [`/audit`](audit.md) to check the code against the installed skills.
- [`/review-ui`](review-ui.md) to check every state of a UI change in a browser.
- The full procedure your agent follows: [`skills/review-plan`](../../skills/review-plan/SKILL.md).
