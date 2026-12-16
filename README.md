# skills

The only skills library you need for building production-ready web apps: beautiful interfaces, secure backends, any coding agent.

Install once, and your agents pick up the right guidance whenever they touch an area of your project: the migration rules when they edit a migration, the enumeration rules when they build a sign-up flow, the accessibility and copy rules when they change a page. Agents keep that routing current as the project grows, including the conventions you state, and `/map` repairs whatever they miss. It works in any stack, with Claude Code, Codex, OpenCode and any agent that reads `AGENTS.md`.

## Install or update

Paste this into your coding agent from the root of a project. It installs the first time and updates after that; from then on, `/update-skills` runs the same procedure. The first install asks which parts you need (backend and API, UI, AI features, SEO), and later updates offer to add more.

```text
Install or update the skills and rules from https://github.com/harrisonclewis/skills in this project: shallow-clone it to a temp folder and follow skills/update-skills/SKILL.md from the clone. Don't commit anything.
```

## Workflow

Optional. Chatting with your coding agent is enough: `.ai/rules/` loads the right skills and rules for whatever it touches. If you like to work in a more structured way, these commands give each kind of work its own loop.

```mermaid
flowchart LR
    subgraph setup["Set up, once"]
        direction TB
        install["Install<br>copies the skills, runs /map"] --> setupDocs["/docs<br>sets up internal and public docs"]
        setupDocs --> firstAudit["/audit<br>gaps in the code you already have"]
    end

    subgraph change["Every change"]
        direction TB
        idea(["Notes, an idea or a bug"])
        idea -- "small" --> ask["Chat with your agent<br>.ai/rules loads the right skills"]
        idea -- "bug" --> fix["/fix<br>failing test first, then the root cause"]
        idea -- "bigger" --> triage["/triage<br>sorts notes into work"]
        triage --> writePlan["/write-plan<br>you confirm the decisions"]
        writePlan --> build["/build<br>or /overnight for the whole queue"]
        build -. "UI change" .-> verify["/ui-verify<br>every state, phone and desktop"]
        verify -.-> check
        build --> check["/audit --changes<br>quick audit of what changed"]
        ask --> check
        realign["/realign<br>Re-read project rules, check the work, and fix what was missed"]
        ask -. "Long session or missed rules" .-> realign
        realign -.-> check
        fix --> check
        check --> commit["/commit<br>or /ship for a plan"]
        commit --> pr["/pr<br>push and open a mapped PR<br>or /push for no PR"]
        pr -- "next change" --> idea
    end

    subgraph later["Over time"]
        direction TB
        subgraph upkeep["Keep it current, every few weeks"]
            direction TB
            update["/update-skills<br>latest skills and conventions"] --> remap["/map<br>rules back in sync"]
            remap --> syncDocs["/docs<br>docs match the app again"]
            syncDocs --> audit["/audit<br>before a release, after a large merge<br>its fix plan goes to /build"]
            audit --> release["/release"]
        end
        subgraph breaks["When something breaks"]
            direction TB
            incident["/incident<br>live attack, leak or outage<br>follow-up fixes go to /write-plan"]
        end
        upkeep ~~~ breaks
    end

    setup -- "fix plan" --> change
    change ~~~ later
```

## Audit your app

Run an audit after installing into an existing app, and again later to catch drift. It checks your code against the skills, hunts for security and logic bugs, and writes each verified issue with a phased fix plan to `.agents/audits/<date>/`. Before you ship a change, `/audit --changes` runs a quick audit of just that change.

```text
/audit                  audit the project and write a fix plan
/audit http             audit one area or skill
/audit --fix            audit, then build the fixes (never pushes)
/audit --changes        quick audit of what isn't on your default branch yet
/audit --changes HEAD   quick audit of uncommitted changes only
```

## Skills

