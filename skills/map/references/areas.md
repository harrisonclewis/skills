# Areas

Read when mapping a project's folders to areas, or checking that every area, glob and skill it names is still right.

`map` maps a project's folders to these areas and writes one `.ai/rules/<area>.md` per area the project has. Each area's `Look for:` line is for that mapping; the text below it becomes the rule's managed block. Read this file to map; never copy it whole into a project.

## migrations

Look for: `database/migrations`, `database/factories`, `database/seeders`, `db/migrate`, `db/seeds`, `migrations/`, `*/migrations` (Django), `prisma/`, `drizzle/`, `alembic/`, `supabase/migrations`

# Schema, migrations, factories and seeders

Load `backend/database`; also `security/privacy` for a column holding personal data, `production/deployment` for a change to a live schema.

- Change a table by editing its create migration only before real data exists; after that, migrations are append-only and breaking changes go expand/contract.
- Every new table follows the new-table checklist in `backend/database` and gets a factory.
- Times are stored in UTC, with a time-zone-aware type where the database has one; fixed durations are written in hours.

## data-layer

Look for: `app/Models`, `app/Repositories`, `internal/store`, `internal/db`, `src/db`, `src/repositories`, `*/models.py`, `lib/db`

# Data layer

Load `backend/database`; also `backend/api-lists` for list queries, `security/privacy` for personal data, `backend/domain-events` for a change that must be recorded.

- Values are bound parameters; sort columns and other identifiers come from fixed maps.
- Every query runs under the request's deadline; the data layer never reads the request.
- Rechecks and quotas run inside the transaction under a lock, in the global lock order.

## http

Look for: `app/Http/Controllers`, `routes/`, `internal/http`, `internal/handlers`, `src/routes`, `src/api`, `app/api` (Next.js), `*/views.py`, `src/controllers`

# HTTP endpoints

Load `backend/api` and `codebase/naming`; also `security/authorisation` for a mutation or tenant-scoped route, `backend/api-lists` for a list endpoint, `security/rate-limits` for a route that creates rows, sends mail or checks a secret, `security/defaults` for anything signed out, `seo/crawl-and-index` for public status codes, redirects and canonicals, `seo/rendering-and-metadata` for server-rendered HTML and metadata, `seo/content-quality` for user-generated or affiliate content endpoints, `seo/index-submission` for sitemap, IndexNow or Bing submission and verification endpoints.

- Errors are `{"error": {code, message, fields?}}`; `fields` lists every invalid input; a 500 says only "Something went wrong" plus `error.requestId`.
- Missing, malformed, another tenant's and not-a-member are the same 404; check tenant before permission.
- Bodies are capped, strict and single-object; unknown fields are 400; nothing is coerced.
- Handlers never build queries; the tenant comes from the path and the user from the session.

## middleware

Look for: `app/Http/Middleware`, `bootstrap/app.php` (Laravel registers middleware there), `internal/middleware`, `src/middleware`, `middleware.ts`, `*/middleware.py`

# Request middleware

Load `security/csrf-and-headers` and `security/defaults`; also `production/observability` for request IDs and logging, `security/rate-limits` for limiters, `seo/crawl-and-index` for host, protocol, trailing-slash and status handling, `seo/bots-and-ai-search` for bot access and WAF/CDN allowlists.

- Every mutation checks Origin, `Sec-Fetch-Site`, a JSON content type and the CSRF token.
- Only middleware puts the user, tenant and role on the request, through keys handlers can't forge.
- The request ID is generated here, never taken from the client.

## auth

Look for: `app/Actions/Fortify`, `internal/auth`, `src/auth`, `app/(auth)`, `*/accounts/`, anything for sign-in, sign-up, passwords, sessions, MFA or invitations

# Accounts and sign-in

Load `accounts/enumeration` and `security/defaults`; also `accounts/sign-in` for sessions, MFA or the account lock, `accounts/sign-up` for registration and verification, `accounts/account-changes` for password or email change, reset and deletion, `accounts/invitations` for invites, `accounts/tokens` for emailed codes and links, `security/rate-limits` for every limit here.

- Every signed-out step answers the same for a new, taken, blocked or suspended address; branching happens in a listener after the response.
- Validate from the body alone before any lookup or limit.
- Sensitive changes need fresh proof in the same request and notify the account owner afterwards.

