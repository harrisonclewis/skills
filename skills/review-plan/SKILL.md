---
name: review-plan
description: Run when the user asks whether a plan or one of its phases was really built. Covers a blind check, evidence per item, verified gaps, --fix and a chat-only verdict.
argument-hint: "[--fix] [plan name, number or path] [phase]"
disable-model-invocation: true
---

# Review plan

Checks whether a plan, or one phase of it, is really in the current tree. `build` runs a plan's Goals, but the session doing so also briefed the builder; `audit` checks code against the skills and `review-ui` checks only the interface. This command gives the check to a fresh agent that sees the plan as written, not the builder's account.

`$ARGUMENTS`:
- **Empty:** the most recently built phase, from the plans index, phase Status lines or recent plan commits. If that is ambiguous, ask.
- **A plan name, number or path:** `.agents/plans/README.md` row number, the plan folder name (in `features/` or `features/implemented/`), or a path to a plan file. Without a phase, checks the whole plan.
- **A phase:** a phase name or number, such as `phase 2` or `02-sign-in`. Checks only that phase.
- **`--fix`**, alone or before a scope: fixes confirmed unrecorded gaps in the working tree, then re-checks (section 4). Only the exact flag switches this on.
- **Any plan file works.** For a plan not in `create-plan` format, extract its requirements into a numbered list in the temporary copy first.

## When to use

- After `build`, to learn whether the plan or phase was really put in place.
- When a plan was built by another session or came from outside `create-plan`.
- To check one phase again without rebuilding it, or to fix confirmed gaps with `--fix`.

## References

| Reference | Read when |
| --- | --- |
| [references/roles/verifier.md](references/roles/verifier.md) | Briefing the verifier, or checking the plan yourself when there are no sub-agents |

## 1. The blind check

1. **Resolve the scope.** Find the plan and phase or whole plan. For an empty argument, find the most recently built phase; if more than one could be it, ask.
2. **Prepare the copy.** Copy the plan's README and every phase file to a temporary folder outside the tree (`$TMPDIR`). With a script, so you don't read what you strip, remove every Status line, the Phases table's Status column, Goal tick marks (`- [x]` becomes `- [ ]`), waivers and `## As built` sections. Tell the verifier which phases are not built yet so it can report them as "not built yet", never as gaps.
3. **Brief a fresh agent** with [references/roles/verifier.md](references/roles/verifier.md), the temporary copy, the repository tree and the commit range if known. **NEVER** give it the original plan folder, `findings.md`, `read/` notes, the builder's summary or your opinion of the code.
   - For a many-phase plan, one verifier per phase may read in parallel; heavy test runs go one at a time (`codebase/agent-etiquette`).
   - Without sub-agents, check it yourself and label the result **self-verified**.
4. **Wait for the verifier's report.** Only then read `As built`, the findings and any waivers, and mark each difference recorded or unrecorded. A recorded deviation or waiver is not a gap.
   - Re-check every **Missing**, **Partial** and **Different** item yourself before reporting it as a gap. An **unplanned extra** is listed separately; never remove it through `--fix`.
   - Judge the current tree: something a later phase deliberately changed is not a gap. A phase not built yet is reported as "not built yet".

## 2. What it checks

Every MVP feature, approved Optional item, confirmed Decision, API and data change, Security control, test, doc and Goal; the README's **Rules every phase keeps**; and the plan's own **Goals** when verifying the whole plan. For one phase, check that phase's sections plus the README decisions and rules that span every phase. Look for anything built that the plan didn't ask for and list it under unplanned extras.

## 3. Results and evidence

Give every item one result, with evidence (`file:line`, or a command and its output):

| Result | Meaning |
| --- | --- |
| **Done** | Behaviour traced from entry point to effect, or run. A matching name, a file existing, a ticked Goal or a test's title is not evidence. A Goal is Done only if it was run. |
| **Partial** | Part of the requirement is present or working; the rest is missing or differs. |
| **Missing** | The requirement is not there. |
| **Different** | Built, but not the way the plan says. |
| **Couldn't check** | Couldn't run or reach it safely; give the exact command or step for the user. |

Run only against local and test instances, never production or data that matters (`codebase/agent-etiquette`). A Goal whose command is destructive there becomes **Couldn't check**.

## 4. `--fix`: fix confirmed gaps

- A builder (`build`'s builder role) fixes the confirmed unrecorded gaps in the working tree, each with tests (`testing/strategy`). Then a fresh verifier checks again. At most two fix-and-verify rounds, then report what remains.
- A builder never removes extras and never builds unbuilt phases. If it's unclear whether the plan or the code is right, ask the user.
- **NEVER** commit, push, deploy, tick a Goal, edit the plan or loosen a check. A fix that adds security logic gets `build`'s blind security review.

## 5. Report

Chat only. Verdict first: **in place**, **in place except what couldn't be checked**, or **not in place: N gaps** (N confirmed unrecorded gaps). When phases aren't built yet, the verdict names them ("phases 01–02 in place; 03 not built yet"), so a half-built plan never reads as finished. Then gaps, couldn't check with the exact command or step, unplanned extras, and a count of Done.

Without `--fix`, nothing in the repository changes: no code, no ticks, no plan edits.

## Pre-merge checklist

- [ ] The verifier was fresh and saw a stripped temporary plan copy, never the findings, As built, waivers or builder's summary; without sub-agents the result says self-verified.
- [ ] Every item has one result and evidence; every Goal is Done only because it was run.
- [ ] As built, findings and waivers were read only after the verifier reported; every gap was re-checked; recorded deviations and waivers are not gaps.
- [ ] Later-phase changes and unbuilt phases are not gaps; unplanned extras are listed separately.
- [ ] The report is chat only, and without `--fix` the repository changed nothing.
- [ ] With `--fix`: at most two rounds, each re-checked by a fresh verifier, with tests, a blind security review for new security logic, no commit, push, deploy, Goal tick, plan edit or loosened check, and no extra removed or unbuilt phase built.
