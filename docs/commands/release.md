---
title: /release
description: Cut a release with preflight checks, tests, CI, clear notes, a tag and a verified GitHub release.
order: 19
section: Commands
---

# /release

`/release` takes a version from preflight checks to a published, verified release. It runs the project's checks locally and in CI, writes structured release notes from the real changes, shows them to you for approval, then builds and checks the assets, tags the commit and publishes. Nothing is tagged or published until you say go.

## When to use it

- You want to release, cut, tag or publish a new version.
- You want release notes written in a fixed, honest structure.
- You want a release candidate published as a pre-release.

Use something else when:

- You only want commits pushed: use [`/push`](push.md).
- You want a pull request merged: use [`/create-pr`](create-pr.md) or your normal review flow.
- The project has no release guide yet: `/release` stops and offers to write one first.

## How to run it

```text
/release [vX.Y.Z]
```

| Option | What it does |
| --- | --- |
| nothing | Proposes the next version from the changes, using semantic versioning and the project's rules |
| a version, such as `v1.4.0` | Releases that version |
| a candidate, such as `v0.4.0-rc.1` | Publishes a release candidate as a pre-release, only when you ask for one |

## Examples

### Release the next version

```text
/release
```

The agent reads the project's release guide (`RELEASING.md` at the repository root unless `AGENTS.md` or `CLAUDE.md` points elsewhere), checks the branch is clean and up to date, runs every check and waits for CI on the exact commit. It proposes a version from the changes. You get the version, title and full notes, then it waits for your go-ahead before tagging.

### Release a named version

```text
/release v1.4.0
```

That version is used. Before showing the notes, it collects every commit since the last tag in order and reads the diffs of anything user-visible. If a behaviour or flag changed and its documentation didn't, it stops and tells you, because the docs must ship in the same release.

### Publish a release candidate

```text
/release v0.4.0-rc.1
```

A release candidate is created only when you ask for one. It is marked as a pre-release and is not made the latest release.

### Correct the notes on a published release

```text
/release fix the title and notes on v0.4.0
```

A wrong title or notes on an already-published release can be edited safely with `gh release edit`. A broken asset or wrong tag is never moved, replaced or unpublished: the agent fixes forward with the next patch release, and its opening paragraph says what was wrong with the last one.

## What to expect

- **The release guide wins.** Which checks to run, what gets built, what counts as a minor version, where it is published and how it deploys come from the project's guide. With no guide, it stops and offers to write one from the repository for you to confirm.
- **Every check must pass.** A local failure or a red CI run stops the release. Any check that couldn't run is stated in the notes with the reason. Conditional checks say why they didn't run.
- **The notes have a fixed shape.** A short opening paragraph, then `### Highlights` only for features, `### Fixed` only for bugs, `### Upgrade notes` always, `### Tested` always with real counts, and `## What's Changed` listing every commit oldest first. Title and annotated tag message are the same string, such as `v0.3.4: projects keep their filters on reload`.
- **It pushes your release branch early.** CI has to pass on the exact commit, so `main` (or your guide's release branch) is pushed before you see the notes.
- **It waits for your approval.** Tagging and publishing can't be cleanly taken back, so the version, title and notes are shown to you in full first. Edits are applied and shown again.
- **Assets are checked before publishing.** The artifact folder holds exactly the listed files, checksums verify when the project publishes them, and each artifact reports the new version.
- **It never pushes every tag (`git push --tags`) or generates notes automatically.** After publishing it checks the tag is annotated, the release is not a draft, the assets and checksums match, and gives you the URL and upgrade notes.
- **Publishing doesn't deploy.** Deployment happens only when you ask, as a separate step.

## Related

- [`/commit`](commit.md) and [`/create-pr`](create-pr.md) to prepare the code that goes into a release.
- [Production](../skills/production.md) for deployment and observability.
- The full procedure your agent follows: [`skills/release`](../../skills/release/SKILL.md).