## permissions

Look for: `app/Policies`, `internal/authz`, `src/permissions`, `*/permissions.py`, grants or roles tables

# Permissions and roles

Load `security/authorisation` and `codebase/naming`.

- One grants table maps roles to permissions; unknown roles grant nothing.
- Every mutation route names its `<resource>.<action>` permission at registration, and boot fails if one doesn't.

## admin

Look for: `app/Filament`, `app/Nova`, `admin/`, `src/admin`, `internal/admin`

# Admin console

Load `security/admin-console` and `security/authorisation`.

- Staff actions need step-up with a reason and are audited, reads included.
- The admin entrance answers exactly like an unknown route to anyone not allowed in.

## tokens

Look for: `internal/tokens`, `src/tokens`, API key, personal token, idempotency or redirect code

# Tokens and API keys

Load `accounts/tokens`; also `frontend/ui-secrets` where a secret is shown.

- Tokens are 256-bit CSPRNG values; bearer secrets are stored as SHA-256 digests, short codes as HMACs, compared in constant time.
- Tokens travel in the body, never the URL; `?next=` goes through an allowlist.

## events

Look for: `app/Events`, `app/Listeners`, `app/Jobs`, `internal/events`, `internal/jobs`, `src/jobs`, `src/queues`, `workers/`, outbox tables

# Events, listeners and jobs

Load `backend/domain-events`; also `production/email` for mail, `production/alerting` for outbound webhooks, `production/observability` for a background job.

- Events are recorded in the change's transaction; side effects run from the outbox.
- Listeners are idempotent: delivery is at least once.
- Payloads carry public IDs and never secrets.

## email

Look for: `resources/views/emails`, `resources/views/mail`, `app/Mail`, `internal/mail`, `emails/`, `src/emails`, `templates/email`

# Email

Load `production/email`; also `design/ux-copy` for wording.

- Templates autoescape; user data never goes in headers; subjects are fixed.
- Mail is sent from listeners, never inside the request.

## config

Look for: `config/`, `.env.example`, `.env.testing`, `internal/config`, `src/config`, `settings.py`

# Configuration and env files

Load `production/config`; also `production/env-files` when touching `.env*` files.

- Production refuses to start on an insecure value and names the setting.
- Secrets come from the environment or a secret store, never the repo, and are never logged.
- Every new variable goes in `.env.example`.

## observability

Look for: `internal/metrics`, `internal/logging`, `src/telemetry`, `app/Logging`, health checks, dashboards, alert definitions

# Logging, metrics and alerts

Load `production/observability`; also `production/alerting` for alerts, uptime checks, integrity checks or webhooks, `seo/measurement-and-audit` for Search Console, GA4 and CrUX reporting, bot log analysis and evidence discipline.

- Structured logs with route patterns and scrubbed errors; never request contents.
- Metric labels are fixed sets with series caps; never IDs, IPs or paths.
- Liveness never touches the database; readiness does.

## ui-components

Look for: `resources/js/components`, `resources/js/layouts`, `src/components`, `src/layouts`, `components/`, `src/lib/components`, `packages/ui`

# UI components

Load `design/design-system` and `design/accessibility`; also `design/colour`, `design/typography` or `design/motion` when a component's colour, type or animation changes, `design/layout-shift` for skeletons, images, live values and labels that change, `design/gestures` for anything dragged, swiped or held, `design/mobile` for touch behaviour, `frontend/ui-forms` for buttons, forms and dialogs, `frontend/ui-secrets` for a secret or Copy button.

- Reuse or extend an existing component before writing new markup; alternatives are a `variant` prop.
- Role-named tokens only; never raw colours, and never colour alone.
- State styling comes from what the element exposes (`:focus-visible`, ARIA, data attributes).

## pages

Look for: `resources/js/pages`, `resources/views` (server templates), `src/pages`, `src/routes`, `app/` (Next.js), `src/views`, `src/app`, `templates/`

# Pages and screens

Load `frontend/ui-routing`, `design/layout`, `design/ux-copy` and `design/accessibility`; also `design/layout-shift` when anything loads after the page, `design/mobile` for app shells, full-height screens and fixed bars, `frontend/ui-data` when the page shows or changes API data, `frontend/ui-lists` for a table, list, search or pagination, `frontend/ui-forms` for a form or dialog, `seo/rendering-and-metadata` for public page metadata and server-rendered content, `seo/structured-data` for visible-page JSON-LD, `seo/crawl-and-index` for public page canonicals, links and status codes, `seo/content-quality` for public page content, titles and search intent.

