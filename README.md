# skills

A collection of agent skills for building production web apps, from API design and authentication to testing, hardening and shipping with AI agents. Each skill covers one job, so an agent loads only what the task needs and you can invoke any of them directly.

## Install

```bash
npx skills add harrisonclewis/skills
```

Or as a Claude Code plugin:

```bash
/plugin marketplace add harrisonclewis/skills
/plugin install skills@skills
```

Skills marked ⌘ are commands: the agent never loads them on its own, you run them (`/build`, or `/skills:build` in the plugin).

## Skills for building the backend

### API and data

- [**api**](skills/api/SKILL.md): Designs HTTP JSON endpoints, from **request flow** and **error shape** to **status codes**, **strict input**, **public IDs** and **tenant scoping**.
- [**api-lists**](skills/api-lists/SKILL.md): The API contract for **paginated lists**, with **page and cursor envelopes**, **search**, **filters** and **fixed sort maps**.
- [**database**](skills/database/SKILL.md): Builds persistence with **safe SQL**, **transactions and lock order**, **migrations**, the **new-table checklist**, **factories** and **seeders**.
- [**domain-events**](skills/domain-events/SKILL.md): Records **audit events** in the change's transaction and runs side effects through the **outbox** and **idempotent listeners**.
- [**naming**](skills/naming/SKILL.md): Sets one naming vocabulary across **routes**, **handlers**, **pages**, **client calls**, **permissions**, **events** and **rate limits**, based on Laravel resource actions.

### Accounts

- [**enumeration**](skills/enumeration/SKILL.md): Keeps every signed-out flow from revealing whether an **account, address or hidden resource** exists, through any channel, **tested byte for byte**.
- [**sign-up**](skills/sign-up/SKILL.md): Sign-up where **no account exists until the inbox answers**, and every step looks the same for any address.
- [**sign-in**](skills/sign-in/SKILL.md): Sign-in with the **dummy hash**, the **account lock**, **TOTP and recovery codes**, **fresh proof** and **sessions**.
- [**account-changes**](skills/account-changes/SKILL.md): **Password reset and change**, **email change**, **account and tenant deletion** and the **security notices** they send.
- [**invitations**](skills/invitations/SKILL.md): **Tenant invitations** and **email blocks** that reveal nothing about the address.

### Security

- [**security**](skills/security/SKILL.md): The baseline every line follows: **secrets at rest**, **injection and XSS**, **logging**, **cached data**, **refuse-to-start config** and **dependency hygiene**.
- [**csrf-and-headers**](skills/csrf-and-headers/SKILL.md): **CSRF and Origin checks** on every mutation, **CORS**, **response headers**, **CSP** and **request caps**.
- [**authorisation**](skills/authorisation/SKILL.md): **One grants table**, a **permission on every mutation**, **in-transaction rechecks** and **fresh proof for sensitive actions**.
- [**tokens**](skills/tokens/SKILL.md): **API keys**, **emailed codes and links**, **idempotency keys**, **redirects** and **`?next=` allowlists**.

### Production

- [**rate-limits**](skills/rate-limits/SKILL.md): **Budgets**, **feature limits**, **quotas under a lock**, **challenge and block levels** and **CAPTCHA**.
- [**observability**](skills/observability/SKILL.md): **Structured logs**, **scrubbed errors**, **request IDs**, **metrics** and **health checks** that never log what a request carried.
- [**alerting**](skills/alerting/SKILL.md): **One definition per signal**, **damped alerts**, **uptime checks and heartbeats**, and **signed webhooks** with SSRF guards.
- [**admin-console**](skills/admin-console/SKILL.md): The **hidden admin door**, a **separate MFA session**, **CLI-only roles**, **step-up with a reason** and **audited reads and writes**.
- [**privacy**](skills/privacy/SKILL.md): The **data map**, **tiered retention**, **minimisation**, **erasure and export**, **cookies** and **audit lines**.
- [**email**](skills/email/SKILL.md): **Transactional email** from listeners, **autoescaped templates**, the **block list** and **deliverability**.
- [**config**](skills/config/SKILL.md): **Refusing to start insecure**, **secret stores**, **trusted proxies** and **key rotation**.
- [**deployment**](skills/deployment/SKILL.md): **One immutable image**, **expand/contract migrations**, **two database roles**, **health checks** and **destructive-command guards**.
- [**web-delivery**](skills/web-delivery/SKILL.md): Builds and serves the frontend with **prerendering**, **cache headers**, **CSP hashes**, the **admin bundle** and the **dev proxy**.
- [**incident**](skills/incident/SKILL.md) ⌘: The on-call runbook: **detect**, **triage**, **contain**, **scope**, **notify within 72 hours**, **record** and **review**.

## Skills for building the frontend

### Pages and data

