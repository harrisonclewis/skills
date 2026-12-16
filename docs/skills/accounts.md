---
title: Accounts
description: Build sign-up, sign-in, password changes, invitations and API keys that reveal nothing to outsiders.
order: 2
section: Skills
---

# Accounts

`accounts` covers everything people do before and while signed in: creating an account, proving who they are, changing or deleting their details, inviting teammates and issuing API keys. It works with any language or framework.

Use it to build account flows where a stranger can't use your forms to find out who has an account, and where only the owner of an inbox can make a change.

## When your agent uses it

Your agent loads `accounts` by itself when it adds or changes sign-up, sign-in, sessions, two-factor authentication, password or email changes, deletion, invitations, tokens or any other signed-out flow. You don't need to mention it.

To ask for it directly, name it in your prompt:

```text
/accounts add a password reset flow
```

## What's inside

| Part | Use it for |
| --- | --- |
| [enumeration](#enumeration) | Answers that look the same for every address |
| [sign-up](#sign-up) | Sign-up, email codes and verification |
| [sign-in](#sign-in) | Sign-in, sessions, two-factor authentication and account locks |
| [account-changes](#account-changes) | Password and email changes, deletion and security notices |
| [invitations](#invitations) | Inviting teammates and blocking an address |
| [tokens](#tokens) | API keys, emailed codes and links, and redirects |

### enumeration

Keeps every signed-out request from revealing whether an account, address or record exists, or what state it is in. The same answer covers status codes, response bodies, headers, timing, emails sent and rate-limit messages.

**Ask for**

```text
Our sign-in error says "no account with that email". Fix it.
```

```text
Make sure nobody can use project URLs to probe for other workspaces.
```

**What you get**

A wrong password and an unknown email return the same response:

```json
{
  "error": {
    "code": "invalid_credentials",
    "message": "Email or password is incorrect."
  }
}
```

A missing project and a project in another workspace also return the same 404, with code `not_found`. Tests compare the answers byte for byte.

### sign-up

Creates no account until a code sent to the inbox is typed back, and shows the same steps to every address.

**Ask for**

```text
Add sign-up with a six-digit email code
```

```text
Stop the sign-up form telling people an email is already registered
```

**What you get**

A new, taken or blocked address all receive the same 202 response and reach the same code page. Only a new address gets a code, valid for 15 minutes with 5 tries. A taken address gets a "You already have an account" email instead; a blocked address gets nothing. No account row exists until the right code is entered.

### sign-in

Covers passwords, sessions, two-factor authentication with an authenticator app, recovery codes, the account lock and fresh proof for sensitive actions.

**Ask for**

```text
Add optional two-factor authentication to sign-in
```

```text
Add a fresh password or code check before someone deletes a workspace
```

**What you get**

Every attempt does the same password work, even for an unknown address, so timing gives nothing away. With two-factor on, the right password creates no session, only a short-lived code step. Sessions are stored on the server and can be revoked, and a password change signs out the other browsers. After too many failed attempts the account locks, but the attacker still sees the normal 401; only someone with the right password is told, and they get an unblock link by email.

### account-changes

Handles password reset, changing a password or email, deleting an account or workspace, and the security notices sent afterwards.

**Ask for**

```text
Add forgot-password and reset-password pages
```

```text
When someone changes their password, revoke every other session and email the owner
```

**What you get**

A reset request always answers 202 with an empty body, whether or not the address exists. Only a real address gets the email. Its link lasts 30 minutes, works once, signs nobody in, ends every existing session, keeps two-factor authentication on and sends the owner a notice. Deleting a workspace needs fresh proof and the workspace name typed out. Password changes, password resets, turning off two-factor authentication and email changes all send a fixed-text notice to the owner.

### invitations

Covers inviting teammates, the invitation link page, joining a workspace and blocking an address from future mail.

**Ask for**

```text
Add invitations so a workspace owner can invite a teammate by email
```

```text
Add an "email me never again" link to invitations
```

**What you get**

Inviting any address returns the same 201. Only "already a member of this workspace" looks different, because the inviter can already see that. The invitee signs in or signs up as usual, then joins with the link and a matching signed-in address. An email block stops future mail from the app, and the word "blocked" is shown only to whoever holds the inbox link or code.

### tokens

Covers API keys, emailed codes and links, idempotency keys (so a retried request doesn't run twice), redirects and `?next=` links.

**Ask for**

```text
Add API keys with scopes and a revoke button
```

```text
Make sure the invite link and ?next= redirect can't send people to another site
```

**What you get**

API keys look like `acme_pk_apk_8kQ2mZ1xT4bLwN_<43 base64url chars>`, are shown once and are stored only as a SHA-256 digest. A key belongs to one workspace and keeps only the scopes its owner still has. Links are built from your configured app address, never the incoming request. A `?next=` value pointing at `//other.example` falls back to the default page, and a `?notice=` value can only select a fixed message written in code.

## Related

- [Security](security.md) for permissions, rate limits and safe defaults.
- [Backend](backend.md) for error shapes and domain events.
- [Production](production.md) for sending email reliably.
- The full rules your agent follows: [`skills/accounts`](../../skills/accounts/SKILL.md).