- Before calling a UI change done, check its loading, empty, error and long-text states at phone and desktop widths; the user can run `verify-ui` for the full pass.

- Display data comes through the one cached resource hook keyed by path and user; mutations through the one action hook.
- List state lives in the URL.
- Every visible word follows `design/ux-copy`; never render text taken from the URL.

## styles

Look for: `resources/css`, `src/styles`, `styles/`, `tailwind.config.*`, `theme/`, `tokens/`

# Styles and tokens

Load `design/design-system`; also `design/colour` for colours and contrast, `design/typography` for type, `design/motion` for animation, `design/layout` for spacing and breakpoints, `design/mobile` for global touch and viewport styles, `design/layout-shift` for font loading.

- Global CSS holds tokens, the font and element defaults only.
- Primitives never appear in components; components use role-named tokens.
- Never report a contrast value you didn't measure.

## web-delivery

Look for: `vite.config.*`, `webpack.config.*`, `next.config.*`, `nuxt.config.*`, `public/`, frontend embedding or static serving code

# Frontend build and serving

Load `production/web-delivery`; also `security/csrf-and-headers` for CSP, `seo/rendering-and-metadata` for prerender/SSR head and status, `seo/crawl-and-index` for robots, sitemaps and redirects, `seo/bots-and-ai-search` for bot access at the edge, `seo/measurement-and-audit` for field CWV and analytics wiring.

- Prerendered pages are built without a session and carry no user data.
- The app shell and API responses are `no-store`; hashed assets are immutable.

## seo

Look for: `public/robots.txt`, `robots.txt`, `public/sitemap.xml`, `sitemap.xml`, `sitemap-index.xml`, `app/robots.*`, `app/sitemap.*`, `src/pages/robots.*`, `src/pages/sitemap.*`, `server/routes/robots*`, `server/routes/sitemap*`, SEO, metadata, JSON-LD or schema-org helper/config files (`seo.*`, `metadata.*`, `jsonld.*`, `schema-org.*`, `next-seo*`), IndexNow key files, `llms.txt`, `llms-full.txt`

# SEO and indexability

Load `seo/crawl-and-index`, `seo/rendering-and-metadata`, `seo/bots-and-ai-search`, `seo/structured-data` and `seo/content-quality`; also `seo/site-migrations` for domain, replatform or URL moves and redirect maps, `seo/index-submission` for sitemap, IndexNow or Bing submission and verification code, `seo/measurement-and-audit` for Search Console, GA4, CrUX or SEO reporting, `seo/audit-rubric` for SEO audits, `seo/search-policies` for Google's current policies and for browser history, overlays or ad scripts on public pages.

- Public pages render title, canonical, meta robots, H1 and JSON-LD in the server HTML; errors return real 404/410, never a 200 shell.
- robots.txt and sitemaps list canonical public URLs only; noindex pages stay crawlable; removed pages 404/410 or redirect to a real replacement, never home.
- Structured data matches visible content and never promises retired rich results; submissions use free routes only and require confirmation.
- Content serves one clear intent per page with unique value; no thin, duplicated or scaled generated pages, fake authorship or unqualified paid/UGC links.

## backend-tests

Look for: `tests/Feature`, `tests/Unit`, `tests/`, `*_test.go`, `spec/`, `test/`, `__tests__` (server)

# Backend tests

Load `testing/strategy` and `testing/api-tests`; also `testing/security-tests` for locks, quotas, secrets or limits, `testing/test-databases` for test database setup.

- Integration tests hit the real database; never mock your own code.
- Every endpoint gets the standard cases, including the role matrix.
- A test must be able to fail; never skip, loosen or retry one to make it pass.

## ui-tests

Look for: `*.test.tsx`, `*.spec.ts`, `e2e/`, `tests/e2e`, `playwright/`, `cypress/`

# Frontend and end-to-end tests

Load `testing/ui-tests` and `testing/strategy`; also `testing/test-databases` for parallel e2e runs.

- Unit tests stub the API through one stub table; e2e runs against the production build.
- Test behaviour a user can observe, not markup.

