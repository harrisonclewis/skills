# Bots and AI search

Read when configuring crawler access, robots.txt groups, WAF/CDN rules, AI-search policy, AI-training opt-outs, answer-first content, `llms.txt` or Markdown copies of pages.

Search crawlers, user-triggered fetchers and AI training crawlers are distinct. Decide policy per crawler, let verified search crawlers reach public pages, and treat GEO/AEO as honest technical SEO and useful content, not special files or tricks.

Related skills: `seo/crawl-and-index` (robots.txt mechanics), `security/rate-limits` (bot and abuse controls), `production/web-delivery` (CDN and serving), `seo/measurement-and-audit` (bot logs and reporting), `seo/search-policies` (live Google policies).

Crawler names, purposes and controls change; verify against each vendor's current documentation before writing an allowlist or policy.

## 1. Know which crawler is which

| Token | Operator | Purpose | robots.txt / control notes |
| --- | --- | --- | --- |
| `Googlebot` | Google | Search indexing, including mobile/desktop; also covers Search features | Allow for Search visibility; controls affect Search, Images, Video, News and Discover where applicable |
| `Googlebot-Image`, `Googlebot-News`, `Googlebot-Video` | Google | Images, News, video | Separate robots.txt groups; Search uses `Googlebot` too |
| `Bingbot` | Microsoft | Bing Search indexing | Allow for Bing visibility; verify via Bing's published IPs/ranges |
| `Google-Extended` | Google | Standalone robots.txt token controlling use for Gemini/Vertex generative AI training and non-Search grounding | Does not affect Search inclusion or ranking; Search generative AI controls are separate in Search Console |
| `GoogleOther` | Google | Generic crawler for non-Search uses such as one-off research crawls | Disallow without affecting Search |
| `Google-InspectionTool` | Google | URL Inspection and Rich Results Test live checks | Allow if you rely on those tools; no effect on Search crawling |
| `OAI-SearchBot` | OpenAI | Surfaces sites in ChatGPT search results | Allow for ChatGPT search visibility; published IP JSON |
| `ChatGPT-User` | OpenAI | User-initiated page visit in ChatGPT/Custom GPTs | User-triggered; robots.txt may not apply; not used to decide search inclusion |
| `GPTBot` | OpenAI | Crawling content that may train OpenAI foundation models | Disallow to opt out of training; independent of `OAI-SearchBot` |
| `OAI-AdsBot` | OpenAI | Checks landing pages submitted as ChatGPT ads | Allow if you advertise there; not used for training |
| `ClaudeBot` | Anthropic | Training/foundation model crawler | Disallow for training opt-out; respects robots.txt, including `Crawl-delay` |
| `Claude-SearchBot` | Anthropic | Search indexing/ranking for Claude search responses | Disallow can reduce search visibility in Claude |
| `Claude-User` | Anthropic | User-directed retrieval when a person asks Claude | User-triggered; separate from search/training bots |
| `PerplexityBot` | Perplexity | Surfaces and links sites in Perplexity search results | Not used to train foundation models; allow for Perplexity visibility |
| `Perplexity-User` | Perplexity | User-initiated fetch to answer a question | Generally ignores robots.txt because user requested it |
| `Applebot` | Apple | Siri, Spotlight, Safari search | Allow for Apple discovery; supports robots meta and `nosnippet` |
| `Applebot-Extended` | Apple | Controls use of crawled content to train Apple foundation models | Does not crawl pages itself; disallow does not affect search inclusion |
| `CCBot` | Common Crawl | Open web crawl data used by many downstream organizations | Disallow to opt out of Common Crawl; check its published IP ranges |

Other AI/search crawlers exist (for example Meta, Amazon, ByteDance and others). Treat the table as a starting map, not an exhaustive list. Confirm the current user-agent token and purpose in the operator's docs, and note that token names are matched case-insensitively in robots.txt while vendor docs may vary in spelling.

