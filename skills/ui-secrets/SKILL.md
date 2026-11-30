---
name: ui-secrets
description: Keeping secrets out of the DOM until revealed, one-time secrets in component state, sensitive values and the one Copy component. Use when showing a secret, a sensitive value or a Copy button.
---

# Secrets and sensitive values

Screens are shared, recorded, screenshotted and shoulder-surfed. Two kinds of value stay unreadable until asked for. Server-side handling of secrets is `security`; the one-time secret's dialog is `ui-forms`; routes and error reports are `ui-routing`.

## When to use

- Showing a secret: recovery codes, a TOTP QR or setup key, a new API key.
- Showing a sensitive value such as an email address.
- Adding a Copy button or a clipboard failure message.
- Building a one-time secret step or a step-up proof field.

## Reference files

| Read | When |
| --- | --- |
| [references/sensitive-values-and-copying.md](references/sensitive-values-and-copying.md) | Showing secrets, one-time keys, personal data, or a Copy button |

## 1. Secrets and sensitive values

- **Secrets** (grant access: recovery codes, TOTP QR/setup key, a new API key) stay **out of the DOM** until revealed: render a decoy placeholder, never the secret blurred (blur can be undone). Masked fields hold bullets, not the value; Copy works while masked.
- **One-time secrets live in the dialog's component state only**: never in the cache, a global store, storage or the URL; discarded on Done, navigation, tenant switch, sign-out. Closing early asks for confirmation. Never auto-retry the request that issued it.
- **Sensitive values** (your email on a shared screen) are in the DOM, drawn blurred, with click-to-reveal and an eye toggle.
- NEVER tokens in URLs or `localStorage`; NEVER report a URL (use the route pattern).

## 2. The copy component

- **Every Copy button is one component + one hook** (`useCopy` / `CopyButton` / `CopyFailure`); never a hand-written clipboard call. "Copied" is a 3-second tooltip and an icon swap, announced once via a `role="status"` region; a clipboard failure shows an instruction under the button that stays until the next try.

## Pre-merge checklist

- [ ] Secrets out of the DOM until revealed; one-time secrets in component state only.
- [ ] Masked fields hold bullets; Copy works while masked.
- [ ] Sensitive values use the overlay blur, not a text shadow.
- [ ] Every Copy button uses the one hook and component; "Copied" announced once; failure stays until the next try.
- [ ] No token, key or email in a URL, storage or a client error report.
