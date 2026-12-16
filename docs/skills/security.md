---
title: Security
description: Safe defaults, request checks, permissions, rate limits, privacy and admin tools for every endpoint.
order: 3
section: Skills
---

# Security

`security` covers the rules every part of your app follows: safe defaults on every endpoint, checks on each change, who may do what, limits on abuse, handling of personal data and any staff-facing tools. It works with any language or framework.

Use it to cover the gaps an attacker looks for: one forgotten route without a permission check, a rate limit that reveals an account exists, or an admin page that a stolen session can use.

## When your agent uses it

Your agent loads `security` before changing an endpoint or flow, or when adding a role, permission, limit, piece of personal data or admin action. You don't need to mention it.

To ask for it directly, name it in your prompt:

```text
/security review this endpoint before I merge it
```

## What's inside

| Part | Use it for |
| --- | --- |
| [defaults](#defaults) | The baseline every endpoint and page follows |
| [csrf-and-headers](#csrf-and-headers) | Request checks, response headers, content policy and size caps |
| [authorisation](#authorisation) | Roles, permissions, workspace scoping and fresh proof |
| [rate-limits](#rate-limits) | Rate limits, quotas, spend caps and CAPTCHA |
| [privacy](#privacy) | Personal data, retention, export and erasure |
| [admin-console](#admin-console) | Staff pages, privileged actions and audit logs |

### defaults

The baseline that applies without anyone asking: secrets stored as digests, safe database queries, escaped HTML, logs that never hold request contents, no user data in cached pages, and a server that refuses to start with an unsafe setting.

**Ask for**

```text
Review this new endpoint against the security basics
```

```text
Our logs contain reset links and emails. Fix them.
```

**What you get**

Database values go through placeholders, and names shown to other people are escaped by the template. Logs use the route pattern, such as `/api/projects/{project}`, never the raw path with its tokens. A 500 returns an `internal` error with a server-generated request ID and "Something went wrong", while the scrubbed error goes to your error log. Security docs list anything that isn't built yet instead of claiming it.

### csrf-and-headers

Puts the same checks in front of every change (POST, PUT, PATCH, DELETE): the request comes from your site, asks for JSON and carries a session-bound CSRF token. It also sets response headers, the content security policy and request size and time limits.

**Ask for**

```text
Add CSRF protection to the API client and server
```

```text
Set a strict content security policy and cap request size
```

**What you get**

A form on another site that tries to rename a project is refused with 403 before your handler runs. API responses include `Cache-Control: no-store`, `X-Content-Type-Options: nosniff` and `X-Frame-Options: DENY`. HTML pages use hashes of their own inline scripts instead of `'unsafe-inline'`, and load no third-party resources. The default caps are 16 KiB for a request body and a 10 second deadline for a request.

### authorisation

Makes every route that changes data name the permission it needs, takes the workspace and user from the session, and rechecks under a database lock inside the change itself.

**Ask for**

```text
Add a role that can view projects but not delete them
```

```text
Changing the ID in the URL lets an admin delete another workspace's project. Fix it.
```

**What you get**

Every change route names a permission such as `tenant.member.destroy` at registration, and the server refuses to start if one is missing. A viewer who tries to remove a teammate gets 403; someone outside the workspace gets 404. The last owner cannot leave or be demoted, and gets 409. A project ID from another workspace is always 404. New API keys and recovery codes appear once with `Cache-Control: no-store`, and sensitive actions need fresh proof chosen by the server.

### rate-limits

Slows abuse with rate limits and caps how many rows can exist with quotas. It also covers budgets for paid calls, such as AI tokens or sending SMS, and CAPTCHA when a form is under attack.

**Ask for**

```text
Add a limit to the invitation endpoint
```

```text
Cap each workspace at 50 projects and each user at 10 API keys
```

**What you get**

Limits are named like `login:per-email` and `project:per-user`, and every one is checked after the origin check and before any side effect. A request over the limit gets 429 with a `Retry-After` header and changed nothing. A quota uses 422 with code `quota_reached`. CAPTCHA appears only above a challenge level on a form that opts in, fails closed with 503 if its provider is down, and never loads on a page whose link holds a reset or invite token. Anything that costs money has a per-user budget and a global cap, checked before the call.

### privacy

Keeps a data map of every table that holds personal data, runs retention as scheduled deletes, and builds export and erasure paths that follow the same access rules as the original record.

**Ask for**

```text
Add an export and delete-account path for personal data
```

```text
We store customer IPs and emails. Add retention and prune jobs.
```

**What you get**

Every table with personal data has a row in the data map, and a test fails when a new table is missing. Audit events are kept for 1 year, other events for 90 days and logs for 30 days, each with a daily prune target that records `prune.completed`. IP addresses are truncated and emails replaced with keyed HMAC pseudonyms after 30 days. Erasure deletes the account and its copies in one transaction and refuses if it would leave a shared workspace with no owner. Export is JSON built from field allowlists, and known gaps are written down.

### admin-console

Covers anything staff can see or do about other users. It assumes a stolen admin session has every power that session has, so it layers the door, limits each action, makes it reversible and records everything.

**Ask for**

```text
Add a staff page to view workspaces and suspend accounts
```

```text
Add a bulk retry button for failed background jobs to the admin console
```

**What you get**

The console lives at a hidden path; a wrong or missing key gets the ordinary 404. Sign-in needs a separate admin session, password and an authenticator code. Every write asks for a fresh code and a written reason. Roles are granted from the command line only, starting with read-only `viewer`; operators can act, but nobody can act on themselves or another admin. Every read and write is audited in the same transaction, admin code is absent from the public browser bundle, and blocks expire.

## Related

- [Backend](backend.md) for endpoints, error bodies and database locks.
- [Accounts](accounts.md) for sign-in, sessions and fresh proof.
- [Production](production.md) for config that refuses to start insecure.
- [Testing](testing.md) for permission and security tests.
- The full rules your agent follows: [`skills/security`](../../skills/security/SKILL.md).
