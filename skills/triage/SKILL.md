---
name: triage
description: Run when the user hands over notes, ideas or a voice dump to sort. Covers a chat-only conversation that splits each ask into a notes batch, a plan or a question, and writes no files.
argument-hint: "[notes text or notes file]"
disable-model-invocation: true
---

# Triage

Stage 1 of the pipeline in `create-plan`. Raw notes are written fast and for the writer. They mix one-line UI tweaks with whole features, they use names that don't exist in the code, and they sometimes contradict written rules. Building them literally gets the wrong thing built. Ignoring part of them breaks trust. **Every note ends up somewhere visible, and the user can see where.**

Triage is a **conversation in the chat, and nothing else.** It writes no files: no plans, no findings, no `read/` folder, no triage file. The plan is written by `create-plan`, and the user starts that when they are ready. Triage only agrees, with the user, what each note is.

`$ARGUMENTS` may give the notes themselves or a file holding them. Read a file; never change it.

## When to use

- The user hands over a notes file, a voice-to-text dump, a list of ideas, or a single idea "for a plan".
- A note needs routing before anything is planned or built.

## The flow

1. **Read** the notes, and skim the code and docs read-only where a note names something you need to map (rule 7).
2. **Show the routing table** in the chat (below). Put any questions after it.
3. **Talk it through.** The user corrects a row, answers a question, merges or splits items. Update the table in the chat and show it again when it changes.
4. **Hand off.** When the user is happy with the routing, say what to run next and stop: `/create-plan` for the plans, `/build` for the notes batch. Never start either yourself.

Don't write a file at any step, not even a scratch copy of the table. The conversation is the record. `create-plan` reads the agreed table from it.

## The rules

1. **NEVER edit the user's notes file, and never create one.** It is their scratchpad and their record of what they asked for. Don't tick items off, reorder them or "tidy" them.
2. **Split before you sort.** One paragraph often holds several asks. "Improve the events page, add graphs, multi-select filter with groups, date range in one dropdown, a Filters dialog with badges" is five items. Each gets its own row.
3. **Route each item to exactly one destination:**

| Destination | When | Example |
| --- | --- | --- |
| **Notes batch** (no plan) | A small fix or change within the existing design. No new table, endpoint family, dependency or security change | "Make 'Forgot password' sit under the password input"; "remove Refresh buttons" |
| **New plan** | Anything that needs a plan (`codebase/docs`) | "Terms of service and privacy policy from Markdown files, an env setting, a checkbox on sign-up" |
| **Existing open plan** | It extends or changes a plan not yet built | A filter request for a page whose redesign plan is still a draft |
| **A future plan, or "Later, not planned yet"** | A direction, not a feature for now | "Getting started progress card in the sidebar" |
| **A question back** | It can't be routed without the user | Two readings that lead to different builds |
| **Declined, with the reason** | It conflicts with a security rule and can't be adapted | Rare. Prefer adapting (rule 5) |

   When several items belong to one new plan, group them under one plan name in the table, and propose the split into plans when there are more than one. Suggest names; the user can rename them.
4. **Ask only what routing needs.** "Is this one plan or two?", "do you want this now or later?", "did you mean X or Y?" are routing questions. The stack, the data model, the names of tables and the design of a feature are the plan's **Decisions**, asked later by `create-plan` with a recommendation on each. Don't ask them here, and don't recommend a stack or a design. If a note leaves the platform or the approach open, the row says "Decisions in the plan" and moves on.
5. **A note that conflicts with a written rule is adapted to the rule, and the table says so.** Put the adaptation in the row's Notes column. Examples:
   - The note "a modal: resend, plus 'your email might be blocked'". The rule: never reveal that an address is blocked (that would allow enumeration; see `accounts/enumeration`). Adapted: the same text for **everyone**, never only for blocked addresses.
   - The note "a [Resend] button". The rule: button labels say what happens. Adapted: **Resend code**.
   - The note "remove refresh buttons". The rule: a failed load offers Retry. Adapted: Refresh removed, Retry on failure kept.

   The plan's Decisions, or the build's findings, record it later, from what the table says.
6. **An ambiguous note gets the reading most consistent with the docs, and an explicit check.** State your reading in the row and ask "tell me if you only wanted X". Example: "admin logout button not danger variant" could mean "check it isn't", "change admin's only", or "change every account menu". Sign out isn't destructive, so the table reads "change every account menu", and asks "only admin's?".
7. **Names in notes are mapped to real names.** A note's example ("event groups like `admin.read`") may name things that don't exist. Show the real names (`auth.*`, `auth.mfa.*`) in the row, so the plan starts from them.
8. **"Not sure if other pages have the same issue, take a look"** is a request to sweep. Route it as a notes-batch item that says "sweep: <what to look for>". The sweep itself happens in the build, where its list of places checked goes in the findings.
9. **A note that's really a bug report** (a NUL byte answering 500) is routed to `/fix` for the bug, or joins the notes batch if it is small. Say which.
10. **"Make a plan for X" is not "build X".** The row says "new plan (plan only)". Triage never builds, and never writes the plan.

## The notes batch

Small items are built together by `/build`, on one line (often their own worktree), with **one commit per note**, so any one of them can be reverted without the others. `/build` writes the per-note findings table and runs its full loop (diff check, blind security review, checks, screenshots). Triage only names which items are in the batch.

## The routing table

Show it in the chat, before any planning or building:

```markdown
| # | Your note (quoted, shortened) | Becomes | Notes |
| --- | --- | --- | --- |
| 1 | "email block inside a modal…" | notes batch | Same text for everyone (rule: never reveal a block) |
| 2 | "a plan for terms of service & privacy policy…" | new plan: policies (plan only) | Decisions in the plan |
| 3 | "improve UI on events page…" (5 asks) | new plan: events-page | Your 5 asks, to be marked decided in the plan |
| 4 | "admin logout button not danger variant" | notes batch | Read as: make Sign out plain everywhere. Only admin's? |
```

Under the table, list the questions back, numbered, each with your recommended answer first. Then the hand-off line, for example: "When the routing looks right, run `/create-plan policies` and `/create-plan events-page`, then `/build` for the notes batch."

## Pre-merge checklist

- [ ] Every note from the user is a row in the table, and their notes file is untouched.
- [ ] No file was created or changed by the triage, and the table was shown in the chat.
- [ ] The only questions asked were routing questions, and the reply ended with what to run next.