- [**ui-routing**](skills/ui-routing/SKILL.md): **One route registry**, **typed URL helpers**, **persistent layouts**, **tabs**, **IDs from the URL** and **return paths**.
- [**ui-data**](skills/ui-data/SKILL.md): Loads data through **one cached resource hook**, changes it through **one action hook**, and keeps effects clean under **dev double-render**.
- [**ui-lists**](skills/ui-lists/SKILL.md): **URL-driven tables and lists** with **search**, **sort**, **pagination**, **filters** and **table states**.
- [**ui-forms**](skills/ui-forms/SKILL.md): **Button placement and style**, **forms**, **dialogs**, **confirmations** and **read-only fields**.
- [**ui-secrets**](skills/ui-secrets/SKILL.md): **Secrets out of the DOM** until revealed, **one-time secrets**, **sensitive values** and the **Copy button**.

### Design

- [**design-system**](skills/design-system/SKILL.md): **One styling approach**, **role-named tokens**, **variants**, **overlays and z-index**, **toasts** and **surfaces**.
- [**typography**](skills/typography/SKILL.md): The **type scale**, **font loading**, **wrapping and truncation**, **numbers** and **input sizes**.
- [**colour**](skills/colour/SKILL.md): **Colour ramps**, **semantic tokens**, **dark mode** and **measured contrast**.
- [**layout**](skills/layout/SKILL.md): **Grouping and spacing**, **visual and DOM order**, **container queries**, **overflow** and **RTL**.
- [**motion**](skills/motion/SKILL.md): **When to animate**, **sized durations and easing**, and **reduced motion**.

### Words and access

- [**ux-copy**](skills/ux-copy/SKILL.md): Every visible word: **voice**, **sentence case**, **actions and confirmations**, **errors**, **plurals** and **typography**.
- [**accessibility**](skills/accessibility/SKILL.md): **Keyboard and focus**, **names**, **live regions**, **forms**, **hit areas**, **charts** and **zoom and reflow**.
- [**ui-verify**](skills/ui-verify/SKILL.md) ⌘: **Sees every state** of a UI change, the **stress cases** and **phone and desktop widths** before it's called done.

## Skills for keeping a codebase healthy

- [**structure**](skills/structure/SKILL.md): Decides **where code goes** and **what may import what**, from the route registry and handler layers to frontend folders and test placement.
- [**testing**](skills/testing/SKILL.md): What is **worth testing at each tier**, **fakes and golden files**, **performance budgets** and what to run **before claiming done**.
- [**api-tests**](skills/api-tests/SKILL.md): **Integration tests on a real database**, the **cases every endpoint needs**, **permission matrices** and **contract drift**.
- [**security-tests**](skills/security-tests/SKILL.md): **Race**, **enumeration**, **log-leak**, **token** and **rate-limit** tests.
- [**ui-tests**](skills/ui-tests/SKILL.md): **Frontend unit tests** with an **API stub table**, and **e2e runs** against the production build.
- [**dev-loop**](skills/dev-loop/SKILL.md): **One command surface** for laptops and CI, **`make dev`**, **Docker Compose**, the **check gate** and **operator commands**.
- [**env-files**](skills/env-files/SKILL.md): **`.env.example`**, the committed **`.env.testing`** and the wrapper that keeps **`.env` out of tests**.
- [**test-databases**](skills/test-databases/SKILL.md): **Guarded test databases** and **parallel e2e runs** with **port locks**.
- [**ci**](skills/ci/SKILL.md): A **CI pipeline** that runs the **same commands as a laptop** and **fails on everything**.
- [**docs**](skills/docs/SKILL.md): The **docs folder** kept true, **plans before architectural changes** and **decisions recorded with dates**.
- [**convention-checks**](skills/convention-checks/SKILL.md): **Convention checks written as tests**, **fixing the name, not the check**, **comment style** and the **fixed vocabulary**.
- [**agent-etiquette**](skills/agent-etiquette/SKILL.md): Working on a **shared machine**, **heavy runs**, **destructive actions** and an **honest completion report**.
- [**rename**](skills/rename/SKILL.md) ⌘: Renames a **symbol, route or the product** in its own commit, with the old name grepped out.

## Skills for shipping with agents

- [**triage**](skills/triage/SKILL.md) ⌘: Turns **raw notes** into routed work: a **notes batch**, a **plan** or a **question**.
- [**plan**](skills/plan/SKILL.md) ⌘: Writes a **plan** with **decisions and recommendations**, and queues it in the **plans index**.
- [**build**](skills/build/SKILL.md) ⌘: Builds one plan through the loop: **builder**, **diff check**, **blind security review**, **fixes**, **docs** and a **findings file**.
- [**overnight**](skills/overnight/SKILL.md) ⌘: Builds the queue **unattended** with **recorded defaults**, the **`read/` hand-off folder** and **parallel worktrees**.
- [**ship**](skills/ship/SKILL.md) ⌘: **Commits** a reviewed plan, then **pushes** and opens a **PR** only with your go-ahead.
- [**release**](skills/release/SKILL.md) ⌘: Cuts and publishes a release of any package with **preflight**, **every check on the release commit**, release notes in **one fixed structure**, the **user's go-ahead**, an **annotated tag**, **checked assets** and **fix-forward** rules, reading each project's facts from its `RELEASING.md`.

## License

[MIT](LICENSE)
