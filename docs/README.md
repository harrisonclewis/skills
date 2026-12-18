---
title: Documentation
description: What each skill and command does, when to use it, and examples to copy.
order: 1
---

# Documentation

There are two kinds of page here:

- **Skills** are knowledge. Your agent loads the right one by itself when it works on something the skill covers.
- **Commands** are jobs. They run only when you ask.

New here? [Install the skills](../README.md#install-or-update) first, then work as you normally would.

## Which one do I need?

| You want to | Use |
| --- | --- |
| Make a small change | Nothing special. Ask your agent, and the right skills load by themselves. |
| Fix a bug | [`/fix`](commands/fix.md) |
| Build something bigger | [`/create-plan`](commands/create-plan.md), then [`/build`](commands/build.md) |
| Sort out a pile of notes and ideas | [`/triage`](commands/triage.md) |
| Check an app you already have | [`/audit`](commands/audit.md) |
| Check a change before it goes out | [`/review`](commands/review.md) |
| Check that a built plan or phase was really put in place | [`/review-plan`](commands/review-plan.md) |
| Commit, push or open a pull request | [`/commit`](commands/commit.md), [`/push`](commands/push.md) or [`/create-pr`](commands/create-pr.md) |
| Get an agent that's ignoring the rules back on track | [`/realign`](commands/realign.md) |

## How to run one

In an agent with slash commands, type the name and anything you want to add:

```text
/fix the search filter resets when the page reloads
```

In an agent without them, ask in words: "run the fix skill on the search filter resetting when the page reloads".

## Skills

| Skill | Covers |
| --- | --- |
| [Backend](skills/backend.md) | Endpoints, lists, database changes and audit events |
| [Accounts](skills/accounts.md) | Sign-up, sign-in, password resets, invitations and API keys |
| [Security](skills/security.md) | Safe defaults, permissions, rate limits, privacy and admin consoles |
| [AI features](skills/ai-features.md) | Chat, agents, RAG and tool calling in your app |
| [Production](skills/production.md) | Configuration, logging, alerts, deploys, email and serving the site |
| [Frontend](skills/frontend.md) | Loading data, forms, lists, routing and showing secrets safely |
| [SEO](skills/seo.md) | Getting public pages crawled, indexed and measured |
| [Design](skills/design.md) | Colour, type, layout, motion, gestures, phones, accessibility and wording |
| [Testing](skills/testing.md) | What to test, and how to build each kind of test |
| [Codebase](skills/codebase.md) | Structure, naming, checks, CI, docs and shared machines |

## Commands

### Set up and keep current

| Command | What it does |
| --- | --- |
| [`/update-skills`](commands/update-skills.md) | Install the skills, or update them |
| [`/map`](commands/map.md) | Connect the skills to your project's folders |
| [`/docs`](commands/docs.md) | Set up your project's docs, or bring them up to date |
| [`/audit`](commands/audit.md) | Check your app, or one change, against the skills |
| [`/review`](commands/review.md) | Check a change: plan, UI and audit reviews in one |
| [`/realign`](commands/realign.md) | Get a long session back on the rules |

### Plan and build

| Command | What it does |
| --- | --- |
| [`/triage`](commands/triage.md) | Turn raw notes into sorted work |
| [`/create-plan`](commands/create-plan.md) | Plan a feature and agree the decisions before any code |
| [`/build`](commands/build.md) | Build a plan, with reviews and checks |
| [`/overnight`](commands/overnight.md) | Build a queue of plans while you're away |
| [`/review-plan`](commands/review-plan.md) | Check a plan or phase was really built, with evidence |
| [`/fix`](commands/fix.md) | Fix one bug, starting with a failing test |
| [`/rename-code`](commands/rename-code.md) | Rename a symbol, a route or the whole product |
| [`/review-ui`](commands/review-ui.md) | Check every state of a UI change in a browser |

### Commit and release

| Command | What it does |
| --- | --- |
| [`/commit`](commands/commit.md) | Commit your changes, or just one feature |
| [`/push`](commands/push.md) | Push the current branch safely |
| [`/ship`](commands/ship.md) | Commit a finished plan |
| [`/create-pr`](commands/create-pr.md) | Open a pull request that's easy to review |
| [`/release`](commands/release.md) | Publish a version with proper release notes |

### When something breaks

| Command | What it does |
| --- | --- |
| [`/incident`](commands/incident.md) | Work through a live attack, leak or outage |
