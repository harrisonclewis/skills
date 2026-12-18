---
name: commit
description: Run when the user wants the current changes, or one named part, committed. Covers scope, branch flags, one message format, staging and secret checks. Never pushes.
argument-hint: "[all | what to include, e.g. only the search feature] [--new-branch | --branch=<name>]"
disable-model-invocation: true
---

# Commit

Commits the current changes with messages in one format, without the user writing any of them. It reads the diff, splits it into commits that each do one thing, checks what it stages and reports what it committed. `ship` and `create-pr` follow the same staging rules and message format.

`/commit` is the user's go-ahead to commit, so don't ask for approval of the messages. Ask only where a step below says to.

## When to use

- The user runs `/commit`, alone or with a scope in plain words.
- `ship` or `create-pr` needs the staging rules or the message format.

A reviewed plan is committed with `ship`, which adds the plan's own gates.

## 1. Scope

Apart from the branch flags (section 2), `$ARGUMENTS` says what to include, in the user's words:

| The user runs | Commit |
| --- | --- |
| `/commit` | The changes this session made. In a session that made none, every change in the working tree. |
| `/commit all` | Every change in the working tree, whoever made it |
| `/commit only the search feature` | Only what that feature needs: its code, tests, docs, migrations and config |
| `/commit everything except the docs` | Every change but those |

- **A named feature is found in the diff, not by folder name.** Read every changed and untracked file, then follow the feature's imports, routes, tests and docs. Include a change only when the feature needs it or it exists because of the feature.
- **The commit must stand on its own.** If the named part depends on a change outside it (a shared helper, a type, a lockfile entry), include that change and say so.
- **Ask when the scope matches nothing,** or when it could mean two different sets of files. Name the sets. Never fall back to committing everything.
- **Everything outside the scope stays exactly as it was** in the working tree. Never stash, restore or delete it.

## 2. Branch

| Flag | Commit to |
| --- | --- |
| none | The current branch, the default branch included, because the user chose where to run it |
| `--new-branch` | A new branch from HEAD, named from the change as `<kind>/<slug>` (`feat/search-filters`). If the name is taken, pick a more specific one. |
| `--branch=<name>` | That branch. Switch to it if it exists locally or on the remote; otherwise create it from HEAD and say it's new. |

Flags combine with a scope: `/commit only the search feature --branch=dev`. Asking in plain words ("on a new branch") means the same.

- **Switch only once there is something to commit,** with `git switch <name>` or `git switch --no-track -c <name>`. Uncommitted changes come along, including those outside the scope.
- **If git refuses to switch,** because a file differs on that branch or another worktree has it checked out, stop and report it. **NEVER** use `--force` or `--merge`, or stash to get past it.
- **After switching to an existing branch,** check that the code the change depends on is there too. If it isn't, switch back, stop and say what's missing.
- **Stay on that branch afterwards,** and say so. If a new branch carries commits the default branch hasn't pushed, say that too.

## 3. Steps

1. **Look at the state:** `git status --porcelain`, `git diff`, `git diff --cached`, the untracked files' contents, and `git log --oneline -10`. Stop and say so if there is nothing to commit, HEAD is detached without a branch flag, or a merge, rebase or cherry-pick is in progress.
2. **Pick the changes** (section 1), and leave out anything section 4 forbids.
3. **Group them into commits** (section 5).
4. **Switch branch** if a flag asks for it (section 2).
5. **For each commit, in order:** stage it (section 4), read `git diff --cached` in full, scan it for secrets, then commit.
6. **Report:** the branch, each commit's short hash and subject, and every changed file left uncommitted with the reason. Say that nothing was pushed.

It doesn't run the test suite; the project's hooks run as usual. If the session knows a check is failing, say so in the report.

## 4. Staging

- **Stage explicit paths only:** `git add <path> <path>…`. **NEVER** `git add -A`, `git add .` or `git commit -a`.
- **When one file holds changes for two commits,** stage only the hunks that belong. `git add -p` needs a terminal, so write the wanted hunks to a patch file outside the repository and run `git apply --cached <patch>`. If the changes overlap within the same lines, keep the file whole in the commit it mostly belongs to, and say so.
- **When something was already staged,** it is committed only if it's in scope. Unstage the rest with `git restore --staged <path>`, which leaves the file's contents alone, and say so. If such a file was staged and then edited again (`MM`), ask first, because unstaging loses the staged version.
- **Scan the staged diff for secrets:** private keys, tokens, passwords, connection strings with credentials, and real API keys (prefixes like `sk_`, `ghp_`, `AKIA`). Use the project's secret scanner if it has one. If you find one, unstage that file, don't print the value, and tell the user. Committed test env files hold only throwaway local values (`testing/strategy`).
- **Never stage** local env files (`.env`, `.env.local`), credentials, dumps, logs, build output, dependency folders, editor files, throwaway probes, or screenshots showing secrets or personal data. `all` doesn't include them either.
- **Run the hooks.** **NEVER** `--no-verify`. If a hook fails, fix the cause when it's in the changes being committed; otherwise stop and report it. If a hook rewrites files, stage only its changes to the files in this commit.
- **Never amend, squash or rewrite** an existing commit.

## 5. Message format

```text
<kind>: <message>
```

| Kind | Use for |
| --- | --- |
| `feat` | Something a user or caller can now do |
| `fix` | A bug that no longer happens |
| `docs` | Documentation only |
| `refactor` | Code restructured with the same behaviour, pure renames included |
| `perf` | The same behaviour, faster or cheaper |
| `test` | Tests only |
| `build` | Dependencies, packaging or build config |
| `ci` | CI workflows |
| `chore` | Upkeep that fits nothing above |

- **One kind per commit.** A fix and a feature are two commits, `fix: …` then `feat: …`, never `fix + feat: …`. Each can then be reviewed and reverted alone. Put the commit others build on first.
- **Split by purpose, not by file type.** A feature's tests, docs and migration go in the feature's commit. Two unrelated fixes are two commits.
- **If two kinds can't be separated** without a commit that doesn't work, make one commit with the main kind and name the other change in the body.
- **The message** says what changed, in plain words: imperative, lowercase first word, no full stop, and the whole line at most 72 characters. `fix: keep the search filter when the page reloads`, not `fix: bug fixes` or `feat: update search.ts`.
- **A breaking change** takes `!` after the kind (`feat!: nest API errors`), and the body says what callers must change.
- **Add a body only when the subject isn't enough:** why the change was made, or what a reader would otherwise miss. A pure rename says "rename only" (`rename-code`).
- **End with the attribution lines** the environment requires.
- **The project's own convention wins.** If it has a commit linter config or a rule in its agent guide, follow that, and add a scope (`feat(api): …`) only if the project uses them.

## Pre-merge checklist

- [ ] Only changes in scope were committed, the rest of the working tree is untouched, and every file left out is listed with its reason.
- [ ] Committed to the branch the user asked for, with no forced switch and no stash.
- [ ] Explicit paths or hunks only, the staged diff read and scanned for secrets, hooks run.
- [ ] Every message is `<kind>: <message>` with one kind, and each commit does one thing and stands on its own.
- [ ] Nothing was pushed, amended or rewritten.
