# Status codes and error bodies

Each status code has exactly one meaning across the whole API. Clients branch on `error.code` (and use the status for transport-level handling): `unauthenticated` signs the user out, `forbidden` shows "you can't do that", `not_found` shows the not-found page, `validation_failed` maps `error.fields` onto a form, `rate_limited`/`service_unavailable` back off and retry. If one code means two things, one of those client branches does the wrong thing.

## The error body

Every error response is `{"error": {...}}` with nothing else at the top level (no top-level `field` or state flag):

```json
422 {"error": {"code": "validation_failed", "message": "Check the highlighted fields.",
     "fields": [{"field": "name", "code": "required", "message": "Name is required."},
                {"field": "description", "code": "required", "message": "Description is required."}]}}
409 {"error": {"code": "last_owner", "message": "You're the last owner of this workspace."}}
500 {"error": {"code": "internal", "message": "Something went wrong. Please try again.", "requestId": "req_..."}}
```

| Key | Rule |
| - | - |
| `error.code` | Always present. A stable snake_case string from the catalogue below; clients branch on it and never parse `message`. A route uses a specific documented code when clients must tell causes apart (`last_owner`, `quota_reached`, ...), otherwise the status's generic code. |
| `error.message` | Always present. A short sentence a user can read and act on. Generic about internals: never SQL, exception text, file paths, upstream responses or "row not found in table X". |
| `error.fields` | Present only when one or more inputs are at fault; any 4xx can carry it (e.g. a 409 "already taken" on one input carries a one-entry list). An **ordered list**, never a key-to-message map. Each entry is `{field, code, message}`. `field` is the exact request JSON key (camelCase); nested inputs use a dot path with array indices (`members.0.email`). `code` is from the field vocabulary below. `message` names the field so it reads on its own. |
| `error.requestId` | Only on 500. The server's request ID, also in the `X-Request-ID` header and on every log line of that request. Users quote it to support; support finds the cause in the logs. |
| Documented data keys | Allowed inside `error` only when documented for that route and typed: a CAPTCHA `challenge` object (`{provider, siteKey, action}`), a capped list of blocking records (`workspaces: [{id, name}]`, at most 100). Never free-form debug data, never a generic `details` bag. Boolean state flags are not error keys; they are codes. |

### Field codes

`error.fields[].code` uses this shared vocabulary; add one only when no existing code fits, in the same change as this table.

| Code | Use for |
| - | - |
| `required` | A required input is missing, `null` or blank |
| `too_short` | A value is below its minimum length |
| `too_long` | A value is above its maximum length |
| `invalid_format` | A value's shape or characters are malformed (bad email syntax, control or invisible characters, bad token shape) |
| `invalid_value` | A well-formed value is not allowed (unknown enum value, wrong current password or code, confirmation mismatch, stale policy version) |
| `taken` | A unique value is already in use (where revealing that is acceptable) |

**Validation reports every failing field in one response**, first failed rule per field, in body order, as `error.fields`. It is a list, never a key-to-message map. The client validates the obvious rules itself first (see `frontend/ui-forms`) so the server's answer is the backstop.

### Code catalogue

Generic codes, one per error status:

| Status | Generic `code` | When |
| - | - | - |
| 400 | `bad_request` | The request can't be read: malformed JSON, unknown or mistyped field, oversized body, unknown/repeated/malformed query parameter, a cursor that isn't one of this list's rows |
| 401 | `unauthenticated` | No, expired or revoked session, or an ended multi-step sign-in |
| 403 | `forbidden` | Missing permission, bad Origin or CSRF token, acting on something addressed to another person, a blocked network |
| 404 | `not_found` | Not found, not yours, malformed ID, unknown route, hidden admin route |
| 405 | `method_not_allowed` | Known path, wrong method |
| 409 | `conflict` | Input is fine but the current state forbids it and no specific code applies |
| 410 | `gone` | A one-time code or link is no longer live and the client must restart the flow |
| 415 | `unsupported_media_type` | A mutation with a body without `Content-Type: application/json` |
| 422 | `validation_failed` | Parsed but invalid values, reported in `error.fields` |
| 428 | `challenge_required` | A rate limit's challenge level wants a solved CAPTCHA; includes the `challenge` object |
| 429 | `rate_limited` | This caller (IP, account, user) exceeded a rate limit; carries `Retry-After` |
| 500 | `internal` | An unexpected failure on our side; includes `requestId` |
| 503 | `service_unavailable` | Database unavailable, a shared limit reached, a required feature off, or the server draining; `Retry-After` where a retry makes sense |

Specific codes, documented for the route or condition where clients must tell causes apart:

