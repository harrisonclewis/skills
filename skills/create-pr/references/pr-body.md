# PR body

Read when writing the PR title or body, checking a body against the template, or choosing the safety axes. Every rule here is enforced by `create-pr` before publishing.

## Title

Use `commit`'s message format (`<kind>: <message>`), with the issue number when there is one:

`feat: list a tenant's snapshots across the cluster (#1498)`

## Template

Every section is present, in this order. A section that does not apply says `N/A - <reason>`. "What you must configure" is the only optional section: leave it out when there is nothing to configure.

````markdown
## Summary

<What was wrong or missing before, and what happens now, in plain words. Link the plan folder README and its findings when the change came from a plan. End with `Closes #n` or `Refs #n` when there is an issue.>

## Repo impact map (mandatory)

```mermaid
flowchart TD
    A["touched component"] -->|"changed: how it connects"| B["other component"]
    B -->|"new"| C["new component"]

    classDef touched fill:#ffd54f,stroke:#f57f17,color:#000;
    class A,C touched
```

## What changed

- `path/to/file`: bullets grouped by file or area. Put new or changed symbols in **bold**.

## How to review

### Quick start (≈ N min)

| # | Commit | What it does (plain words) | Review with |
|---|---|---|---|
| 1 | `abc1234` | what the commit does | Part 3 · Step 1 |

### Part 0: The change in one picture

A worked example with concrete values, showing what happens before and after.

### Part 1: Dictionary

- **Term**: what it means here. Define the terms the review needs.

### Part 2: How the request flows

1. Numbered steps through the changed path, naming the functions.

### Part 3: Review steps

1. Reading-order steps naming files and functions, with the reason to look there.

### Part 4: Run the tests

```bash
<exact commands to run the change's tests>
```

### Part 5: Try it

How to see it working by hand.

### Part 6: Red flags

Known limits and risks, said plainly.

### Part 7: Not in this PR

Follow-ups left out on purpose.

## Code-path diagram

```mermaid
flowchart TD
    R["entry point"] --> D{"decision?"}
    D -->|"unchanged"| O["old path"]
    D -->|"new"| N["new path"]
```

## Safety axes

### Security

<Auth, input, secrets; name the `security/...` references that apply. Or `N/A - <reason>`.>

### Data and migrations

<Or `N/A - <reason>`.>

### Idempotency and retries

<Or `N/A - <reason>`.>

### Failure paths

<Or `N/A - <reason>`.>

### Performance on hot paths

<Or `N/A - <reason>`.>

### Compatibility

<API clients, mixed versions during a deploy. Or `N/A - <reason>`.>

## How I verified

<Only what was actually run on this head: exact commands, results and counts. Coverage before → after when the project measures it. A planted-breaks table when that was done. Review rounds and what they found. Say what was not run and why.>

## What you must configure

<Env vars, migrations, flags and manual steps before or after merge. Omit this section when there is nothing to configure.>

## Risk & rollback

Blast radius: <what can be affected>. Rollback: <how to undo it>.

## Checklist

- [x] <The project's PR template checklist item, if it has one>
- [x] Every file, function and test cited in the body exists on head
- [x] No secrets or personal data in the body
- [x] Short SHAs only in the Quick start table

Base: <base> at <full sha>. Head: <full sha>.

<Attribution lines the environment requires.>
````

## Rules per section

### Summary

Say what was wrong or missing before and what happens now, in plain words. State why it matters. When built from a plan, link the plan folder README and its findings. End with `Closes #n` (the PR closes it) or `Refs #n` (it does not).

### Repo impact map

Always present. A mermaid `flowchart` of the touched components and how they connect. Edge labels say `new`, `changed` or `unchanged`; a moved or unchanged component can appear where the reader needs it. Highlight touched nodes with `classDef touched fill:#ffd54f,stroke:#f57f17,color:#000;` and a `class … touched` line. Show only the components this change touches or depends on, not the whole system.

### What changed

Bullets grouped by file or area. New or changed symbols in **bold**, with a short phrase on what each does. Cover tests, docs and config alongside code.

### How to review

Start with the time estimate: `### Quick start (≈ 60 min)` for a large PR, `≈ 5 min` for a small one. The table has four columns: `#`, `Commit` (short SHA), `What it does (plain words)` and `Review with` (a Part 3 step reference).

Then the seven parts, in order:

- **Part 0: The change in one picture.** One worked example with concrete values. A small PR can be one short paragraph.
- **Part 1: Dictionary.** The terms the review needs, in quick reference form.
- **Part 2: How the request flows.** Numbered steps through the changed path, naming the functions. `N/A - <reason>` when no request or runtime path changed.
- **Part 3: Review steps.** Steps in reading order, naming files and functions, saying what to check and why.
- **Part 4: Run the tests.** Exact commands. `N/A - <reason>` when none apply.
- **Part 5: Try it.** How to see it working by hand. `N/A - <reason>` when it cannot be tried by hand, with the reason.
- **Part 6: Red flags.** Known limits and risks, said plainly. `None.` plus the reason when there are none.
- **Part 7: Not in this PR.** Follow-ups left out on purpose.

A small PR keeps every part short: a few lines each, and `N/A - <reason>` for the parts that do not apply.

### Code-path diagram

A mermaid flowchart of the changed decision paths, marking new versus unchanged branches. Quote every node and edge label, and use `|"new"|`, `|"changed"|` or `|"unchanged"|` where the path did not change. `N/A - <reason>` only when no runtime path changed (for example a docs-only change).

