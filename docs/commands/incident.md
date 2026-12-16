---
title: /incident
description: "Handle a live attack, leak, outage or mistake: contain it, scope it, notify on time and record it."
order: 19
section: Commands
---

# /incident

`/incident` is a runbook for when something has gone wrong right now: an attack, a leak, an outage or a mistake. It walks through detecting, triaging, containing, scoping, notifying, recording and reviewing, using the tools your app and CLI already have. It also helps you write and rehearse the project's own runbook before you need it.

## When to use it

- Something is on fire: an account takeover, a data leak, an outage or a bad release.
- You need to contain the problem and work out who was affected.
- You are writing the project's incident runbook, or deciding which containment tools to build before launch.

Use something else when:

- The problem is a bug with no urgency: use [`/fix`](fix.md).
- You want a security review of a change: use [`/build`](build.md) or [`/audit`](audit.md).
- You are planning ordinary security work: use the [`security`](../skills/security.md) guidance.

## How to run it

```text
/incident [short description of the incident]
```

`/incident` takes no options.

| Argument | What it does |
| --- | --- |
| nothing | Starts the runbook with you |
| a short description | Starts from what you know, such as `sessions leaked in a log` |
| when you noticed it | If your description says when you noticed, that starts the 72-hour clock |

## Examples

### An account has been taken over

```text
/incident attacker is signing in to several customer accounts
```

The agent helps you triage from dashboard security views, the event viewer and logs, then contain it. Containment actions use the admin console (which needs the operator role, a fresh MFA code and a reason, and is audited) or CLI commands, which preview without `--confirm`. For a taken-over account, that means suspending it, which ends every session, revokes invitations and refuses sign-in. You get the steps, the evidence to keep and the scope questions to answer.

### A secret or session list may have leaked

```text
/incident an old log file exposed sign-in sessions
```

Containment may mean revoking all sessions or rotating the exposed key at the provider. Before scoping, the agent has you pause prune and minimisation jobs and export events before retention catches up. You answer five questions: what data, whose, over what time, by whom and whether it is still happening. Event exports are capped (for example 10,000 rows, newest first), so narrow windows and export several times if needed.

### A bad release or outage

```text
/incident the 14:20 release is returning 500 errors
```

For a bad release, the runbook rolls the code back to the previous image rather than running down migrations in production, and fixes forward. You are reminded to note the time you became aware, because the GDPR 72-hour notification clock starts then.

### Write and rehearse the runbook

```text
/incident write our incident-response runbook
```

You get a project copy, for example `docs/incident-response.md`, using only tools the app and CLI already have, with command lines filled in for your deployment. Any step that needs a tool you haven't built is written down as a gap and becomes a backlog item. The skill suggests rehearsing quarterly, keeping contacts current and building containment tools such as suspend, revoke all sessions, IP block and event export before launch.

## What to expect

- **The 72-hour clock is from when you became aware,** not when the incident started. The runbook includes templates for notifying the supervisory authority within 72 hours and the people affected without undue delay when the risk is high.
- **Evidence is preserved.** Pause destructive prune or minimisation jobs until scoping is done, snapshot before changing anything, export early, and keep exports with the incident record, not in a shared folder.
- **Every breach goes in the breach register,** notified or not, with facts, effects, actions, why it was or wasn't notified, exports, timeline and decisions. The app doesn't hold the register; your organisation does.
- **A blameless review happens within two weeks,** asking what would have caught it sooner, what made it worse and what changes, each fix with an owner and a plan.
- **Notices avoid details an attacker could use** and go through your normal mailer without tracking.

## Related

- [Security](../skills/security.md) for permissions, sessions, keys and privacy.
- [Production](../skills/production.md) for alerting, observability and deployment.
- The full runbook your agent follows: [`skills/incident`](../../skills/incident/SKILL.md).
