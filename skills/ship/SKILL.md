---
name: ship
description: Run when the user wants a finished plan or phase committed. Covers its gates, one commit per plan, and handing push and PR to `push` and `create-pr` only with authorisation.
argument-hint: "[plan name]"
disable-model-invocation: true
---

# Ship

Stages 11 and 13 of the pipeline in `create-plan`: one secure commit per plan, then a push and PR only when the user has authorised them. The commit waits for green checks and a resolved review.

`$ARGUMENTS` may name the plan.

## When to use

- A plan's checks pass and its findings are resolved; commit it.
- The user says "commit this plan", with or without "and push" or "and open a PR".
- Briefing the committer sub-agent.

Changes that aren't from a plan are committed with `commit`.

## References

| Reference | Read when |
| --- | --- |
| [references/roles/committer.md](references/roles/committer.md) | Briefing the committer, or packing the commit and opening the PR |

## 11. Commit, push and PR

- **One commit per plan** (or phase, or note). It never mixes two plans. Review fixes may be follow-up commits, listed in Fix results.
- **Staging and message:** follow `commit`'s staging rules and message format, with the plan's files as the scope. The subject is `<kind>: <message>` and the body names the plan. One commit per plan wins over splitting by kind: use the plan's main kind.
- **Push and PR only with the user's explicit authorisation for this run.** A push alone follows `push`. A PR follows `create-pr`: its procedure and its PR body format. The plan, findings and screenshots go into the body's Summary links; the checks and security review summary into How I verified; "What you must configure" into its own section; and the open questions into Red flags.

## Pre-merge checklist

- [ ] One commit per plan, staged by `commit`'s rules, in its `<kind>: <message>` format with the plan named in the body.
- [ ] Nothing pushed, merged into the default branch or deleted without the user's explicit authorisation.
- [ ] When pushed and open, the PR follows `create-pr`'s procedure and body format.
