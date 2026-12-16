---
title: Codebase
description: Keep a codebase's structure, names, checks, dev loop, CI and docs true and consistent.
order: 10
section: Skills
---

# Codebase

`codebase` covers how a project is organised and looked after: where files live, what things are called, checks that keep names and layout in line, the commands for development and CI, docs, and working safely on a shared machine.

Use it to get a codebase where a new file has an obvious place and name, checks catch drift in CI, docs stay true to the code, and agents do not disturb other people's work.

## When your agent uses it

Your agent loads `codebase` by itself when it creates or moves files, adds a script, check or CI step, changes docs, or before a heavy or destructive run.

To ask for it directly, name it in your prompt:

```text
/codebase add a comments module to the projects API
```

## What's inside

| Part | Use it for |
| --- | --- |
| [structure](#structure) | Where code goes and what may import what |
| [naming](#naming) | One set of names for routes, pages, permissions, events and limits |
| [convention-checks](#convention-checks) | Checks written as tests, and comment style |
| [dev-loop](#dev-loop) | One command surface, the dev stack and safe operator commands |
| [ci](#ci) | A CI pipeline that runs the same commands as a laptop |
| [docs](#docs) | Internal docs, plans and dated decisions |
| [public-docs](#public-docs) | User-facing docs kept true to the app |
| [agent-etiquette](#agent-etiquette) | Shared machines, heavy runs and honest reports |

### structure

Decides where code goes and what may import what, with one route list and a separate bundle for admin screens.

**Ask for**

```text
Add comments under projects. Where should the files go?
```

**What you get**

Every API route is declared in one registry file with its guards visible on the same line. One controller file per resource sits in the area matching its URL, and areas never import each other. SQL lives only in the data layer and HTTP calls only in the API client. A component file exists only when two or more pages use it.

### naming

Gives routes, pages, client calls, permissions, events and rate limits one shared vocabulary, so one name tells you the next.

**Ask for**

```text
Add an endpoint to rename a project
```

```text
Name the permission and event for archiving a workspace
```

**What you get**

API actions are `index`, `show`, `store`, `update` and `destroy`, and `update` is always `PATCH`. Paths are plural (`/projects`), page folders singular (`pages/project/`) and path parameters named after the resource (`[project]`, never `[id]`). A permission reads `project.update`, its event `project.updated`, and a limit `project:per-user`. Deleting is a confirmation dialog calling `projects.destroy`, never a page.

### convention-checks

Turns naming and structure rules into ordinary tests that fail the build, and keeps declaration lists and comments in one style.

**Ask for**

```text
Add a check that every route declares a permission
```

```text
The naming check fails on my new route. Fix it
```

**What you get**

A new check is a pure function, a table test of names it accepts and refuses, a run over the real code, an exception list with reasons, and a row in `docs/checks.md`. It is watched failing first. A failure is fixed by renaming the code, not loosening the check. Comments are line comments that start with the name and say why.

### dev-loop

Gives every routine task one named command that works the same on a laptop and in CI, starts the whole dev stack with one command, and guards data changes.

**Ask for**

```text
Set up make targets for a new project
```

```text
Our tests ran against the development database. Stop that happening
```

**What you get**

One target per routine action, such as `make dev`, `make test`, `make check`, `make build` and `make db`. `make dev` checks ports first and starts every process in one terminal; if one dies, all stop. Local ports bind to `127.0.0.1`, images are pinned and services have healthchecks. Commands that delete or rewrite data preview unless confirmed with `CONFIRM=1`, and refuse production where that makes no sense.

### ci

Runs the same commands as your laptop on a clean checkout, fails on every check, and keeps workflows safe with limited permissions.

**Ask for**

```text
Write a CI workflow for this app
```

```text
It passes locally but fails in CI. Fix it
```

**What you get**

CI calls the same targets as a laptop, such as `make install`, `make test check build` and `make test-e2e`, with no `continue-on-error` and no retries hiding flakes. Test settings come from `.env.testing`. Third-party actions are pinned to a full commit SHA and each job gets only the permissions it needs. On failure, traces, screenshots and videos are uploaded.

### docs

Keeps internal docs for each area true to the code and records plans and dated decisions before big changes.

**Ask for**

```text
Add a doc for the new billing package
```

```text
Write a plan for adding comments to projects
```

**What you get**

Before the first edit, the agent reads the docs for every area the change touches. Docs the change makes untrue are updated in the same change, with new docs added to the index. A plan folder in `.agents/plans/features/<name>/` is written and its decisions confirmed by you before a new feature, table, package, endpoint family, dependency or security change. When a doc and the code disagree, the agent stops and asks.

### public-docs

Keeps the app's user-facing docs in step with what ships, in plain Markdown, without exposing internals.

**Ask for**

```text
Update the docs for the new CSV export
```

```text
Run /docs public
```

**What you get**

Any change to what users see, do or hit updates its public page in the same change. Pages use plain Markdown with `title`, `description` and `order` frontmatter, plus one `_nav.md` for sections and order, and task-based headings in the second person. No admin paths, internal hostnames, table names or security mechanics appear. A `/docs public` run reports missing, stale and leaked pages before editing.

### agent-etiquette

Sets rules for working on a shared machine: never stop someone else's process, run heavy jobs carefully, keep scope to the request and report honestly.

**Ask for**

```text
Run the full test suite and e2e tests
```

**What you get**

The agent never stops or reuses a process, server or container it did not start, and checks what is running before a heavy run. Pushing, deploying, deleting data or sending email waits for your explicit go-ahead. Untracked files are left alone. The final report lists what changed, checks run and results, docs updated, and anything not verified.

## Related

- [Testing](testing.md) for test strategy and database setup.
- [Backend](backend.md) for API and database rules.
- [Frontend](frontend.md) for page and component layout.
- [Production](production.md) for configuration and deployment.
- [`/map`](../commands/map.md) to write the project rules that route agents to these skills.
- [`/docs`](../commands/docs.md) to check and sync internal and public docs.
- The full rules your agent follows: [`skills/codebase`](../../skills/codebase/SKILL.md).
