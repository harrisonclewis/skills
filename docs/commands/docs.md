---
title: /docs
description: Set up your internal or public docs, or bring them back in line with the code.
order: 3
section: Commands
---

# /docs

`/docs` sets up a project's docs and brings them back in line with the code. It covers both internal docs, which developers and agents read in `docs/`, and public docs, which your users and API consumers read. It reports every difference and waits for your OK before writing anything.

## When to use it

- The project has no `docs/` folder or index, or `AGENTS.md` has no doc table.
- The docs and the code have drifted: an area moved, a rule changed, or a feature shipped without its page.
- You're about to release, or have just made a large change.

Use something else when:

- You're making an ordinary change and need just that feature's docs updated. The `codebase` skill covers that during the change; see [Codebase](../skills/codebase.md).
- You're writing a plan: use [`/create-plan`](create-plan.md).
- Your folder rules are out of date: use [`/map`](map.md).

## How to run it

```text
/docs [internal|public] [--check]
```

| Option | What it does |
| --- | --- |
| nothing | Works on internal and public docs, whichever the project has |
| `internal` | Internal docs only |
| `public` | Public docs only |
| `--check` | Reports every finding and writes nothing |

## Examples

### Set up internal docs

```text
/docs internal
```

When `docs/` or its index is missing, your agent reads the code for every area in `.ai/rules/index.md` and proposes a file list. That is `docs/README.md` as the index, one short summary for each area covering how it works, the rules and the pitfalls, and a doc table in `AGENTS.md` (`Doc | Covers`) placed outside the skills' managed block. Nothing is written until you say yes.

### Check both kinds of docs

```text
/docs --check
```

Your agent reports what it finds and stops. For internal docs the findings are stale docs, missing docs, orphaned docs and dead links. For public docs they are missing pages, stale pages and pages that leak internals. Each finding says what it proposes to add, change or remove.

### Sync public docs

```text
/docs public
```

Your agent reads the public docs folder from `.ai/rules/public-docs.md`. If there is no rule or folder, it asks where public docs should live and records your answer there. If you say none, it skips public docs and tells you. Otherwise it lists what users can do in the app and compares that with the pages, then shows the missing, stale and leaked pages before editing. It updates the pages and `_nav.md`, the file that controls the site's sections and order.

## What to expect

- You see the file list or the finding lists before any edit, and it waits for your OK.
- When a doc and the code disagree, it doesn't pick a side. It says which doc, which code and what it proposes, and asks you.
- It never documents anything unshipped, and never invents a feature or rule to fill a gap. A missing doc is better than a page describing something the app doesn't do.
- It never puts an internal page in the public folder. Public pages carry frontmatter, appear in `_nav.md`, use relative links and contain no internals.
- `--check` writes nothing.
- It never commits, pushes or deploys.
- It closes with a short report of what it added, changed and removed, what was already true, what it couldn't verify, and any feature left for you to decide is public.

## Related

- [`/map`](map.md) to connect your project's folders to the skills.
- [`/create-plan`](create-plan.md) to plan a feature and agree its decisions.
- [Codebase](../skills/codebase.md) for the doc rules your agent uses during ordinary changes.
- [`/audit`](audit.md) to check the app against the skills.
- The full procedure your agent follows: [`skills/docs`](../../skills/docs/SKILL.md).
