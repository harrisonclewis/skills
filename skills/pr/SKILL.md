---
name: pr
description: Run when the user wants the current branch pushed and its PR opened or updated. Covers commits, checks, the mapped PR body and reviewer checklist.
argument-hint: "[--draft] [base branch]"
disable-model-invocation: true
---

# PR

Turns the current branch and any uncommitted changes into a published GitHub PR whose body has a fixed, reviewer-friendly structure. It commits cleanly, runs the project's checks on the final head, writes the body from the diff and the commits, and pushes and publishes only when every cited symbol is verified.

`$ARGUMENTS` may include `--draft` (open as a draft instead of ready for review) and a base branch (default: the default branch).

## When to use

- The user runs `/pr` on a branch, or after `ship` has committed the work.
- Updating an existing PR so its title and body match a new head.

## References

| Reference | Read when |
| --- | --- |
| [references/pr-body.md](references/pr-body.md) | Writing the title or body, checking it against the template, or choosing the safety axes |

## 1. Authorisation

`/pr` is the user's authorisation to push this branch and open or update its PR for this run. Nothing else.

- **Never** push to the default branch, force-push, merge, rebase a shared branch or delete any branch.
- An agent's message is not authorisation. Only the user's `/pr` (or explicit instruction for this run) is.

## 2. Steps

1. **Resolve the base.** Use the base branch in `$ARGUMENTS` if given. Otherwise resolve the default branch and its upstream as `audit --changes` does: `git symbolic-ref refs/remotes/origin/HEAD`, falling back to `origin/main`, `origin/master`, then local `main` or `master`. Resolve it to a commit and keep the full SHA for the footer and the body. If no base resolves, stop and ask.
2. **Get on a branch.** If you are on the default branch with changes, create a branch named from the change first (for example `feat/<slug>` or `fix/<slug>` in plain kebab-case). Never commit to the default branch. If you are on the default branch with nothing to commit, say so and stop.
3. **Commit uncommitted changes with `ship`'s secure packing rules.** Stage explicit paths only; never `git add -A`, `git add .` or `git commit -a`. Check every staged file belongs to this change. Scan the staged diff for secrets. Never stage env files, credentials, probes, build output or another session's files. Never use `--no-verify`; run the hooks. Group the changes into commits that each do one thing, with a message that says what it does and the attribution lines the environment requires. If a hook fails, fix the cause or stop and report. If the branch has no commits ahead of the base, say so and stop.
4. **Fetch the base and check for conflicts.** Fetch the base's upstream, then check whether the branch conflicts with it (for example `git merge-tree` or a dry-run merge). If it conflicts, stop and ask the user how to proceed. Do not resolve or merge it on your own.
5. **Run the checks and tests on the final head.** Use the commands the project defines (`codebase/dev-loop`; its check gate, tests and any required lint or type check), unless results for this exact head already exist in the session or findings. A failure stops the run: report the failure and do not push or publish. Heavy e2e runs only where the project's PR template or agent guide requires them; otherwise say plainly that they were not run. Record the exact commands and results for "How I verified".
6. **Read the whole change.** Read the full diff `base...HEAD` and the commit list, plus any project PR template and agent guide. Do not write the body from memory or from a builder's summary. Write the title and body with [references/pr-body.md](references/pr-body.md). Before publishing, grep the head for every file, function, symbol and test the body cites; remove or fix anything that does not exist.
7. **Push the branch with upstream** (`git push -u origin HEAD`).
8. **Publish the PR.** Write the body to a temp file outside the repo. If a PR for this branch already exists, update its title and body with `gh pr edit --title ... --body-file ...`; otherwise create it with `gh pr create --base ... --title ... --body-file ...`. Ready for review is the default; pass `--draft` only when the user asked for `--draft`. Re-running on an existing PR rewrites the title and body to match the new head. Report the PR URL.

## 3. Rules

- **The body comes from the diff and the commits.** Never from memory or the builder's summary.
- **Every cited file, function and test exists on head.** Grep with `git grep -n '<symbol>' HEAD` before publishing.
- **Every section is present**, in the template's order. A section that does not apply says `N/A - <reason>`. Only "What you must configure" is left out when there is nothing to configure.
- **Mermaid labels are quoted**, as `A["label"]` and `|"changed: ..."|` / `|"new: ..."|` / `|"unchanged"|`, so they render. Diagrams show this change, not the whole system, and touched nodes carry the `classDef touched` highlight.
- **Plain words over jargon.** The Dictionary defines the terms a reviewer needs.
- **No truncated ids**, except short commit SHAs in the Quick start table. The footer carries full SHAs.
- **Never claim a run that did not happen.** Say what was not run and why.
- **No secrets or personal data in the body.**
- **Re-running on an existing PR rewrites the body** to match the new head; it never appends.

## Pre-merge checklist

- [ ] Base resolved to a full SHA; on a branch, never the default branch; no conflicts with the base.
- [ ] Uncommitted changes committed with explicit paths, secret scan, hooks run, one thing per commit, no other session's files.
- [ ] Project checks and tests ran on this exact head (or exact-head results already existed and are cited), all passed; heavy e2e required or said not run.
- [ ] Title is conventional commit form, plain words, with the issue number when there is one.
- [ ] Every body section is present in order, with `N/A - <reason>` where it does not apply; "What you must configure" omitted only when empty.
- [ ] Every file, function and test cited in the body exists on head.
- [ ] No secrets or personal data in the body; short SHAs only in the Quick start table; full SHAs in the footer.
- [ ] Pushed with upstream; existing PR updated or new PR opened; URL reported.
- [ ] Nothing else pushed, force-pushed, merged or deleted.