## 2. Keep verified crawlers distinguishable from spoofers

- **User-Agent alone is spoofable.** Never grant special access, bypass rate limits or reveal private content based only on `User-Agent: Googlebot`.
- **Verify before allowlisting:** check the operator's published IP ranges and, where supported, forward-confirmed reverse DNS. Examples: Google publishes crawler IP JSON and DNS masks; Bing, OpenAI, Anthropic, Perplexity, Apple and Common Crawl publish their own ranges/verification docs.
- **Search Console / Bing verification:** use the platform's verification reports and crawl stats, not just log UA strings, to confirm search crawlers are actually fetching.
- **Do not block by IP range copied months ago.** Automate or schedule refreshes of published ranges; ranges change and stale allowlists silently fail.
- **Rate-limit honestly:** a crawler getting 429 or 503 should receive `Retry-After`; don't serve it a 200 error page. Protect login, search and form endpoints separately from public content.

## 3. robots.txt policy: search vs training

- **Separate goals.** Search visibility needs search crawlers (`Googlebot`, `Bingbot`, `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Applebot`). Training opt-out uses training tokens (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, and others). Do not disallow a search crawler when the intent is only to opt out of training.
- **Training opt-out is the owner's decision.** Ask before adding or removing one; don't block training crawlers by default.
- **Shared training signal:** a `User-agent: __usage_ai-training` group states one preference for every provider that supports it. Anthropic has honoured it since October 2026 and Google plans to in 2027, treating it as a `Google-Extended` disallow when that token isn't named. It is an individual IETF draft that may change, so add it alongside the named tokens, not instead of them. A rule naming a crawler beats the shared signal, and `User-agent: *` never sets it.
- **User-triggered fetchers:** `ChatGPT-User`, `Claude-User` and `Perplexity-User` are actions a person requested; robots.txt may be ignored or not applicable. Blocking them can break user-directed access; decide per product and document it.
- **Global rules:** a `User-agent: *` group can block everything not named. If you use it, explicitly allow search crawlers and assets, or avoid `*` for AI policy and name tokens deliberately.
- **Do not block CSS/JS/images** for search crawlers; a training-only disallow does not justify breaking rendering for Search.
- **Noindex pages stay crawlable** even when training crawlers are blocked; never use robots.txt to implement `noindex`.
- **Search generative AI controls are separate from training tokens.** For Google Search AI features, use the Search generative AI control in Search Console settings; it affects neither training nor ordinary ranking. Page by page, use `nosnippet`, `max-snippet` or `data-nosnippet` (`seo/crawl-and-index`). For Apple, `nosnippet` can opt content out of broad generative answers while `Applebot-Extended` controls training.

Example for an owner who wants search visibility and no AI training (adjust tokens to the actual policy):

```txt
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: __usage_ai-training
Disallow: /

Sitemap: https://example.com/sitemap.xml
```

## 4. WAF, CDN and bot-management gotchas

- **Allow public content paths** for verified search crawlers before custom block/challenge rules. Include `/robots.txt`, sitemaps, HTML pages, CSS/JS/images/fonts and any JSON-LD assets.
- **Challenge pages break crawling.** A 403/429/JS challenge to Googlebot or Bingbot can read as blocked or soft-404; check firewall and CDN logs for verified crawler hits, not just origin logs.
- **Cloudflare example:** if using Bot Fight Mode, know that it can still challenge verified bots and may not be skippable by WAF custom rules; use verified-bot allowances and test. Other CDNs/WAFs have analogous managed-bot or challenge features.
- **Order matters:** put allow/skip rules before block/challenge rules; combine published IP ranges with UA matching, then verify with log evidence.
- **Do not accidentally block monitoring, link unfurlers or feed readers** that you rely on; keep a documented allowlist.
- **Robots.txt is not access control.** Private routes, admin panels and APIs require authentication and authorization; hiding paths in robots.txt exposes them.

