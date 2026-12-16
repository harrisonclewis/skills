---
title: Production
description: "Run the app safely: configuration, logs, alerts, deploys, email and serving the frontend."
order: 5
section: Skills
---

# Production

`production` covers what it takes to run your app for real: configuration and secrets, logs and metrics, alerts, deploys, email and serving the frontend. It works with any language or framework.

Use it to refuse unsafe settings at startup, keep private data out of logs, send email reliably and deploy without downtime.

## When your agent uses it

Your agent loads `production` by itself when it adds config or an environment variable, logging, a metric or alert, email, a deploy step or anything about how the frontend is served. You don't need to mention it.

To ask for it directly, name it in your prompt:

```text
/production prepare this app for its first deploy
```

## What's inside

| Part | Use it for |
| --- | --- |
| [config](#config) | Environment variables, secrets, proxies and key rotation |
| [env-files](#env-files) | `.env.example`, `.env.testing` and keeping `.env` out of tests |
| [observability](#observability) | Logs, errors, request IDs, metrics and health checks |
| [alerting](#alerting) | Dashboards, alerts, uptime checks, webhooks and integrity checks |
| [deployment](#deployment) | Releases, migrations, database roles and scaling |
| [email](#email) | Email templates, sending from listeners and deliverability |
| [web-delivery](#web-delivery) | Builds, caching, content policy hashes and the admin bundle |

### config

Checks all settings in one place, refuses to start in production when something is unsafe, and keeps secrets in a secret store. Errors name the setting, never its value.

**Ask for**

```text
Add a new payment provider API key
```

```text
Put the app behind a load balancer and get the real client IP
```

**What you get**

If you deploy with an unsafe setting, such as an example key you forgot to replace or an address that isn't `https://`, the server refuses to start and names the setting. It never prints the value. Settings that only make sense together, such as `CLIENT_IP_HEADER` and `TRUSTED_PROXIES`, are checked as a pair, so visitors can't fake their IP address.

### env-files

Keeps `.env.example` committed and complete, writes a fresh local key only when none exists, and runs tests in a rebuilt environment so they never read your `.env`.

**Ask for**

```text
Add a config variable for the new mail provider
```

```text
Our tests are using my local database. Fix the test setup.
```

**What you get**

A new teammate can copy `.env.example`, where every variable is explained, and start working. Tests read only `.env.testing`, which is committed and holds throwaway values, so they can't touch your local database or use your real keys, even when you run a single test directly. `.env` is never committed, and `make app-key` never replaces a key you already have.

### observability

Adds logs, error reports, metrics and health checks that tell you what went wrong without recording what people sent.

**Ask for**

```text
Add structured logging and request IDs to the API
```

```text
Add a metrics endpoint and graceful shutdown
```

**What you get**

When someone reports an error, they give you the request ID shown with "Something went wrong", and you find that exact request in the logs. The log line shows the route pattern, such as `GET /api/projects/{project}`, and the cause, but never the real address, headers, form contents or SQL, so logs don't become a second copy of your customers' data.

You also get private metrics for dashboards, separate checks for "is it running?" and "is it ready for traffic?", and a shutdown that finishes current requests first.

### alerting

Tells you when something is wrong without flooding your inbox. It also covers uptime checks from outside, webhooks, and hourly checks that your data still adds up.

**Ask for**

```text
Add alerts for disk space and failed background jobs
```

```text
Add a signed outbound webhook for new invites
```

**What you get**

A short spike doesn't wake anyone, because a problem has to last before an alert opens. Each problem has one open alert, repeats stay quiet for an hour, and emails are capped at 3 an hour for each problem. An alert stays open until a person resolves it, even if the numbers recover, and critical ones send a reminder every 4 hours until someone acknowledges them.

A check from outside your network tells you when the whole app is down, which its own dashboard can't. Webhooks you send are signed, so the receiver can tell they came from you.

### deployment

Gets a release out without downtime, on one server or several.

**Ask for**

```text
Prepare the app for its first production deploy
```

```text
Add a migration to rename a column without downtime
```

```text
Scale the app to three servers behind a load balancer
```

**What you get**

Each release is one image, the same one everywhere, with no secrets inside. Database changes run first, then the new code rolls out. A column rename is split across releases (add the new column, move over, then drop the old one), so the old code keeps working and you can roll the code back if a release goes wrong.

The running app connects with a database role that can't change the schema, and commands that delete data show what they would do until you confirm.

### email

Sends the emails your app needs, such as codes, invitations and notices, and lets people block future mail.

**Ask for**

```text
Add a welcome email when someone signs up
```

```text
Add a block link to invitation emails, for people who don't have an account
```

**What you get**

People never wait for an email to send: the page responds, and a background worker sends the message and retries if your provider is down. Values from users are escaped, and an email that a stranger can trigger contains only a code or one link to your own address, so your app can't be used to send someone else's message.

Every email has an HTML and a plain text version. You also get the domain records (SPF, DKIM and DMARC) to publish before the first send, which help keep your mail out of spam folders.

### web-delivery

Builds the frontend and serves it from the same address as the API, with the right caching for each kind of file.

**Ask for**

```text
Set up the frontend build and cache headers
```

```text
Make sure the admin console code never ships in the public bundle
```

**What you get**

Public pages are built ahead of time, so they load fast and search engines can read them. The rest of the app loads as one shell from the same address as the API, and both ship as one version.

Files whose names change with their content are cached for a year, while pages and API responses are always checked or fetched fresh, so nobody is stuck on an old version after a deploy. The admin screens are a separate bundle, and the build fails if any of their code ends up in the public one.

## Related

- [Backend](backend.md) for database migrations and domain events.
- [Security](security.md) for safe defaults, headers, privacy and admin access.
- [Testing](testing.md) for test databases and the check gate.
- The full rules your agent follows: [`skills/production`](../../skills/production/SKILL.md).
