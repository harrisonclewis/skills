---
title: /triage
description: "Turn raw notes into routed work: small changes, plans and questions."
order: 7
section: Commands
---

# /triage

`/triage` sorts raw notes into work, in the chat. It splits a notes file, a voice-to-text dump or a list of ideas into separate asks and routes each one to a notes batch, a new or existing plan, a future plan, a question back to you, or a declined item with the reason. Every note ends up somewhere you can see, and your notes file is never edited.

It is a conversation and nothing more: it writes no files. You talk the routing through, and when you're happy with it you run [`/create-plan`](create-plan.md) for the plans and [`/build`](build.md) for the small items.

## When to use it

- You have a notes file, a voice dump or a list of ideas to sort before anything is built.
- You hand over a single idea "for a plan" and want it routed first.
- A note needs routing because it mixes small tweaks with whole features or names that don't exist in the code.

Use something else when:

- Your notes are already sorted and you know what to plan: use [`/create-plan`](create-plan.md).
- You have a bug to fix: use [`/fix`](fix.md).
- Your agent has drifted from the rules: use [`/realign`](realign.md).

## How to run it

```text
/triage [notes text or notes file]
```

You can paste the notes after the command or give a file that holds them. It takes no options.

## Examples

### Sort a notes file

```text
/triage notes.md
```

You get a table in the chat before anything is planned or built:

| # | Your note (quoted, shortened) | Becomes | Notes |
| --- | --- | --- | --- |
| 1 | "rename Archive button on projects…" | notes batch | Small change within the existing design |
| 2 | "a plan for workspace billing…" | new plan: billing (plan only) | Decisions to confirm |
| 3 | "improve projects page…" (5 asks) | new plan: projects-page | Your 5 asks marked decided; 3 more decisions to confirm |
| 4 | "admin sign out button not danger variant" | notes batch | Read as: make Sign out plain in every menu. Only admin's? |

One long paragraph can become several items. Each item is routed to exactly one destination and the table shows what happens to it.

### Route a single idea

```text
/triage make a plan for exporting projects as CSV
```

The idea is routed as a new plan. Triage doesn't write it: you run `/create-plan` when you're ready, and that writes the plan and stops at its decisions. Building happens only when you ask for it, or when an auto-mode run such as [`/overnight`](overnight.md) sweeps it in.

### Handle a note that conflicts with a rule

You wrote: "on sign-up, say when an email is already registered". The rule is that a signed-out flow answers the same whether or not the account exists. Your agent adapts the note to the rule, so everyone will see the same text. The table's Notes column tells you what changed, and the plan or the build's findings record it later.

### Ask about an ambiguous note

A note says "admin logout button not danger variant". It could mean check it isn't, change admin's menu only, or change every account menu. Your agent picks the reading most consistent with the docs and asks "only admin's?" alongside the table, so you can correct it before anything is built.

## What to expect

- It writes no files, and never edits your notes file. It doesn't tick items off, reorder them or tidy them.
- Its questions are only about routing ("one plan or two?", "did you mean X or Y?"). Design questions such as the stack or the data model are asked later by `/create-plan`, with a recommendation on each.
- Small items go into a notes batch that `/build` builds together, with one commit per note so any one can be reverted alone.
- A note that is really a bug report is routed to [`/fix`](fix.md), or joins the notes batch if it is small.
- Names that don't exist in the code are mapped to the real ones in the table, so the plan starts from them.
- A request to "take a look" at similar pages is routed as a sweep item. The build does the sweep and its findings list every place it checked and changed.

## Related

- [`/create-plan`](create-plan.md) to turn a routed idea into a plan.
- [`/build`](build.md) to build a plan or a notes batch.
- [`/overnight`](overnight.md) to run the queue unattended.
- [`/fix`](fix.md) for a bug on its own.
- The full procedure your agent follows: [`skills/triage`](../../skills/triage/SKILL.md).