## 5. GEO and AI search, grounded in official guidance

- **AI Overviews and AI Mode use core Search.** Google's official guidance says its generative AI features on Search are rooted in core Search ranking and quality systems; foundational SEO still applies. There is no separate ranking hack.
- **Eligibility:** pages must meet Search technical requirements, be indexed and eligible to show a snippet, and the site must be included in Search generative AI features in Search Console settings. If a site never appears in AI Overviews or AI Mode, ask the owner to check that setting first. Being eligible never guarantees crawling, indexing or display.
- **No special file or markup required.** Google Search ignores `llms.txt` for Search (it neither helps nor harms Search visibility); there is no special schema.org type or "AI markup" needed. `llms.txt` can still help other agents; see section 6.
- **Do not chase "AEO/GEO hacks":** chunking content into tiny pieces, writing separate pages for every fan-out query, keyword stuffing, hidden text, fake mentions or inauthentic third-party posts are not requirements. Since May 2026 Google's spam policies explicitly cover attempts to manipulate generative AI responses.
- **Say something only you can say.** Google's main advice is non-commodity content: first-hand experience, original data, tests, expert judgement or a clear point of view. A page that restates what others already say gives an AI answer no reason to cite it.
- **Keep key facts in text.** Put prices, specs, limits and conclusions in HTML text, not only in images, video or widgets. Add relevant original images and video as well, because AI features can show them.
- **Answer-first, self-contained sections:** give a direct answer near the top of each section, then detail and evidence. Use clear headings, short paragraphs, tables/lists where they help, and keep facts current. This helps humans and retrieval systems; it is not a guaranteed citation formula.
- **Entity and brand consistency:** use the same organization name, description, logo, URL and key facts across the site's metadata, About/Contact pages and structured data. Keep official social/profile URLs in `sameAs`.
- **Third-party corroboration:** accurate directory listings, reviews, documentation, press and expert mentions can corroborate facts; never buy or fabricate them. Reviews and ratings must be genuine and visible.
- **Products and local businesses:** keep Merchant Center feeds and the Business Profile complete and matching the site; AI features draw on both.
- **Freshness and accuracy:** update pages when facts change, and change the date only when the content substantially changed; remove or correct stale claims. Cite primary sources and show first-hand evidence where possible.
- **Control and measurement:** decide separately whether content is used for Search AI features, training and user-triggered agents. Use Search Console's generative AI reports, Bing Webmaster Tools' AI Performance report and server logs; see `seo/measurement-and-audit` and avoid claiming attribution for data you cannot observe.

## 6. Agent-readable files: `llms.txt` and Markdown pages

These help coding agents and assistants read a site cheaply. They are not SEO: Google Search ignores them, and any claim that they raise AI citations is unproven. An Ahrefs study of 137,210 sites found 97% of `llms.txt` files got no requests in May 2026.

**When to add them:** documentation, API references, developer tools and other sites people point agents at, or when the user asks. Skip them for marketing sites, shops and blogs, and never report a missing `llms.txt` as an SEO problem.

### `llms.txt`

- Serve Markdown at `/llms.txt`, or under a path it covers (`/docs/llms.txt`); the most specific file applies. Return `200` with a text content type, not the app's HTML fallback.
- Order: one `#` title (the only required part), a `>` summary, short notes, then `##` sections listing links as `[Name](url): what it answers`. Relative links are allowed; add a `Base URL: https://example.com/docs/` line when you use them.
- Curate it. Link the pages an agent needs to do a task, not the whole sitemap, and point to Markdown versions where they exist.
- Generate it from the same source as the navigation or sitemap so it can't go stale. Test in CI that every link returns `200`.
- List public canonical pages only. Never include drafts, private paths, internal hostnames, or instructions aimed at manipulating a model.

