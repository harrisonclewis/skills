---
title: /rename-code
description: Rename a symbol, route or the product name in its own commit, with nothing missed.
order: 13
section: Commands
---

# /rename-code

`/rename-code` renames a symbol, route, file, package or the whole product name. It uses your language tools to find every reference, greps the old name out of code, docs and open plans, and keeps the strings that must keep the old name. A rename gets its own commit so it doesn't get mixed with feature work.

## When to use it

- You want to rename a function, type, variable, route, file or package.
- You want to rename the product or brand name, including its module, cookies, databases and docs.
- You want to rename something before starting feature work in the same code.

Use something else when:

- You're planning a larger change: use [`/create-plan`](create-plan.md). A product rename is written as a plan.
- You're fixing a bug: use [`/fix`](fix.md).
- You want a behaviour change as well: keep it in its own change, not in the rename.

## How to run it

```text
/rename-code <old> <new>
```

Give the old name and the new name. If either is missing, your agent asks for it. It takes no options.

## Examples

### Rename a symbol

```text
/rename-code FindProjectForUser FindProject
```

Your agent uses the language server's rename or another refactoring tool, not find-and-replace, so tests and doc comments follow. It greps every old name in code, docs and open plans, then lets the type checker find the rest. The rename is committed on its own with "rename only" in the message, and no behaviour, response, SQL or URL changes.

When a new name hides a property the old one stated, the doc comment keeps it. Here, the comment on `FindProject` still says that it only finds projects the user is a member of.

### Rename a file or package

```text
/rename-code projectlist projects
```

Files are moved with `git mv`, so their history follows. Because renames run before feature work on the same code, the next feature's diff isn't drowned in renames. Before starting a planned rename, your agent rechecks the tree for code added since the plan was written and renames it the same way.

### Rename the product

```text
/rename-code Oldname Newname
```

A product rename starts with an inventory. Your agent runs `git grep -c` for the old name and sorts every hit into groups: display name, module and packages, image and deployment, databases and roles, local stack, cookies and browser storage, user-facing filenames, test fixtures, outbound labels, assets and docs, and history.

Before rewriting anything, it lists the strings that must keep the old name:

- Key-derivation labels such as `"oldname seal v1"` and `"oldname recovery-codes v1"`, which would lock out every multi-factor account if changed.
- Lock names or prefixes such as `"oldname:alerts:"`, which would let a job run twice during a rolling deploy.
- Secrets such as `APP_KEY`, which are never rewritten.
- Implemented plans, findings and review notes, which record history under the name it had.

Each kept constant gets a comment saying why. The display name comes from one setting, sessions end when cookie names change with no dual-read fallback, and databases and roles are renamed in place with `ALTER DATABASE` and `ALTER ROLE`, never recreated. At the end, `git grep -n <old>` shows only the keep-list and history.

## What to expect

- A rename is its own commit: no behaviour, response, SQL or URL changes mixed in, and the message says "rename only".
- It uses tooling such as `gopls rename`, your IDE's Rename Symbol, `ts-morph`, Rector or `rope`. It does not use find-and-replace.
- For a product rename it puts the accepted breakage in the plan: every session, pending sign-up and multi-factor challenge restarts. A renamed browser storage key resets that preference once.
- Cookie protection stays exactly as it was, including `HttpOnly`, `Secure`, `SameSite` and the `__Host-` or `__Secure-` prefixes.
- No test is added just to assert the new name. Existing assertions are updated instead.
- Checks include the project's tests, static checks, build and end-to-end run, migration status after a database rename, and a manual pass through sign-in, multi-factor enrolment, admin sign-in, export filenames, a reset preference and a rendered email.
- Renaming the repository, remote, checkout folder, worktrees and branches, plus new artwork, domains and production email addresses, is left to you as your own steps.

## Related

- [`/create-plan`](create-plan.md) to plan a product rename.
- [`/commit`](commit.md) to commit other changes.
- [`/fix`](fix.md) to fix a bug.
- The full procedure your agent follows: [`skills/rename-code`](../../skills/rename-code/SKILL.md).