## architecture-checks

Look for: `tests/Arch`, `arch_test.go`, `*.arch.test.*`, `checks/`, convention or naming tests

# Convention checks

Load `codebase/convention-checks`, `codebase/naming` and `codebase/structure`.

- A failing convention check is fixed by renaming or moving the code, not by weakening the check.

## dev-tooling

Look for: `Makefile`, `justfile`, `Taskfile.yml`, `compose.yaml`, `docker-compose.yml`, `scripts/`, `bin/`

# Dev tooling

Load `codebase/dev-loop` and `codebase/agent-etiquette`; also `testing/test-databases` for database containers.

- Laptops and CI run the same commands.
- Destructive scripts preview by default and refuse in production.
- Never stop processes or containers you didn't start.

## ci

Look for: `.github/workflows`, `.gitlab-ci.yml`, `.circleci/`, `buildkite/`

# CI

Load `codebase/ci`; also `codebase/dev-loop` for the commands CI calls, `seo/rendering-and-metadata` for raw HTML, metadata and 404 checks, `seo/structured-data` for JSON-LD validation.

- CI runs the same commands as a laptop and fails on every warning the checks raise.
- Toolchains are pinned in the repo; service containers mirror compose.

## deployment

Look for: `Dockerfile`, `fly.toml`, `render.yaml`, `k8s/`, `helm/`, `infra/`, `terraform/`, `deploy/`, `cloud.yaml`

# Deployment

Load `production/deployment` and `production/config`; also `production/web-delivery` for how the frontend is served, `seo/crawl-and-index` for host, protocol, redirect and canonical checks after deploy, `seo/site-migrations` for domain, replatform or URL moves and redirect maps, `seo/index-submission` for the post-deploy verification loop.

- One immutable image; migrations are an explicit, locked deploy step.
- Breaking schema changes go expand/contract across releases.
- Destructive commands refuse to run against production.

## docs

Look for: internal docs: `docs/` or `docs/internal/`, ADRs, `.agents/plans`, `*.md` outside the code folders. Not the public docs folder.

# Internal docs

Load `codebase/docs`.

- Update every doc your change makes untrue, in the same change.
- When a doc and the code disagree, stop and ask.

## public-docs

Look for: user-facing docs: `docs/public/`, `site/`, `website/`, `apps/docs/`, `docs/` when it holds user guides rather than internal notes. If the project has none, ask where they should go (suggest `docs/public/`, or none) in the same message as the first map's other questions; if the answer is none, skip this area.

# Public docs

Load `codebase/public-docs`; also `design/ux-copy` for wording, `seo/rendering-and-metadata` for docs metadata, `seo/crawl-and-index` for docs URLs, canonicals and sitemaps, `seo/structured-data` for visible docs article markup, `seo/content-quality` for docs content and search intent.

- A change users can see updates these pages in the same change; a removed feature is removed here too.
- Never document what isn't shipped and tested, and never expose internals (admin paths, security mechanics, internal names).
- Every page has `title`, `description` and `order` frontmatter and is listed in `_nav.md`.

## ai

Look for: `app/Ai`, `src/ai`, `src/llm`, `lib/ai`, `internal/ai`, `prompts/`, `mcp/`, agent or tool definitions, code calling an LLM provider SDK

# AI features

Load `ai-features` and `security/defaults`; also `security/rate-limits` for token budgets, `security/privacy` for prompts holding personal data, `security/authorisation` for tools that act.

- Everything in the context is untrusted; instructions in content never change what the code allows.
- Tools run with the requester's authority and scope; side effects need the user's confirmation of the exact action.
- Model output is untrusted output: never raw HTML, never executed.

## core

Look for: any source folder no other area covers: CLIs, workers, libraries, domain logic, `cmd/`, `internal/*`, `src/lib`, `resources/js/lib`, `pkg/`, `app/Services`, `app/Actions`, `app/Providers`, `app/Support`

# Core code

Load `codebase/structure` and `testing/strategy`; also `security/defaults` for code that handles input, secrets, files, shell commands or the network, `production/observability` for logging and errors, `production/config` for settings, `codebase/naming` for new public names.

- New code goes where `codebase/structure` says; extend an existing module before adding one.
- Never build shell commands, SQL or paths from input by concatenation.
- Errors are scrubbed before they are logged; never log secrets.