### Safety axes

If the project defines its own axes (in `.github/pull_request_template.md` or the agent guide), use those. Otherwise use these six defaults, each answered or `N/A - <reason>`:

1. **Security**: auth, input, secrets; name the `security/...` references that apply.
2. **Data and migrations**: schema, stored data, backfills, reversibility.
3. **Idempotency and retries**: repeated calls, duplicate work, safe retries.
4. **Failure paths**: what happens when a dependency, node or request fails part-way.
5. **Performance on hot paths**: cost per request or job, bounds, scans.
6. **Compatibility**: API clients, mixed versions during a deploy, wire changes.

### How I verified

Only what was actually run on this head, including the project checks `create-pr` ran before pushing. Give exact commands, results and counts. Add a coverage table (before → after) when the project measures coverage. Add a planted-breaks table (`Break` · `Caught by`) when that was done. Report review rounds and what they found. Never claim a run that did not happen; say what was not run and why. Heavy e2e runs are named as not run unless the project requires them; if required, give their results.

### What you must configure

Env vars, migrations, flags, webhooks or manual steps before or after merge. Omit the whole section when there is nothing to configure. It is the only optional section.

### Risk & rollback

Blast radius: what can be affected, and how. Rollback: the concrete way to undo it (usually reverting named commits), and whether data changes need more.

### Checklist

Use the project's PR template checklist if it has one, then always include these three items:

- Every file, function and test cited in the body exists on head.
- No secrets or personal data in the body.
- Short SHAs only in the Quick start table.

### Footer

`Base: <base> at <full sha>. Head: <full sha>.` then the attribution lines the environment requires.

## Small-PR example

This is a complete body for a one-file validation fix. The sections stay short and the parts that do not apply say why.

````markdown
## Summary

`PATCH /profile` accepted a display name of only spaces. It now trims the name first and returns 422 with the existing `name` error when nothing is left. The form already shows that error.

Closes #412.

## Repo impact map (mandatory)

```mermaid
flowchart TD
    UI["Profile form (unchanged)"] -->|"unchanged request"| H["updateProfile (src/http/profile.ts)"]
    H -->|"changed: trims before validating"| V["profileNameSchema (src/profile/validation.ts)"]

    classDef touched fill:#ffd54f,stroke:#f57f17,color:#000;
    class V touched
```

## What changed

- `src/profile/validation.ts`: `profileNameSchema` trims the input before the minimum-length check, so a blank name fails with the same error as an empty one.
- `src/profile/validation.test.ts`: a test for `"   "` and one for a padded valid name.

## How to review

### Quick start (≈ 4 min)

| # | Commit | What it does (plain words) | Review with |
|---|---|---|---|
| 1 | `a1b2c3d` | spaces-only names are rejected, padded names are kept | Part 3 |

### Part 0: The change in one picture

A user saves the name `"   "`. Before, it passed validation and was stored as spaces. Now the schema trims it to `""` and rejects it, and the response is `422 { field: "name" }`.

### Part 1: Dictionary

- **Trimmed name**: the display name after removing leading and trailing spaces. Inner spaces are kept.

### Part 2: How the request flows

1. The profile form sends `PATCH /profile` with the name.
2. `updateProfile` parses the body with `profileNameSchema`.
3. The schema trims the name, then checks its length. A blank or too-short result is a 422.

### Part 3: Review steps

1. Read `profileNameSchema` in `src/profile/validation.ts` and check the order: trim, then minimum length, then maximum length.
2. Check the two new tests in `src/profile/validation.test.ts` cover `"   "` and `"  Ada  "`.

### Part 4: Run the tests

```bash
npm test -- src/profile/validation.test.ts
```

### Part 5: Try it

With the app running, open the profile form and submit a name made of spaces. The field shows the existing "Name is required" error.

### Part 6: Red flags

- Existing stored names that are only spaces are not cleaned up. Reads return them unchanged until the user edits them.

### Part 7: Not in this PR

- A data cleanup for stored blank names. Follow-up if any exist.

## Code-path diagram

```mermaid
flowchart TD
    P["PATCH /profile"] --> S["profileNameSchema: trim (new)"]
    S --> L{"length ≥ 1?"}
    L -->|"no (unchanged)"| E422["422 name error"]
    L -->|"yes (unchanged)"| SAVE["save profile"]
```

## Safety axes

### Security

N/A - no auth, permission or secret changes. Validation of untrusted input follows `backend/api` and `security/defaults`.

### Data and migrations

N/A - no schema or stored-data change.

### Idempotency and retries

N/A - a repeated PATCH stores the same trimmed value.

### Failure paths

A rejected name returns the existing 422 shape; nothing is written.

### Performance on hot paths

N/A - one trim per profile save.

### Compatibility

N/A - request and response shapes are unchanged.

## How I verified

- `npm test -- src/profile/validation.test.ts`: 12 pass, 0 fail.
- `npm run lint`: clean.
- `npm run typecheck`: clean.
- No review rounds; single-file change.
- Heavy e2e not run: the project neither requires it for this change nor measures coverage here.

## Risk & rollback

Blast radius: profile name validation only. Rollback: `git revert a1b2c3d`.

## Checklist

- [x] Every file, function and test cited in the body exists on head
- [x] No secrets or personal data in the body
- [x] Short SHAs only in the Quick start table

Base: main at 1234567890abcdef1234567890abcdef12345678. Head: a1b2c3d4e5f60718293a4b5c6d7e8f9012345678.

<attribution lines the environment requires>
````
