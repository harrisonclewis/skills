---
name: seo
description: "Use when implementing or auditing SEO: crawling, rendering, bots and AI search, structured data, content, migrations, indexing, measurement. Covers GEO, llms.txt, schema and Google policies."
---

# SEO

Technical SEO for public, indexable pages in any server-rendered or prerendered web app. Each reference below is one job: read every one the task touches, in full, before the first edit. `.ai/rules/` names them as `seo/<reference>`.

## References

| Reference | Read when |
| --- | --- |
| [crawl-and-index](references/crawl-and-index.md) | Changing URLs, redirects, status codes, canonical tags, robots directives, robots.txt, sitemaps, pagination, hreflang or internal and outbound links |
| [rendering-and-metadata](references/rendering-and-metadata.md) | Building or changing a public page template, head metadata, SSR/prerender, mobile parity, error pages, images or frontend performance |
| [bots-and-ai-search](references/bots-and-ai-search.md) | Configuring crawler access, robots.txt groups, WAF/CDN rules, AI-search policy, AI-training opt-outs, answer-first content, `llms.txt` or Markdown pages |
| [structured-data](references/structured-data.md) | Adding or changing JSON-LD, schema.org types, `@graph` entities or rich-result markup |
| [content-quality](references/content-quality.md) | Writing, templating or generating public content, programmatic pages, titles/descriptions, user or third-party content |
| [search-policies](references/search-policies.md) | Checking Google's current policies and whether something is penalised, or changing browser history, redirects, overlays or ad scripts on public pages |
| [site-migrations](references/site-migrations.md) | Moving domains, replatforming, changing URL paths or schemes, or planning redirect maps, sitemap cutovers and rollback |
| [index-submission](references/index-submission.md) | Submitting sitemaps or URLs to Google, Bing or IndexNow, or verifying a deploy before requesting indexing |
| [measurement-and-audit](references/measurement-and-audit.md) | Reporting on Search Console, GA4, CrUX or server logs, and interpreting changes |
| [audit-rubric](references/audit-rubric.md) | Running the SEO audit rubric or auditing public pages against the installed SEO skill |

## Always

- Google's guidance changes often. For audits, policy questions and hard-to-undo changes, check the live official pages in `seo/search-policies` first; they win over this skill. Never report a recommendation as a penalty.
- New URLs use lowercase words separated by hyphens; never rename a live URL only for style.
- The server-rendered HTML is the source of truth: status, title, canonical, meta robots, H1 and JSON-LD must be present without JavaScript.
- Canonical URLs return 200; removed pages return 404/410 or redirect to a real replacement, never home; never block a page in robots.txt to remove it from the index.
- robots.txt separates search crawlers from training crawlers; never block assets or noindex pages, and keep verified-bot and WAF allowlists current.
- Structured data matches visible content and never promises retired rich results.
- Never interfere with the Back button, show crawlers different content, or hide text for them.
- Public pages serve one clear search intent with unique value; no thin, duplicated or scaled generated pages, fake authorship or unqualified paid/UGC links.
- Free submission routes only, and only after user confirmation; a 200 from a submission API means received, never indexed.
