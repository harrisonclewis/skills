---
name: csrf-and-headers
description: How request security middleware is built in any stack - Origin, Sec-Fetch-Site, JSON content type and CSRF tokens on every mutation, plus CORS, response headers, CSP and request size/time caps. Use when writing the security middleware, API client CSRF handling, headers, CSP or caps.
---

# CSRF, Origin, headers, CSP and caps

For every mutation (anything except GET, HEAD, OPTIONS), browser routes MUST check Origin and the CSRF token before the handler runs, and every response carries the fixed security headers. The route group selects browser or machine security; never branch on the presence of an `Authorization` header. Bearer/API-key routes are in `tokens`; rate limits are `rate-limits`.

## When to use

- Writing or changing the request security middleware.
- Adding CSRF handling to the API client.
- Adding a response header, a CSP rule or a request cap/timeout.

## Reference

| File | Read when |
| --- | --- |
| [references/csrf-and-headers.md](references/csrf-and-headers.md) | Middleware pseudocode, the full header table, CSP and the middleware order |

## 1. CSRF, Origin and CORS

| Check | Rule | Fails with |
| - | - | - |
| Origin | `Origin` header **exactly equals** the configured app origin (scheme+host+port). Missing Origin on a mutation = refuse | 403 |
| Fetch metadata | `Sec-Fetch-Site: cross-site` = refuse | 403 |
| Content type | `Content-Type: application/json` (DELETE without a body exempt). Forms can't send JSON cross-site without a preflight | 415 |
| CSRF token | Signed-in mutations send `X-CSRF-Token`: an independent random token issued with the session, compared in constant time | 403 |

- **NEVER** enable CORS for the browser API. One origin serves pages and API. NEVER `Access-Control-Allow-Origin: *` with credentials, and NEVER reflect the request's Origin.
- **NEVER** make GET change state.
- The CSRF token lives in memory (the session context), returned by login/sign-up/`me`; the API client attaches it automatically. Not in storage or URLs.
- Machine routes (bearer API keys) use a different, explicitly selected middleware branch: see `tokens`.

Detail and middleware pseudocode: [references/csrf-and-headers.md](references/csrf-and-headers.md).

## 2. Headers, CSP and request caps

- **API responses:** `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and a server-generated `X-Request-ID`.
- **HTML pages:** CSP with `script-src 'self'` plus the **SHA-256 hashes** of the page's own inline scripts, computed from the built files at startup or build. **NEVER `'unsafe-inline'` or `'unsafe-eval'` for scripts.** `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'none'`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, HSTS in production.
- **NEVER load third-party resources** (CDN scripts, fonts, analytics, embeds). Self-host fonts and assets. A third-party script runs with full access to your users' sessions; a third-party font or image leaks every page view. Any exception is one named origin, added to CSP only while configured, and documented.
- The app shell and any page holding user data is `no-store`; only content-hashed assets get long cache lifetimes.
- **Caps:** request body (e.g. **16 KiB** default, raise per route only when needed), headers (e.g. 16 KiB), a per-request deadline (e.g. **10 s**), server read/write/idle timeouts. Unbounded input is a denial of service.
- 500s answer a generic message plus the request ID, never the error.

Detail, the header table, CSP and the middleware order: [references/csrf-and-headers.md](references/csrf-and-headers.md).

## Pre-merge checklist

- [ ] Every new mutation is behind Origin + Sec-Fetch-Site + JSON + CSRF (browser) or bearer + scope (machine), selected by route.