| Code | Status | Meaning |
| - | - | - |
| `invalid_credentials` | 401 | Sign-in failed: wrong password, unknown email, malformed email or over-long password, with one identical body and code for all |
| `invalid_credential` | 401 | Bearer/API key failed: missing, malformed, unknown, wrong, revoked, expired or ineligible owner, with one identical body and code for all |
| `account_suspended` | 403 | Suspended account, revealed only after full proof |
| `account_locked` | 403 | Sign-in locked after repeated failures, revealed only after full proof |
| `step_up_required` | 403 | A privileged action needs a fresh code |
| `verification_required` | 403 | The signed-in account must verify its email before this route |
| `last_owner` | 409 | The action would leave a workspace or account without its last owner; a blocking-records list may accompany it |
| `code_pending` | 409 | A verification or email-change code has not been issued yet; no attempt was spent |
| `quota_reached` | 422 | A quota or business limit was reached, with no `fields` because no input is wrong |

A new code is part of the contract: add it to this table (with its status and when it applies) in the same change. Never reuse a code for a different cause or infer the cause from `message`.

**Codes never reveal more than the message and status already do.** Wherever responses must be identical, the `error.code` is identical too: wrong password and unknown email both answer `invalid_credentials`; every Bearer failure answers `invalid_credential`; missing, foreign and malformed IDs answer `not_found`; every hidden-admin route answer is `not_found`. A route-specific code must be earned by proof, just like a route-specific message.

### The 500

```http
HTTP/1.1 500 Internal Server Error
X-Request-ID: req_7Hq2LmN0pQ4sTu
Content-Type: application/json

{"error": {"code": "internal", "message": "Something went wrong. Please try again.", "requestId": "req_7Hq2LmN0pQ4sTu"}}
```

- One helper produces it (e.g. `internalError(w, r, err)`): it logs `err` with the request ID and writes the generic body. Handlers never write a 500 by hand, so nobody can accidentally put `err.Error()` in it.
- Panics are caught by the recovery middleware and answered the same way.
- The request ID is generated by the server for every request (a prefix + random base62, e.g. `req_` + 14). **Never** trust an incoming `X-Request-ID`: a client could make its request look like someone else's in the logs.

### Unknown routes

`/api/*` paths with no route answer `404 {"error": {"code": "not_found", "message": "Not found."}}` as JSON, never the web app's HTML shell. A known path with the wrong method answers `405` with code `method_not_allowed` (and an `Allow` header listing the methods it does take). Operator-only routes reached without the operator key answer exactly like an unknown route (404, including `not_found`), so their existence isn't advertised.

## The table

| Code | Use it for | Never for |
| - | - | - |
| 200 | `show`, `index`, `update` (with the updated record), named actions returning data | Creation (201) |
| 201 | `store`, and named actions that create something the caller receives (e.g. a new set of recovery codes) | Async work that hasn't happened yet (202) |
| 202 | Work happens after the response (a listener sends the email), or the answer must be identical whether or not something exists (password reset for any valid email, sign-up with an emailed code) | Anything already done |
| 204 | `destroy`, logout, idempotent cancels, checks whose only answer is "yes" | Anything with a body |
| 400 | The request can't be read: malformed JSON, not exactly one object, unknown field, wrong JSON type, body over the cap, unknown/repeated/malformed query parameter, an unknown filter token, a cursor that isn't one of this list's rows or no longer exists | A value that parses but breaks a rule (422) |
| 401 | Not authenticated: no session, expired or revoked session, wrong sign-in credentials, a multi-step sign-in whose challenge ended | A wrong *current* password while signed in (422) |
| 403 | Authenticated, the target is visible to you, but you may not: missing permission, bad Origin or CSRF token, acting on something addressed to another person (an invitation to another email), a suspended account, a blocked network | Hiding existence from non-members (404) |
| 404 | Not found, not yours, malformed ID, unknown route | Business-rule refusals |
| 405 | A known path with a method it doesn't take | |
| 409 | The input is valid but the current state forbids it: last owner would leave, a feature already on, a unique value already taken (where revealing that is acceptable), a pending step not ready yet | A malformed or out-of-range value (422) |
| 415 | POST, PATCH, or DELETE with a body, without `Content-Type: application/json` | |
| 422 | Parsed but invalid: one or more values break a rule (`validation_failed` with `fields`), a typed confirmation that doesn't match, a wrong current password or code (in `fields`), a quota reached (`quota_reached`, no `fields`) | Shape problems (400) |
| 429 | This caller (IP, account, user) exceeded a rate limit. `Retry-After: <seconds left in the window>` | Limits shared by everyone (503) |
| 500 | An unexpected failure on our side | Anything the client could fix |
| 503 | Database unavailable; a limit shared by everyone reached (global sign-ups, global resets); a feature switched off by configuration that the route depends on (mail off for password reset); readiness while the server drains. `Retry-After` where a retry makes sense | Per-caller limits (429) |

Two optional codes, only where the feature exists:

