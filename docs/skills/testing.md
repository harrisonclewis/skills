---
title: Testing
description: Decide what to test at each level and build API, security, UI and database tests that catch real bugs.
order: 9
section: Skills
---

# Testing

`testing` covers what is worth testing at each level and how to build each kind of test: end-to-end checks of the API against a real database, security tests, frontend and browser tests, and the test databases they need.

Use it to get tests that catch real bugs and can fail, security promises backed by tests, and test data that cannot touch your development or production database.

## When your agent uses it

Your agent loads `testing` by itself when it writes or reviews tests, fixes a flaky test, decides what to cover or sets up test databases.

To ask for it directly, name it in your prompt:

```text
/testing add tests for the new archive project endpoint
```

## What's inside

| Part | Use it for |
| --- | --- |
| [strategy](#strategy) | What to test, what to fake, performance budgets and when work is done |
| [api-tests](#api-tests) | Endpoint tests on a real database, permissions and contract drift |
| [security-tests](#security-tests) | Races, enumeration, secret leaks, tokens and rate limits |
| [ui-tests](#ui-tests) | Component and page tests, and browser runs of user flows |
| [test-databases](#test-databases) | Guarded test databases and parallel browser runs |

### strategy

Decides what is worth testing at each level, which outside services to fake, how to keep performance budgets and what to run before claiming done.

**Ask for**

```text
Add tests for the new invite teammate flow
```

```text
This test still passes when the permission check is removed. Fix it
```

**What you get**

More tests through the real stack and unit tests only for pure logic such as parsers and formatting. Outside services are faked at the boundary, such as a local mail catcher, while your own database and code are real. Every bug fix starts with a test that fails before it. Test names read like bug reports, such as `TestTwoOwnersDemotingEachOtherLeaveOneOwner`. Before reporting done, the agent runs the relevant suites and names any failure or suite it did not run.

### api-tests

Tests endpoints through the real router, middleware and database, with the same checks for every endpoint and tables that guard permissions.

**Ask for**

```text
Add tests for the archive project endpoint
```

```text
Add a permission test for every workspace route
```

**What you get**

Every new endpoint has tests for ten cases: success, validation, 401, 403, 404, no internal IDs, persistence, ordering and filters, events, and the rate limit. Status codes are exact, such as 201 for `store`, 200 for `update`, 204 for `destroy` and 422 for `validation_failed`. A role-by-route table walks the real route list and fails when a route is missing from it. Tests run on the real database engine, each in its own throwaway schema, and data comes from factories.

### security-tests

Proves the security promises with tests that would fail without the protection: races, same answers for everyone, secret leaks, tokens and rate limits.

**Ask for**

```text
Test that two owners cannot demote each other at the same time
```

```text
Add a test that no password or token ever appears in the logs
```

**What you get**

A race test fires conflicting operations at the same moment and must fail if the lock is removed. An enumeration test compares taken and free email addresses byte for byte across status, body, cookies and headers. A log test drives flows carrying passwords, tokens and API keys and fails if any raw value appears in logs, events or errors. A rate-limit test pre-fills the counter to its threshold, sends one request and expects 429 with `Retry-After` and nothing created.

### ui-tests

Tests components and pages against one API stub table, and tests real user flows in a browser against the production build.

**Ask for**

```text
Add tests for the project settings page
```

```text
Write a browser test for inviting a teammate
```

**What you get**

Component tests query by role and accessible name, such as `getByRole("button", { name: "Save" })`. An unmatched API request returns a 404 naming the missing stub. Each page is rendered per role, and roles that may not read data send no request for it. Every data view covers pending, empty, failure with Retry and retry success. Browser flows run against the built server on their own port and database, read real email through a mail catcher, fail on any page error or CSP violation, and save desktop and mobile screenshots.

### test-databases

Sets up one shared database container with a separate database per job, and gives parallel browser runs their own port, server and database.

**Ask for**

```text
Set up the test databases for a new project
```

```text
Two e2e runs keep wiping each other's data. Fix it
```

**What you get**

Guards refuse any host that is not local and any name that is not a test database (`*_test` or `*_test_<port>`), so an edited file cannot drop real data. Backend integration tests each use a throwaway schema. Browser runs with `E2E_PORT=auto` take the first free port lock and print what they took:

```text
E2E run: app http://localhost:3104 · database app_test_3104
```

A clash stops before building and suggests a free port. There is one database container shared by everyone, with a separate database per job.

## Related

- [Backend](backend.md) for the endpoints and database rules being tested.
- [Security](security.md) for the protections these tests prove.
- [Frontend](frontend.md) for pages, forms and data loading.
- [`/fix`](../commands/fix.md) to fix one bug with a failing test first.
- [`/verify-ui`](../commands/verify-ui.md) to check a UI change in the browser.
- The full rules your agent follows: [`skills/testing`](../../skills/testing/SKILL.md).