Each group is one skill with a reference per job. Agents load a group when they work in its area, and `.ai/rules/` points them at the exact references (`backend/database` is the `backend` skill's database reference). You can also invoke a group directly (`/design`).

### Backend: [`backend`](skills/backend/SKILL.md)

How the server side is built in any stack.

- [**api**](skills/backend/references/api.md): Designs HTTP JSON endpoints, from **request flow** and **error shape** to **status codes**, **strict input**, **public IDs** and **tenant scoping**.
- [**api-lists**](skills/backend/references/api-lists.md): The API contract for **paginated lists**, with **page and cursor envelopes**, **search**, **filters** and **fixed sort maps**.
- [**database**](skills/backend/references/database.md): Builds persistence with **safe SQL**, **transactions and lock order**, **migrations**, the **new-table checklist**, **factories** and **seeders**.
- [**domain-events**](skills/backend/references/domain-events.md): Records **audit events** in the change's transaction and runs side effects through the **outbox** and **idempotent listeners**.

### Accounts: [`accounts`](skills/accounts/SKILL.md)

Account flows where an outsider learns nothing and only the inbox owner can act.

- [**enumeration**](skills/accounts/references/enumeration.md): Keeps every signed-out flow from revealing whether an **account, address or hidden resource** exists, through any channel, **tested byte for byte**.
- [**sign-up**](skills/accounts/references/sign-up.md): Sign-up where **no account exists until the inbox answers**, and every step looks the same for any address.
- [**sign-in**](skills/accounts/references/sign-in.md): Sign-in with the **dummy hash**, the **account lock**, **TOTP and recovery codes**, **fresh proof** and **sessions**.
- [**account-changes**](skills/accounts/references/account-changes.md): **Password reset and change**, **email change**, **account and tenant deletion** and the **security notices** they send.
- [**invitations**](skills/accounts/references/invitations.md): **Tenant invitations** and **email blocks** that reveal nothing about the address.
- [**tokens**](skills/accounts/references/tokens.md): **API keys**, **emailed codes and links**, **idempotency keys**, **redirects** and **`?next=` allowlists**.

### Security: [`security`](skills/security/SKILL.md)

The rules every line follows and the controls every request passes.

- [**defaults**](skills/security/references/defaults.md): The baseline every line follows: **secrets at rest**, **injection and XSS**, **logging**, **cached data**, **refuse-to-start config** and **dependency hygiene**.
- [**csrf-and-headers**](skills/security/references/csrf-and-headers.md): **CSRF and Origin checks** on every mutation, **CORS**, **response headers**, **CSP** and **request caps**.
- [**authorisation**](skills/security/references/authorisation.md): **One grants table**, a **permission on every mutation**, **in-transaction rechecks** and **fresh proof for sensitive actions**.
- [**rate-limits**](skills/security/references/rate-limits.md): **Budgets**, **feature limits**, **quotas under a lock**, **challenge and block levels** and **CAPTCHA**.
- [**privacy**](skills/security/references/privacy.md): The **data map**, **tiered retention**, **minimisation**, **erasure and export**, **cookies** and **audit lines**.
- [**admin-console**](skills/security/references/admin-console.md): The **hidden admin door**, a **separate MFA session**, **CLI-only roles**, **step-up with a reason** and **audited reads and writes**.

### AI features

- [**ai-features**](skills/ai-features/SKILL.md): LLM, RAG, agent and MCP features where **context is untrusted**, **tools act with the user's authority**, **side effects need confirmation** and **spend is capped**.

### Production: [`production`](skills/production/SKILL.md)

Running the app: configuration, visibility, deploys, mail and serving.

- [**config**](skills/production/references/config.md): **Refusing to start insecure**, **secret stores**, **trusted proxies** and **key rotation**.
- [**env-files**](skills/production/references/env-files.md): **`.env.example`**, the committed **`.env.testing`** and the wrapper that keeps **`.env` out of tests**.
- [**observability**](skills/production/references/observability.md): **Structured logs**, **scrubbed errors**, **request IDs**, **metrics** and **health checks** that never log what a request carried.
- [**alerting**](skills/production/references/alerting.md): **One definition per signal**, **damped alerts**, **uptime checks and heartbeats**, and **signed webhooks** with SSRF guards.
- [**deployment**](skills/production/references/deployment.md): **One immutable image**, **expand/contract migrations**, **two database roles**, **health checks** and **destructive-command guards**.
- [**email**](skills/production/references/email.md): **Transactional email** from listeners, **autoescaped templates**, the **block list** and **deliverability**.
- [**web-delivery**](skills/production/references/web-delivery.md): Builds and serves the frontend with **prerendering**, **cache headers**, **CSP hashes**, the **admin bundle** and the **dev proxy**.

### Frontend: [`frontend`](skills/frontend/SKILL.md)

How pages load and change data, place actions, show lists and route.

- [**ui-data**](skills/frontend/references/ui-data.md): Loads data through **one cached resource hook**, changes it through **one action hook**, and keeps effects clean under **dev double-render**.
- [**ui-forms**](skills/frontend/references/ui-forms.md): **Button placement and style**, **forms**, **dialogs**, **confirmations** and **read-only fields**.
- [**ui-lists**](skills/frontend/references/ui-lists.md): **URL-driven tables and lists** with **search**, **sort**, **pagination**, **filters** and **table states**.
- [**ui-routing**](skills/frontend/references/ui-routing.md): **One route registry**, **typed URL helpers**, **persistent layouts**, **tabs**, **IDs from the URL** and **return paths**.
- [**ui-secrets**](skills/frontend/references/ui-secrets.md): **Secrets out of the DOM** until revealed, **one-time secrets**, **sensitive values** and the **Copy button**.

### SEO: [`seo`](skills/seo/SKILL.md)

Optional skill for public, indexable web apps: crawlability, rendering, bots, structured data, content quality, migrations, indexing and search measurement.

- [**crawl-and-index**](skills/seo/references/crawl-and-index.md): **Canonical URLs**, **redirects and status codes**, **robots directives and preview controls**, **robots.txt**, **sitemaps**, **pagination/facets/search**, **internal and outbound links**, **hreflang** and **URL structure**.
- [**rendering-and-metadata**](skills/seo/references/rendering-and-metadata.md): **Server-rendered HTML**, **mobile-first parity**, **JavaScript pitfalls**, **titles, meta and headings**, **framework metadata pitfalls**, **Core Web Vitals budgets** and **responsive images**.
- [**bots-and-ai-search**](skills/seo/references/bots-and-ai-search.md): **Googlebot, Bingbot and AI crawler tokens**, **robots.txt policy**, **WAF/CDN allowlists**, **GEO/AI-search guidance** and **measurement**.
- [**structured-data**](skills/seo/references/structured-data.md): **JSON-LD and `@graph`/`@id`**, **active schema types**, **safe serialization**, **validation**, **rich-result eligibility** and **2026 retirements**.
- [**content-quality**](skills/seo/references/content-quality.md): **Search intent**, **thin and duplicate content**, **programmatic and scaled page generation**, **site reputation and expired domains**, **honest E-E-A-T** and **titles matched to intent**.
- [**site-migrations**](skills/seo/references/site-migrations.md): **Redirect maps from real URLs**, **one-hop redirects**, **parity checks**, **sitemap and Change of Address cutover**, **monitoring**, **rollback** and **long-term redirects**.
- [**index-submission**](skills/seo/references/index-submission.md): **Google Search Console**, **IndexNow**, **Bing Webmaster Tools API**, **post-deploy verification** and **free-route limits**.
- [**measurement-and-audit**](skills/seo/references/measurement-and-audit.md): **Search Console and GA4 APIs**, **CrUX field CWV**, **server logs** and **evidence discipline**.
- [**audit-rubric**](skills/seo/references/audit-rubric.md): **P0/P1/P2 SEO checks**, **safe read-only verification**, **scope rows** and **audit evidence**.

### Design: [`design`](skills/design/SKILL.md)

How interfaces look, move, read and work for everyone.

- [**design-system**](skills/design/references/design-system.md): **One styling approach**, **role-named tokens**, **variants**, **overlays and z-index**, **toasts** and **surfaces**.
- [**colour**](skills/design/references/colour.md): **Colour ramps**, **semantic tokens**, **dark mode** and **measured contrast**.
- [**typography**](skills/design/references/typography.md): The **type scale**, **font loading**, **wrapping and truncation**, **numbers** and **input sizes**.
- [**layout**](skills/design/references/layout.md): **Grouping and spacing**, **visual and DOM order**, **container queries**, **overflow** and **RTL**.
- [**motion**](skills/design/references/motion.md): **When to animate**, **sized durations and easing**, and **reduced motion**.
- [**accessibility**](skills/design/references/accessibility.md): **Keyboard and focus**, **names**, **live regions**, **forms**, **hit areas**, **charts** and **zoom and reflow**.
- [**ux-copy**](skills/design/references/ux-copy.md): Every visible word: **voice**, **sentence case**, **actions and confirmations**, **errors**, **plurals** and **typography**.

### Testing: [`testing`](skills/testing/SKILL.md)

What to test at each tier and how each kind of test is built.

- [**strategy**](skills/testing/references/strategy.md): What is **worth testing at each tier**, **fakes and golden files**, **performance budgets** and what to run **before claiming done**.
- [**api-tests**](skills/testing/references/api-tests.md): **Integration tests on a real database**, the **cases every endpoint needs**, **permission matrices** and **contract drift**.
- [**security-tests**](skills/testing/references/security-tests.md): **Race**, **enumeration**, **log-leak**, **token** and **rate-limit** tests.
- [**ui-tests**](skills/testing/references/ui-tests.md): **Frontend unit tests** with an **API stub table**, and **e2e runs** against the production build.
- [**test-databases**](skills/testing/references/test-databases.md): **Guarded test databases** and **parallel e2e runs** with **port locks**.

### Codebase: [`codebase`](skills/codebase/SKILL.md)

Naming, structure, checks, the dev loop, CI, docs and working on a shared machine.

- [**structure**](skills/codebase/references/structure.md): Decides **where code goes** and **what may import what**, from the route registry and handler layers to frontend folders and test placement.
- [**naming**](skills/codebase/references/naming.md): Sets one naming vocabulary across **routes**, **handlers**, **pages**, **client calls**, **permissions**, **events** and **rate limits**, based on Laravel resource actions.
- [**convention-checks**](skills/codebase/references/convention-checks.md): **Convention checks written as tests**, **fixing the name, not the check**, **comment style** and the **fixed vocabulary**.
- [**dev-loop**](skills/codebase/references/dev-loop.md): **One command surface** for laptops and CI, **`make dev`**, **Docker Compose**, the **check gate** and **operator commands**.
- [**ci**](skills/codebase/references/ci.md): A **CI pipeline** that runs the **same commands as a laptop** and **fails on everything**.
- [**docs**](skills/codebase/references/docs.md): The **internal docs folder** kept true, **plans before architectural changes** and **decisions recorded with dates**.
- [**public-docs**](skills/codebase/references/public-docs.md): **User-facing docs** kept true to the app, in **generator-neutral Markdown** a docs site can build, with **no internals exposed**.
- [**agent-etiquette**](skills/codebase/references/agent-etiquette.md): Working on a **shared machine**, **heavy runs**, **destructive actions** and an **honest completion report**.

## Commands

You run these; agents never load them on their own (`/build`, or in an agent without slash commands, "run the build skill").

- [**update-skills**](skills/update-skills/SKILL.md): Installs or updates the **skills and rules** from the repository: **bundles**, **agents and scope**, your **`.ai/skills.json`**, the **`map`** run, and a report of every file changed.
- [**map**](skills/map/SKILL.md): Maps project **folders** to **rule files**: writes `.ai/rules/`, its **index**, the `AGENTS.md` block and the Claude Code wiring, and repairs drift; **`--check`** reports without writing.
- [**audit**](skills/audit/SKILL.md): Checks an existing app **against the installed skills**: **one issue file per gap** with evidence, a **drift comparison**, a **phased fix plan** (`plan/` folder), **`--changes`** for a quick audit of what you're about to ship, and **`--fix`** to build the fixes unattended.
- [**docs**](skills/docs/SKILL.md): Sets up and syncs your **internal** and **public docs**: a **report of stale, missing and leaked pages** before any edit, and **nothing invented**; **`--check`** reports only.
- [**fix**](skills/fix/SKILL.md): Fixes **one bug**: a **failing test first**, the **root cause**, a **sibling sweep**, a **regression test**, and a hand-off to `write-plan` or a **security review** when the fix grows.
- [**realign**](skills/realign/SKILL.md): Puts a drifted session **back on the rules**: re-reads them from disk, checks the change, fixes what was missed, and ends with the **rules in force**; **`--check`** reports only, **`--skip-code`** skips the code checks.
- [**triage**](skills/triage/SKILL.md): Turns **raw notes** into routed work: a **notes batch**, a **plan** or a **question**.
- [**write-plan**](skills/write-plan/SKILL.md): Writes a **plan folder**: a README and one **phase** per reviewable commit, with **decisions**, **Goals** as the completion gate and an **index row**.
- [**build**](skills/build/SKILL.md): Builds one plan or phase through the loop: **builder**, **diff check**, **blind security review**, **fixes**, **docs**, **checks**, the **phase's Goals** and a **findings file**.
- [**overnight**](skills/overnight/SKILL.md): Builds the queue **unattended** with **recorded defaults**, the **`read/` hand-off folder** and **parallel worktrees**.
- [**commit**](skills/commit/SKILL.md): Commits the current changes, or **only the part you name** (`/commit only the search feature`), as **`kind: message`**, **one kind per commit**, with **secret checks**; **`--new-branch`** or **`--branch=dev`** picks the branch. Never pushes.
- [**push**](skills/push/SKILL.md): Pushes the current branch after checking **every outgoing commit for secrets**; never forces.
- [**ship**](skills/ship/SKILL.md): **Commits** a reviewed plan securely; the push and **PR** go through `push` and `pr`, only with your go-ahead.
- [**pr**](skills/pr/SKILL.md): Turns the branch and uncommitted changes into a **published GitHub PR** with a **mapped body**: **impact map**, **review walkthrough**, **safety axes** and **verification**.
- [**release**](skills/release/SKILL.md): Cuts and publishes a release of any package with **preflight**, **every check on the release commit**, release notes in **one fixed structure**, the **user's go-ahead**, an **annotated tag**, **checked assets** and **fix-forward** rules, reading each project's facts from its `RELEASING.md`.
- [**code-rename**](skills/code-rename/SKILL.md): Renames a **symbol, route or the product** in its own commit, with the old name grepped out.
- [**incident**](skills/incident/SKILL.md): The on-call runbook: **detect**, **triage**, **contain**, **scope**, **notify within 72 hours**, **record** and **review**.
- [**ui-verify**](skills/ui-verify/SKILL.md): **Sees every state** of a UI change, the **stress cases** and **phone and desktop widths** before it's called done.

## Credits

These skills build on ideas from [jakubkrehel/skills](https://github.com/jakubkrehel/skills) and [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill). See [CREDITS.md](CREDITS.md).

## License

[MIT](LICENSE)
