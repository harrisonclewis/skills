---
title: /audit
description: Check your app, or one change, against the installed skills and get a fix plan.
order: 4
section: Commands
---

# /audit

`/audit` checks an existing codebase against the skills its rules route to, looks for bugs no checklist names, and writes each verified issue to a dated folder under `.agents/audits/`. It turns the issues into a phased fix plan for [`/build`](build.md). The audit itself changes no code.

## When to use it

- You've just installed the skills in an app that already has code.
- You want to catch drift before a release or after a large merge.
- One area or skill changed and you want it checked: `/audit http`.
- You want a quick pass over a recent change: `/audit --changes`.

Use something else when:

- Your agent drifted from the rules during a session and you want a fast correction: use [`/realign`](realign.md).
- You only need the project's folder rules checked: use [`/map --check`](map.md).
- You're fixing one bug: use [`/fix`](fix.md).

## How to run it

```text
/audit [--fix] [--changes [base]] [area or skill name]
```

| Option | What it does |
| --- | --- |
| nothing | Audits the whole project, then stops at the fix plan |
| `http` or another area | Audits only that area; the report says it is partial |
| `accounts/enumeration` | Audits every area whose rule names that skill |
| `--fix` | Accepts every recommendation and builds the plan unattended |
| `--changes` | Everything not on your default branch yet, plus uncommitted work |
| `--changes HEAD` | Uncommitted work only |
| `--changes main` | What changed since that git ref |

`--fix` works alone or before a scope, as in `/audit --fix` or `/audit --fix http`. Only the exact flag switches it on; an area or skill name never does. It combines with `--changes`, as in `/audit --fix --changes`.

## Examples

### Audit the whole app

```text
/audit
```

Your agent reads `.ai/rules/index.md`, loads the skills each area names, checks the code, hunts for logic and abuse cases, and verifies its findings. It writes `.agents/audits/2026-12-16/` with `README.md`, one file per issue in `issues/`, and a phased plan in `plan/`. It reports counts by severity, the five issues that matter most, what drifted since the last audit, and the checks and decisions waiting for you.

### Audit one area

```text
/audit http
```

This checks only the `http` area, its rule file and the skills it names. The README marks the audit as partial, so you know the rest of the project wasn't covered.

### Audit a change before shipping

```text
/audit --changes
```

This checks only what changed, reading the diff and its direct callers and callees. It writes `.agents/audits/2026-12-16-changes/` with `README.md` and `issues/`, and no plan folder. Findings must involve the changed lines or what they newly expose. Nearby pre-existing problems go under "Seen outside the change". The report suggests `/audit --fix --changes` or fixing and running it again.

### Build the fixes unattended

```text
/audit --fix
```

Your agent records your instruction and date at the top of `read/questions.md` in the audit folder. It accepts every decision as recommended, builds the plan phase by phase with `/build`'s loop and security review, and commits each phase. It never pushes, opens a PR, deploys or deletes data. Then it re-audits the scope once.

With `--fix --changes`, fixes stay in your working tree and nothing is committed. Each fix gets a regression test; security logic gets a blind review.

## What to expect

- Unless you pass `--fix`, the audit is read-only. Everything it writes stays in its folder under `.agents/audits/`.
- Each lead ends as confirmed with `file:line` evidence, needs validation with no severity, or rejected with the reason. Confirmed issues are rated Critical, High, Medium, Low or Nit.
- A needs-validation issue names the missing fact and a safe check you can do. A convention that weakens a security rule is reported as "Your call". Both are listed in the README and plan for you to settle.
- If `.ai/rules/index.md` is missing, it stops and asks you to run `/map`.
- Issue files describe real bugs in detail. If `.agents/audits/` isn't gitignored, the report recommends ignoring it in a public repository; it doesn't change `.gitignore`.
- An accepted deviation is recorded below the matching rule's block with the date and reason, and later audits skip it.

## Related

- [`/map`](map.md) to connect your project's folders to the rules.
- [`/build`](build.md) to work through a plan with reviews and checks.
- [`/create-plan`](create-plan.md) for the plan format the audit uses.
- [`/ship`](ship.md) to commit a finished plan.
- [`/realign`](realign.md) to correct drift within a session.
- The full procedure your agent follows: [`skills/audit`](../../skills/audit/SKILL.md).
