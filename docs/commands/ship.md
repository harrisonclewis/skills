---
title: /ship
description: Commit a finished plan or phase as one clean commit, then push or open a pull request only if you asked.
order: 17
section: Commands
---

# /ship

`/ship` commits a finished plan, phase or notes batch as one clean commit, staged securely and named after the plan. If you also asked and authorised it, it pushes the branch or opens a pull request using `/push` and `/create-pr`. It waits for green checks and a resolved review before committing.

## When to use it

- A plan's checks pass and its findings are resolved, and you want it committed.
- You finished a plan with [`/build`](build.md) or [`/overnight`](overnight.md) and say "commit this plan".
- You want the plan committed and pushed, or committed with a pull request, in one step.

Use something else when:

- The change didn't come from a plan: use [`/commit`](commit.md).
- You only want to push existing commits: use [`/push`](push.md).
- You only want a pull request: use [`/create-pr`](create-pr.md).

## How to run it

```text
/ship [plan name]
```

| Option | What it does |
| --- | --- |
| nothing | Ships the plan or phase that was just finished |
| a plan name | Ships that plan |
| "and push" | Commits, then pushes with `/push`'s procedure |
| "and open a PR" | Commits, then pushes and opens or updates a pull request with `/create-pr`'s procedure |

## Examples

### Commit a finished plan

```text
/ship project-archive
```

The agent checks the checks are green and the review findings are resolved, stages only the plan's files, scans them for secrets and commits once. The commit subject is in `kind: message` form, such as `feat: archive and restore projects`, and the body names the plan. You get the commit hash and the files committed.

### Commit and push

```text
/ship project-archive and push
```

After the commit, the branch is pushed using the same secret check and branch rules as [`/push`](push.md). That push happens only because you asked for it in this instruction.

### Commit and open a pull request

```text
/ship project-archive and open a PR
```

The commit is followed by the full pull request procedure, including checks on the final head and the structured body. The plan, findings and screenshots are linked from the Summary, the checks and security review go under How I verified, anything to configure gets its own section, and open questions go under Red flags. You get the PR URL.

### Ship one phase of a plan

```text
/ship project-archive phase 2
```

Each phase is its own commit. Review fixes may be follow-up commits and are listed in the findings' Fix results. One commit never mixes two plans.

## What to expect

- **It waits for the gates.** Nothing is committed before checks pass and review findings are fixed, accepted with a reason or put to you.
- **Staging is deliberate.** It stages explicit paths only, never `git add -A`, and leaves out secrets, local env files, reviewer probes, other sessions' files and build output.
- **One commit per plan.** The plan's main kind is the commit kind, and the body names the plan. It follows `/commit`'s staging rules.
- **Push and PR need your words.** A push, merge into the default branch, rebase or branch deletion happens only with your explicit authorisation for this run. An agent's message doesn't count.
- **Hooks run as usual.** It never uses `--no-verify` and never rewrites commits that aren't its own.

## Related

- [`/build`](build.md) to finish a plan before shipping it.
- [`/commit`](commit.md) for changes that aren't from a plan.
- [`/push`](push.md) and [`/create-pr`](create-pr.md) for the push and pull request procedures.
- The full procedure your agent follows: [`skills/ship`](../../skills/ship/SKILL.md).
