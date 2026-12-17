# Audit rubric

Read when running `/audit` or auditing a project against the installed SEO skill: P0/P1/P2 checks and safe read-only verification.

Use this rubric in `/audit` when the `seo` skill is installed. Audit source, build artifacts and local responses only; never contact a deployed site, Search Console, IndexNow, Bing or analytics accounts, and never use real credentials. Production-only facts stay **needs validation** with a safe owner check. Reading Google's public documentation is allowed: follow `seo/search-policies` section 1 before the audit, and say in the report whether it was re-checked.

Related skills: `seo/measurement-and-audit` (reporting data and evidence), `seo/index-submission` (submission and verification), `seo/content-quality` (content and generated pages), `seo/site-migrations` (redirect maps and moves).

## 1. Priority checks

| Priority | Checks | Safe read-only verification |
| --- | --- | --- |
| **P0: blocks indexing or breaks public pages** | Public page returns 5xx/redirect loop/auth wall; accidental `noindex` or robots.txt disallow on indexable pages; canonical points to 404/redirect/blocked URL; critical content exists only after JS; robots.txt or sitemap missing/broken; structured data is invalid or claims fake facts; removed pages redirect to home or return 200 soft 404s; a spam-policy breach in code, such as back button hijacking, cloaking, sneaky redirects or hidden text | Inspect route handlers/templates, build output and raw HTML from a local server with dummy data; parse generated JSON-LD; check status codes and `robots.txt`/sitemap locally via tests or `curl` to localhost. |
| **P1: suppresses crawling, consolidation or trust** | Duplicate titles/descriptions/canonicals; redirect chains/loops; stale or non-canonical sitemap URLs; wrong pagination/facet canonicalization; hreflang not reciprocal or mismatched with canonical; orphaned/important pages too deep; missing/wrong metadata on key templates; mobile/desktop content or metadata mismatch; canonical or `noindex` injected only by JS; lazy-loaded or infinite-scroll content without crawlable URLs; WAF/CDN rules that block verified bots; JSON-LD missing required fields or mismatched with visible content; broken SPA pageview/consent tracking; field CWV failing on key templates; unsafe submission automation; thin/duplicated/scaled generated pages without unique value or dishonest authorship; indexable internal search pages; paid/affiliate or UGC links missing `sponsored`/`ugc`; missing or one-hop redirect map for a migration | Trace code and tests; generate and inspect raw HTML for each template; run local link/redirect/metadata tests; run local lab CWV checks; inspect CDN/WAF config if in repo; verify analytics calls contain no PII and respect consent. For live WAF behavior, field CWV, index status, migration traffic and submission state, record needs validation with a safe check (for example: "In Search Console URL Inspection, inspect this URL and report coverage state" or "Inspect CDN firewall logs for Googlebot 403/429"). |
| **P2: improvements and hygiene** | Metadata phrasing/truncation and OG/Twitter completeness; image dimensions/alt/responsive srcset; URL slug and trailing-slash consistency; underscores in new slugs (existing ones are a note, never a rename); sitemap `lastmod` accuracy; internal-link opportunities; answer-first content and entity consistency; an existing `llms.txt` or Markdown copy that is stale, broken or differs from its page (a missing one is not a finding); reporting coverage and evidence gaps | Review templates/content and generated files; run local HTML validation/accessibility checks; compare generated metadata against page facts; document observations vs inferences. |

## 2. Scope and evidence

- **Scope rows:** even when no `.ai/rules` area names SEO, add coverage rows for the applicable `seo/*` references (`crawl-and-index`, `rendering-and-metadata`, `bots-and-ai-search`, `structured-data`, `content-quality`, `search-policies`, `site-migrations`, `index-submission`, `measurement-and-audit`) and mark not applicable where there is no public web surface.
- **`--changes`:** include SEO checks for changed public pages, templates, metadata, robots/sitemap, redirects, bot/WAF config, JSON-LD, content generation and migrations, not only files inside a dedicated `seo` area.
- **Output:** group repeats, cite `file:line` for source and command output for local checks, and state exactly which production facts remain unknown.

## Pre-merge checklist

- [ ] Audit uses the SEO skill's checks against source, build artifacts and local responses only; no deployed site, external account or real credentials are contacted.
- [ ] Every applicable `seo/*` reference has a coverage row or is marked not applicable; `--changes` covers changed public pages, templates, metadata, robots/sitemap, redirects, bot/WAF config, JSON-LD, content generation and migrations.
- [ ] The live policy changelog was checked, or the report says it was not; recommendations are not reported as penalties.
- [ ] Findings cite `file:line` or local command output and label observed facts, inferences and unknowns; production-only facts are **needs validation** with a safe read-only owner check.
- [ ] Repeated findings are grouped, and no finding claims a production behavior that was not observed.

## Sources

- [Google: Search Essentials](https://developers.google.com/search/docs/essentials)
- [Google: Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies)
- [Google: Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google: JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Google: How to move a site](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Google: Structured data general guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
