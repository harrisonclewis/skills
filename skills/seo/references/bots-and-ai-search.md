# Bots and AI search

Read when configuring crawler access, robots.txt groups, WAF/CDN rules, AI-search policy or answer-first content.

Search crawlers, user-triggered fetchers and AI training crawlers are distinct. Decide policy per crawler, let verified search crawlers reach public pages, and treat GEO/AEO as honest technical SEO and useful content, not special files or tricks.

Related skills: `seo/crawl-and-index` (robots.txt mechanics), `security/rate-limits` (bot and abuse controls), `production/web-delivery` (CDN and serving), `seo/measurement-and-audit` (bot logs and reporting).

Crawler names, purposes and controls change; verify against each vendor's current documentation before writing an allowlist or policy.

## 1. Know which crawler is which

| Token | Operator | Purpose | robots.txt / control notes |
| --- | --- | --- | --- |
| `Googlebot` | Google | Search indexing, including mobile/desktop; also covers Search features | Allow for Search visibility; controls affect Search, Images, Video, News and Discover where applicable |
| `Googlebot-Image`, `Googlebot-News`, `Googlebot-Video` | Google | Images, News, video | Separate robots.txt groups; Search uses `Googlebot` too |
| `Bingbot` | Microsoft | Bing Search indexing | Allow for Bing visibility; verify via Bing's published IPs/ranges |
| `Google-Extended` | Google | Standalone robots.txt token controlling use for Gemini/Vertex generative AI training and non-Search grounding | Does not affect Search inclusion or ranking; Search generative AI controls are separate in Search Console |
| `Google-InspectionTool` | Google | URL Inspection and Rich Results Test live checks | Allow if you rely on those tools; no effect on Search crawling |
| `OAI-SearchBot` | OpenAI | Surfaces sites in ChatGPT search results | Allow for ChatGPT search visibility; published IP JSON |
| `ChatGPT-User` | OpenAI | User-initiated page visit in ChatGPT/Custom GPTs | User-triggered; robots.txt may not apply; not used to decide search inclusion |
| `GPTBot` | OpenAI | Crawling content that may train OpenAI foundation models | Disallow to opt out of training; independent of `OAI-SearchBot` |
| `ClaudeBot` | Anthropic | Training/foundation model crawler | Disallow for training opt-out; respects robots.txt |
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
- **User-triggered fetchers:** `ChatGPT-User`, `Claude-User` and `Perplexity-User` are actions a person requested; robots.txt may be ignored or not applicable. Blocking them can break user-directed access; decide per product and document it.
- **Global rules:** a `User-agent: *` group can block everything not named. If you use it, explicitly allow search crawlers and assets, or avoid `*` for AI policy and name tokens deliberately.
- **Do not block CSS/JS/images** for search crawlers; a training-only disallow does not justify breaking rendering for Search.
- **Noindex pages stay crawlable** even when training crawlers are blocked; never use robots.txt to implement `noindex`.
- **Search generative AI controls are separate from training tokens.** For Google Search AI features, use the Search generative AI control in Search Console and check the official controls documentation. For Apple, `nosnippet` can opt content out of broad generative answers while `Applebot-Extended` controls training.

Example policy skeleton (adjust tokens to your actual policy):

```txt
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

User-agent: GPTBot
Disallow: /

User-agent: Google-Extended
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
- **Eligibility:** pages must meet Search technical requirements, be indexed and eligible to show a snippet, and be included in Search generative AI features in Search Console where applicable. Being eligible never guarantees crawling, indexing or display.
- **No special file or markup required.** Google Search ignores `llms.txt` for Search (it neither helps nor harms Search visibility); there is no special schema.org type or "AI markup" needed. You may maintain `llms.txt` as optional agent UX for systems that read it, but do not present it as a Google ranking requirement.
- **Do not chase "AEO/GEO hacks":** chunking content into tiny pieces, writing separate pages for every fan-out query, keyword stuffing, hidden text, fake mentions or inauthentic third-party posts are not requirements and can violate spam policies.
- **Answer-first, self-contained sections:** give a direct answer near the top of each section, then detail and evidence. Use clear headings, short paragraphs, tables/lists where they help, and keep facts current. This helps humans and retrieval systems; it is not a guaranteed citation formula.
- **Entity and brand consistency:** use the same organization name, description, logo, URL and key facts across the site's metadata, About/Contact pages and structured data. Keep official social/profile URLs in `sameAs`.
- **Third-party corroboration:** accurate directory listings, reviews, documentation, press and expert mentions can corroborate facts; never buy or fabricate them. Reviews and ratings must be genuine and visible.
- **Freshness and accuracy:** date and update pages when facts change; remove or correct stale claims. Cite primary sources and show first-hand evidence where possible.
- **Control and measurement:** decide separately whether content is used for Search AI features, training and user-triggered agents. Use Search Console's generative AI reporting and server logs/analytics where available; see `seo/measurement-and-audit` and avoid claiming attribution for data you cannot observe.

## Pre-merge checklist

- [ ] Search crawlers and training crawlers have intentional, separate robots.txt rules; search crawling and assets are not accidentally blocked.
- [ ] No `noindex` page or private route relies on robots.txt; no security boundary is implemented in robots.txt.
- [ ] WAF/CDN allowlists use current verified IP ranges plus UA checks, are ordered before block rules, and do not challenge search crawlers on public paths.
- [ ] Bot policy and docs are linked to current official vendor pages; `llms.txt` is optional and not claimed as a Google requirement.
- [ ] Content changes are accurate, answer-first and consistent with entity/brand facts; no fake schema, hidden text or spam tactics.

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
