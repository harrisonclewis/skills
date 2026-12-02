---
name: plan
description: Run when the user asks for a plan or hands over a feature idea to scope. Covers the plan template, lifecycle, indexed decisions with recommendations and the build queue.
argument-hint: "[feature name or request]"
disable-model-invocation: true
---

# Plan

Stages 2–3 of the pipeline, and the map for all five commands. Agents build fast and report confidently. The failures this workflow prevents come from that:
- **The wrong thing gets built**, because a decision was assumed: hence confirmed Decisions before code.
- **Work is graded by its own author**: hence the orchestrator reading the diff, and a reviewer who never sees the builder's summary.
- **The user comes back to 40 commits and no idea what was decided**: hence findings files and the `read/` folder.
- **Parallel lines collide**: hence worktrees with their own database, migration range and test budget.

Every rule in the five pipeline commands (`triage`, `plan`, `build`, `overnight`, `ship`) answers one of these.

It writes the plan and its index row, then puts the open questions to the user with a recommendation on each.

`$ARGUMENTS` may give the feature, the notes, or a plan name.

## When to use

- The user hands over a notes file, an idea, or "make a plan for X".
- Writing, confirming or closing a plan; picking the next plan to build.
- Adding a plan to the queue, or writing a feature folder.

## References

| Reference | Read when |
| --- | --- |
| [references/plan-template.md](references/plan-template.md) | Writing, confirming or closing a plan: the lifecycle, the full template, recording decisions, As built. |
| [references/plans-index.md](references/plans-index.md) | Adding a plan to the queue, choosing the next one, writing a feature folder, or using `future/`. |
| [references/roles/planner.md](references/roles/planner.md) | Briefing the planner sub-agent, or holding the question conversation. |

## The pipeline at a glance

| # | Stage | Who | Output | Gate to the next stage |
| --- | --- | --- | --- | --- |
| 1 | Intake | planner | triage table: every note routed | every note accounted for |
| 2 | Plan | planner | `.agents/plans/features/<name>.md`, index row | every template section present |
| 3 | Questions | planner, with the user | Decisions with recommendations | **confirmed by the user**, or auto mode with every default recorded |
| 4 | Line | orchestrator | worktree, branch, dev DB, migration range | none of this shared with another line |
| 5 | Build | builder | code, tests, docs, screenshots, draft findings | the builder's own checks pass |
| 6 | Diff check | orchestrator | notes back to the builder | the diff matches the plan |
| 7 | Security review | security reviewer (blind) | severity table | none |
| 8 | Fixes | builder | fix commits, replay tests | every High and Medium fixed, or put to the user; re-review if new security logic |
| 9 | Docs | docs updater | docs true, plan closed, links fixed | link check passes |
| 10 | Checks | orchestrator | exact counts | full suite green, one heavy run at a time |
| 11 | Commit | committer | one commit per plan (or phase) | packed securely |
| 12 | Report | orchestrator | findings complete, `read/` updated | none |
| 13 | Push, PR | committer | branch, PR URL | **only with the user's authorisation** |

This maps the user's own wishlist: a planning agent → a conversation that prompts with questions → confirm before build (or auto) → a new worktree → reviewer, security and docs-updater agents → secure commit packing and push → a PR. The "reviewer" in that list is stage 6, plus any extra blind reviewer you add.

The other skills name their stages: `triage` is stage 1, `build` is stages 5–10, `overnight` is stage 4 and the same loop across the queue, and `ship` is stages 11 and 13.

Owned elsewhere, and not repeated here:
- when a plan is required, reading docs first and recording decisions: `codebase/docs`;
- renames: `rename`;
- shared-machine etiquette, destructive actions and completion reports: `codebase/agent-etiquette`;
- test suites and e2e isolation: `testing/strategy`;
- the commands, env files and the local database: `codebase/dev-loop`, `production/env-files`, `testing/test-databases`;
- what the security reviewer checks against: `security/defaults`.

## 2. Plans: template and lifecycle

- **Lifecycle:** draft → questions asked → decisions confirmed (dated) → building (phase n of m) → implemented (dated) with **As built** → `git mv` to `implemented/`. Each state is written in the plan's Status line and its index row.
- **MUST** use the full template: [references/plan-template.md](references/plan-template.md). It keeps the user's own scope sections (**Overview** in their words, **Features**, **MVP**, **Optional**, **Future features**, **Security** with their notes quoted) alongside the engineering sections (**Why**, **Design**, **API and data changes**, **Tests**, **Docs**, **Decisions**, **Not included**).
- **Every section is present.** An empty one says `None.` and gives the reason, so "considered" can be told apart from "forgotten".
- **MVP is the cut line.** The builder builds the MVP plus any Optional items a Decision approved, and nothing else. Future features name where they'll go. Not included says what won't be built, and why.
- **Every Decision has a recommendation, its reason, and what the user would notice.** The user's own asks are marked "Decided (your note)", not asked again.
- **NEVER write code before the decisions are confirmed**, except in auto mode (`overnight`).
- **Re-read the plan, and recheck the tree, before building.** A plan describes the tree on the day it was written.
- **Large plans are built in phases**, each reviewed and committed on its own. The plan moves to `implemented/` only after the last phase.
- **Implemented plans, findings and `read/` notes are history.** Never rewrite them for later renames.

## 3. The plans index is the build queue

- `.agents/plans/README.md` holds one table: **`#` · Plan (link + a one-line summary naming the new tables, env vars, events and components) · Needs (plan numbers) · Status**.
- **The next plan to build** is the first row whose Needs have all shipped and whose decisions are confirmed.
- **Later plans are written with the names earlier plans introduce.** "How the open plans fit together" names the shared locks, components, payload owners and naming sources.
- Numbers never change, and shipped rows stay, with their date and any deviation ("implemented 2026-10-31, before plan 2").
- `.agents/plans/future/` holds bigger directions, with a **Starts after** column. A future plan moves into `features/` (and gets a number) once its decisions are confirmed and it's next.
- Large features get a folder with their own table (`A1`–`A14`) and "Rules every plan in this folder keeps".
- Details: [references/plans-index.md](references/plans-index.md).

## Pre-merge checklist

- [ ] The plan has every template section (`None.` with a reason where empty), and its index row has Needs and Status.
- [ ] Decisions were confirmed by the user and dated, or, in auto mode, each has a recorded default and the user's instruction is quoted in `questions.md`.
