---
name: review
description: Run when the user asks to review a change or check their work, without naming which check. Covers choosing and running review-plan, review-ui and audit, with their flags, and one summary.
argument-hint: "[plan|ui|audit] [--fix] [--changes [base]] [target]"
disable-model-invocation: true
---

# Review

One entry point for the three checks that follow a build: `review-plan` (was the plan really built?), `review-ui` (does every state of the interface hold up?) and `audit` (does the code follow the skills, and what else is wrong?). It picks the checks, passes the arguments through and ends with one summary. It adds no checks of its own: **each check's own skill is the procedure**, so read it and follow it in full.

`$ARGUMENTS`:
- **Empty:** review the current change (section 1).
- **`plan`**, **`ui`** or **`audit`** first: run only that check. The rest of the arguments are that check's own (`/review plan 2 --fix`, `/review ui settings page`, `/review audit http`).
- **`--fix`**: passed to `review-plan` and `audit`, which fix confirmed gaps in the working tree. `review-ui` reports only, so a UI finding is handed to the skill that owns it. Only the exact flag switches fixing on.
- **`--changes [base]`**: scopes `audit` to what changed since `base`, and tells the other checks which diff to use. Default `base`: everything not yet on the default branch. `--changes HEAD` is uncommitted work only.
- **Anything else** (a plan name, a phase, a component, an area) goes to the check it fits. If it could fit two, ask.

## When to use

- After a build, or a chat-driven change, when the user wants it checked and doesn't care which check does it.
- Before `/ship` or `/create-pr`.
- To run one check with a shorter name: `/review ui`, `/review plan`.

For one check and its full options, `review-plan`, `review-ui` and `audit` can still be run on their own.

## 1. Choosing the checks

With no `plan`, `ui` or `audit` given, look at the change first (`git diff` against `base`, plus uncommitted work), then run the checks that apply, in this order:

| Check | Runs when |
| --- | --- |
| `review-plan` | The change belongs to a plan: a phase marked building or just implemented, a plan commit, or a plan the user names |
| `review-ui` | The diff touches components, pages, styles or templates |
| `audit --changes` | Always, unless the user asked for a whole-project `audit` |

State the choice in one line before running ("Reviewing this branch: the events-page plan, the UI change, and a changes audit") and run it without asking. Ask only when the scope is genuinely ambiguous (two plans could be the one just built).

## 2. Running them

1. **One check at a time.** Heavy runs go one at a time (`codebase/agent-etiquette`). Each check keeps its own gates, its own report location and its own rules, including a blind verifier for `review-plan` and the read-only rule for `audit`.
2. **Don't merge the reports.** `audit` still writes its folder under `.agents/audits/`, `review-plan` and `review-ui` still answer in the chat. This command doesn't create files of its own.
3. **`--fix` runs after the review, per check.** If `--fix` was passed and both `review-plan` and `audit` found gaps, fix and re-check them one after the other, never in parallel.
4. **A check that can't run says why and is skipped**, not guessed at: no browser for `review-ui`, no plan found for `review-plan`. Never report a check as done that wasn't.

## 3. The summary

End with one table in the chat, then the next step:

```markdown
| Check | Scope | Result | Details |
| --- | --- | --- | --- |
| review-plan | events-page, phase 02 | 1 gap, 0 fixed | in the chat above |
| review-ui | events page | 2 states broken at 375 px | in the chat above |
| audit --changes | 14 files vs main | 1 High, 2 Low | `.agents/audits/2026-12-17-changes/` |
```

**The reply always ends with the same last line, so the user knows how to fix:** "To fix the confirmed gaps, run `/review --fix`." Above it, one line on the other way on: carry on to `/commit` or `/ship` and leave them. Say which findings `--fix` would touch. When nothing was found, the last line reads "Nothing to fix now; `/review --fix` fixes confirmed gaps if a later review finds any." Never run `--fix` unasked, and never put anything after this line.

## Pre-merge checklist

- [ ] Every check that ran followed its own skill in full, and the summary names each one's scope and where its report is.
- [ ] A skipped check says why.
- [ ] `--fix` was used only when the exact flag was given, and the reply's last line tells the user about `/review --fix`.
- [ ] No file was created by `/review` itself.