- **410 Gone:** a one-time code that is no longer live (expired, replaced, or its attempts used up), when the client must restart the flow rather than retype. Use code `gone`. If you don't need that distinction, use 422 `validation_failed` on the code field instead.
- **428 Precondition Required:** a rate limit's challenge level wants a solved CAPTCHA: `{"error": {"code": "challenge_required", "message": "Complete the check to continue.", "challenge": {"provider": "...", "siteKey": "...", "action": "login"}}}`; the client resends the same request with the token in a header. See `security/rate-limits`.

## Decision rules

### 400 vs 422

Ask "could I even read what they meant?". If not (bad JSON, unknown key, a string where a number belongs, `page=1e3`), it's 400 `bad_request`: a client bug, shown generically. If yes, and a rule says no (name too long, unknown enum value, wrong current password), it's 422 `validation_failed` with `fields`: a user error, shown on the form.

### 401 vs 422 for passwords

401 means "your session is not valid". The client reacts by clearing local state and redirecting to sign-in. So:

- Wrong password on **sign-in** -> 401 `invalid_credentials` (there's no session yet; the same 401, code and message for an unknown email and a wrong password, so the answer doesn't reveal which emails are registered).
- Wrong **current** password while signed in (change password, delete account, confirm a sensitive action) -> 422 `validation_failed` with `fields: [{"field": "currentPassword", "code": "invalid_value", "message": "Current password is incorrect."}]` (or `"password"`). A 401 here would sign the user out for a typo.

### 403 vs 404

Run the tenant/ownership check first. If the caller can't see the target at all, it's 404 `not_found` with the same body as a missing record. Only once the target is visible (they're a member) does a missing permission become 403 `forbidden`. Example, `DELETE /api/workspaces/wsp_A/projects/prj_X`:

| Caller | Answer |
| - | - |
| Not a member of `wsp_A` | 404 `not_found` |
| Member of `wsp_A`, `prj_X` belongs to `wsp_B` (even one they're also in) | 404 `not_found` |
| Member of `wsp_A`, `prj_X` is malformed (`prj_123`, `usr_...`) | 404 `not_found`, no query run |
| Viewer of `wsp_A` (no `project.destroy`) | 403 `forbidden` |
| Admin of `wsp_A` | 204 |

Subtle case: a member without permission asking for a sub-record that doesn't exist. Prefer checking permission before loading the sub-record (403 `forbidden`), since the member already knows the tenant exists and learns nothing new. For member management, a target outside this tenant is 404 `not_found` and a target whose role you can't assign is 403 `forbidden`.

### 409 vs 422

422: the request is wrong in itself and will stay wrong ("role must be one of ..."), reported as `validation_failed` with `fields`. 409: the request would be fine but the stored state conflicts, and it could succeed after the state changes (another owner is appointed, MFA is turned off first). Example: removing the last owner is 409 `last_owner`; giving someone the role `superuser` is 422 `validation_failed` on `role` with field code `invalid_value`. A 409 caused by one input (an already-taken value) carries a one-entry `fields` list with field code `taken`.

Quotas ("A workspace can have up to 1,000 projects.") are 422 `quota_reached` without `fields`: a business rule the request breaks, not a permission problem (403) and not a time-window limit (429).

### 202 and enumeration safety

When the existence of an account or address must not leak, every valid request gets the same status, code, body and timing:

```http
POST /api/auth/password-reset   {"email": "ada@example.com"}
-> 202 (whether or not an account uses that email)
```

The work (looking up the account, sending the link) happens in a listener after the response (see `backend/domain-events`). The same pattern covers sign-up with an emailed code: the inbox receives either a code or "you already have an account", and the API answers 202 either way.

Where revealing is accepted (sign-up without email verification), a taken email is 409 `conflict` with a generic message and a one-entry `fields` list (`field: "email"`, field code `taken`), and a blocked address gets **the same** 409, code and `fields` so the block list isn't revealed.

### 429 vs 503

429 is "you, slow down": it carries `Retry-After` for the caller's own window and code `rate_limited`. 503 is "everyone, slow down" or "we're degraded": a global limit, the database down, a required feature off, or the server shutting down, and code `service_unavailable`. Clients show different messages ("try again in 3 minutes" vs "the service is busy").

### Idempotent deletes and cancels

`destroy` of an existing record: 204. `destroy` of a missing record: 404 `not_found` (the client asked for a specific thing). Cancelling a singleton that may not exist (`DELETE /api/auth/email-change`, "cancel my pending request"): 204 either way, because the end state the caller asked for holds.

## Headers that travel with codes

| Header | When |
| - | - |
| `X-Request-ID` | Every response, including 404, 405 and 500 |
| `Retry-After` | 429 and 503 (integer seconds) |
| `Allow` | 405 |
| `Cache-Control: no-store` | Every API response (personal data must not sit in shared caches) |
| `Content-Disposition: attachment` | File downloads (data export) |
