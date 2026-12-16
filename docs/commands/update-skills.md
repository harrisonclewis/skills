---
title: /update-skills
description: Install the skills for the first time, or update them to the latest version.
order: 1
section: Commands
---

# /update-skills

`/update-skills` installs the skills and rules in a project, or updates them to the latest version. It copies the skills your agent will use, writes `.ai/skills.json` to record what it installed, runs `/map`, and reports every file it changed. It never commits.

## When to use it

- You're installing the skills in a project for the first time.
- You want the latest version of the skills you installed earlier.
- You want to add or remove an optional bundle.

Use something else when:

- Only your project's folder rules are out of date: use [`/map`](map.md).
- Your docs no longer match the app: use [`/docs`](docs.md).
- You've just installed the skills in an existing app and want it checked: use [`/audit`](audit.md).

## How to run it

For the first install, paste the prompt from the README into your coding agent from the root of your project:

```text
Install or update the skills and rules from https://github.com/harrisonclewis/skills in this project: shallow-clone it to a temp folder and follow skills/update-skills/SKILL.md from the clone. Don't commit anything.
```

After that, run:

```text
/update-skills
```

It takes no options. Both forms run the same procedure from a fresh clone of the repository.

The foundation is always installed: `codebase`, `security`, `production`, `testing`, and every command. The optional bundles are:

| Bundle | Skills |
| --- | --- |
| Backend and API (`backend`) | `backend`, `accounts` |
| UI (`ui`) | `frontend`, `design` |
| AI features (`ai-features`) | `ai-features` |
| SEO (`seo`) | `seo` |

## Examples

### Install for the first time

Paste the prompt above. Your agent clones the repository to a temp folder and asks once, in one message:

- Which coding agents you use. Claude Code, Codex and OpenCode are always offered, plus any other agent it finds installed.
- Whether the skills go in this project or your home folder.
- Which bundles to install. A bundle your project looks like it needs is pre-ticked, and an empty or new repository has All pre-ticked.
- Whether to switch from another install method it found.

Skills go in `.claude/skills` for Claude Code, and `.agents/skills` for Codex and OpenCode. In your home folder they go in `~/.claude/skills` and `~/.agents/skills`. The run ends with a report of the files changed and suggests `/audit`.

### Update to the latest version

```text
/update-skills
```

It reuses the agents, scope and bundles from `.ai/skills.json`. It asks "Do you want to install any additional skills?" with your installed bundles ticked. If you just confirm, it keeps your selection. It replaces the folders of your selected skills, installs any new skills added to them, and lists the bundles and skills added, removed or changed.

### Add a bundle later

```text
/update-skills
```

Tick SEO in the bundle question. Your agent copies the `seo` skill, updates `bundles` and `skills` in `.ai/skills.json`, runs `/map`, and reports the new files and what changed.

## What to expect

- On a first install it asks once, in one message, and waits for your answers. On an update it asks the bundle question unless all four bundles are already installed, and then says so in the report.
- It records the commit SHA it installed in `.ai/skills.json`, along with `source`, `agents`, `scope`, `bundles` and `skills`. Anything else already in that file is kept.
- It never commits. It never writes outside the chosen skills folders, `.ai/skills.json` and what `/map` writes.
- It never touches other skills in those folders, and keeps a skill that is a symlink into another skills folder.
- It removes a skill folder only when `.ai/skills.json` lists it and it is no longer selected or no longer exists upstream.
- It warns you about any changed file that git ignores, because your teammates won't get it.
- If it finds another install method, such as a `skills-lock.json` from `npx skills`, the Claude Code plugin or symlinks into another checkout, it shows you and waits for your OK before switching.

## Related

- [`/map`](map.md) to connect the skills to your project's folders.
- [`/audit`](audit.md) to check an existing app against the skills.
- The full procedure your agent follows: [`skills/update-skills`](../../skills/update-skills/SKILL.md).