```markdown
# Example API

> Send and track invoices from your own app.

Base URL: https://example.com/docs/

Authenticate every request with a bearer token.

## Guides

- [Quickstart](quickstart.md): create a key and send a first invoice
- [Webhooks](webhooks.md): events, signatures and retries

## Reference

- [Errors](errors.md): every error code and how to fix it
```

`llms-full.txt`, the whole documentation in one file, is a convention outside the spec. Add it only for small docs sets that fit comfortably in a model's context.

### Markdown versions of pages

- Serve a page's Markdown at the same path with `.md` (`/docs/webhooks.md`), by content negotiation when a request sends `Accept: text/markdown`, or both. Some CDNs can convert at the edge, such as Cloudflare's Markdown for Agents.
- Return `Content-Type: text/markdown; charset=utf-8`. With negotiation, also send `Vary: Accept` and confirm the CDN caches the two versions separately, or people will be served Markdown.
- Give it the same content as the HTML page. Different content for machines is cloaking.
- Send `Link: <https://example.com/docs/webhooks>; rel="canonical"` on the `.md` URL, and keep `.md` URLs out of the XML sitemap, so the HTML page stays the one indexed.
- Make it discoverable from the HTML page with `<link rel="alternate" type="text/markdown" href="/docs/webhooks.md">` and `<link rel="describedby" href="/docs/llms.txt">`.
- Apply the same authentication as the page. A Markdown route must not expose gated content.

### Pages that agents can use

Browser agents read the DOM, the accessibility tree and screenshots, so accessible pages are agent-ready pages. Use real `<button>`, `<a>` and `<label for>` elements, keep the layout stable, and leave no invisible overlay covering a control. `design/accessibility` and `design/layout-shift` own these rules. WebMCP and commerce protocols for agents are still changing; add them only when the user asks.

## Pre-merge checklist

- [ ] Search crawlers and training crawlers have intentional, separate robots.txt rules; search crawling and assets are not accidentally blocked.
- [ ] No `noindex` page or private route relies on robots.txt; no security boundary is implemented in robots.txt.
- [ ] WAF/CDN allowlists use current verified IP ranges plus UA checks, are ordered before block rules, and do not challenge search crawlers on public paths.
- [ ] Bot policy and docs are linked to current official vendor pages; any training opt-out was the owner's choice.
- [ ] Content changes are accurate, answer-first and consistent with entity/brand facts; no fake schema, hidden text or spam tactics.
- [ ] `llms.txt` and Markdown pages, if present, are generated from the page source, return `200` with the right content type, match the HTML, list only public canonical pages, and are never described as a ranking factor.

## Sources

- [Google: AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google: Google-Extended token](https://developers.google.com/crawling/docs/google-extended)
- [Google: Common crawlers and user agents](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)
- [Google: Verify requests from Google crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests)
- [OpenAI: Overview of OpenAI crawlers](https://platform.openai.com/docs/bots)
- [Anthropic: Does Anthropic crawl data from the web?](https://support.claude.com/en/articles/8896518)
- [Perplexity: Perplexity crawlers](https://docs.perplexity.ai/guides/bots)
- [Apple: About Applebot](https://support.apple.com/en-us/119829)
- [Common Crawl: CCBot](https://commoncrawl.org/ccbot)
- [Google: Control how your content is used for generative AI](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)
- [Google: Attribution and factuality in generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality)
- [Google: Shared AI training control, October 2026](https://developers.google.com/search/blog/2026/10/ai-training-control)
- [IETF draft: Training preference signal](https://datatracker.ietf.org/doc/draft-kelley-aipref-training-preference-signal/)
- [llms.txt specification](https://llmstxt.org/) and [its changelog](https://llmstxt.org/changes.html)
- [Ahrefs: llms.txt study, June 2026](https://ahrefs.com/blog/llmstxt-study/)
- [Cloudflare: Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/)
- [web.dev: Agent-friendly websites](https://web.dev/articles/ai-agent-site-ux)
