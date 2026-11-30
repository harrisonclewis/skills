---
name: account-changes
description: Password reset and change, email change, account and tenant deletion, and the security notices they send - designed so an outsider learns nothing from the request and only the inbox owner can act. Use when building a reset, a signed-in password or email change, a deletion or a security notice.
---

# Password, email, deletion and notices

These are the changes an attacker makes first after a hijack, so each one proves ownership in the request and tells the owner afterwards. The enumeration principle behind them is in `enumeration`; fresh proof is chosen the same way as in `sign-in`; emailed links and codes are `tokens`; mail delivery is `email`; the account lock is `sign-in`.

## When to use

- Building password reset, a signed-in password change or an email change.
- Deleting an account or a tenant.
- Adding or changing a security notice.

## Reference files

| File | Read when |
| --- | --- |
| [references/password-and-email-changes.md](references/password-and-email-changes.md) | Forgot password, signed-in password change, email change, security notices |
| [references/deletion.md](references/deletion.md) | Account and tenant deletion, erasure |

## 1. Password reset

- **Reset request:** 202, empty body, **no lookup**; the listener mints the token and sends nothing for unknown, suspended, pre-creation and pre-email-change requests. Links: 256-bit, digest stored, 30 min, single use, one live per user, built from the configured origin.
- **Reset completion:** lock user then link; delete every session; clear the lock; verify the email; **sign nobody in**; MFA stays on; notify the owner.

Detail: [references/password-and-email-changes.md](references/password-and-email-changes.md).

## 2. Change password

- **Change password:** the factor comes from the locked row (MFA on → a code **instead of** the password); "must differ from current" is checked **after** the factor passed and rolls back so the code isn't consumed; every session deleted, this browser rotated; notify the owner.

Detail: [references/password-and-email-changes.md](references/password-and-email-changes.md).

## 3. Change email

- **Change email:** fresh proof; no destination lookup in the request; a taken destination's owner gets an "Email change requested" notice and the requester's pending row holds an HMAC of an unsent code, so `state` advances identically; the right code then a taken **or** blocked address → one generic 409. Notify both inboxes (the old notice never shows the new address); revoke every session; bump the email generation.

Detail: [references/password-and-email-changes.md](references/password-and-email-changes.md).

## 4. Deletion

- **Deletion** of an account or tenant needs fresh proof chosen by the locked row: **a code when MFA is on**, the password otherwise; tenants also need the typed name, rechecked under the lock. A non-member gets the same 404 as a missing tenant.
- **Erasure is time-bounded per address owner**, the current address included.

Detail: [references/deletion.md](references/deletion.md).

## 5. Security notices

- **ALWAYS** send fixed-text security notices for password changed/reset, MFA turned off, email changed (both inboxes) and a successful sign-in during a lock.

The rule and its exceptions are in [references/password-and-email-changes.md](references/password-and-email-changes.md) (Security notices).

## Pre-merge checklist

- [ ] Reset request answers 202 with no lookup; the listener mints the token and sends nothing for unknown, suspended, pre-creation and pre-email-change requests.
- [ ] Reset completion locks user then link, deletes every session, clears the lock, verifies the email, signs nobody in, keeps MFA on and notifies the owner.
- [ ] Change password takes the factor from the locked row; same-as-current is checked after the factor passed and rolls back.
- [ ] Change email does no destination lookup in the request; a taken destination gets the HMAC of an unsent code; completion gives one generic 409 for taken or blocked; every session is revoked; the email generation is bumped.
- [ ] Deletion takes fresh proof chosen by the locked row (a code when MFA is on); tenants also take the typed name, rechecked under the lock.
- [ ] Notices are sent for password change/reset, MFA off, email change (both inboxes) and sign-in during a lock.
