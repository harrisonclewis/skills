---
title: SEO
description: Technical SEO for public pages, including crawling, rendering, structured data, content, moves and measurement.
order: 7
section: Skills
---

# SEO

`seo` covers technical search engine optimisation for public pages in any server-rendered or prerendered web app: how crawlers find and index pages, what the HTML says, structured data, content quality, site moves and search measurement.

It is an optional install, offered during setup. Add it when your app has public pages you want search engines to find.

Use it to get pages crawlers can read without JavaScript, one clean address per page, redirects and sitemaps that agree, honest structured data, and reports that separate observed data from assumptions.

## When your agent uses it

Your agent loads `seo` by itself when it changes URLs, redirects, robots rules, sitemaps, page templates, metadata, JSON-LD, public content, crawler access, site moves or search reports.

To ask for it directly, name it in your prompt:

```text
/seo add canonical URLs and a sitemap to the public pages on example.com
```

## What's inside

| Part | Use it for |
| --- | --- |
| [crawl-and-index](#crawl-and-index) | Canonical URLs, redirects, status codes, robots rules, sitemaps and links |
| [rendering-and-metadata](#rendering-and-metadata) | Server-rendered HTML, titles, meta tags and performance |
| [bots-and-ai-search](#bots-and-ai-search) | Search and AI crawler access, robots.txt policy, firewall allowlists and `llms.txt` |
| [structured-data](#structured-data) | JSON-LD, schema.org types, rich results and safe escaping |
| [content-quality](#content-quality) | Search intent, thin or duplicate pages, generated pages and authorship |
| [search-policies](#search-policies) | Google's current policies, and where to check for changes |
| [site-migrations](#site-migrations) | Moving domains or URL paths with redirect maps, cutovers and rollback |
| [index-submission](#index-submission) | Submitting sitemaps and URLs to Google, Bing and IndexNow |
| [measurement-and-audit](#measurement-and-audit) | Search Console, GA4, CrUX and server log reports |
| [audit-rubric](#audit-rubric) | Priority checks for auditing public pages |

### crawl-and-index

Gives every indexable page one canonical URL and makes redirects, error statuses, robots directives, sitemaps and links point to it.

**Ask for**

```text
Add canonical tags and an XML sitemap to the public pages
```

```text
We removed a feature. Redirect its old pages to the replacement, not the home page
```

**What you get**

Each indexable page returns 200 with one absolute canonical tag matched in the sitemap. New addresses use hyphens between words, as Google recommends; live addresses with underscores are left alone. Removed pages return 404 or 410 and leave the sitemap, or redirect to a close replacement in one hop. Error pages use real 404 statuses.

### rendering-and-metadata

Puts a page's meaning, head metadata and status in the server response before JavaScript runs, so crawlers and link previews see the same page people do.

**Ask for**

```text
Make sure the pricing page has its title, description and H1 in the raw HTML
```

```text
Fix the layout shift on the home page hero image
```

**What you get**

Fetching the page without JavaScript returns its content, one H1, unique title and description, canonical tag, social tags and JSON-LD. Images have width and height with `srcset` and `sizes`. A missing URL returns 404 before content is sent.

### bots-and-ai-search

Separates search crawlers from training crawlers in robots.txt and firewall rules, keeps AI search grounded in ordinary good pages, and adds files that help AI agents read your site when they are worth having.

**Ask for**

```text
Set up robots.txt to allow search crawlers and block training crawlers
```

```text
Help our guides get cited in AI Overviews and ChatGPT
```

```text
Add an llms.txt and Markdown versions of our docs
```

**What you get**

robots.txt allows verified search crawlers and blocks training bots separately, with the sitemap listed:

```txt
User-agent: *
Allow: /
Disallow: /admin/

User-agent: GPTBot
Disallow: /

Sitemap: https://example.com/sitemap.xml
```

Firewall allowlists use current verified IP ranges before block rules, so pages, CSS, JS and images stay reachable. The agent asks before opting you out of AI training.

For AI search, you get pages that answer the question first, keep key facts in text and add something original. No one can promise a citation.

`llms.txt` is a short list of your most useful pages for AI agents. It suits documentation and developer sites. Google Search ignores it, so the agent won't suggest it as a way to rank.

### structured-data

Describes visible page content with JSON-LD and stable entity IDs, without promising retired rich results.

**Ask for**

```text
Add Article and BreadcrumbList markup to a blog post
```

```text
Add a star rating to the product page
```

**What you get**

Server-rendered JSON-LD matches visible content, with absolute URLs and one shared Organization definition. User text is escaped, so `</script>` stays inert. Ratings need real visible reviews, and expired events and jobs are removed. No retired FAQPage, HowTo or sitelinks markup is added.

### content-quality

Keeps every public page on one clear search intent with unique value, honest authorship and accurate titles.

**Ask for**

```text
Write titles and descriptions for the pricing page
```

```text
Generate a page for each town we serve
```

**What you get**

One intent and one unique title and description per page. Thin, empty or near-duplicate pages stay `noindex` or are consolidated. A town page is indexable only with distinct information for that town, checked for thin output. Bylines name real authors.

### search-policies

Checks your site against Google's current rules, starting with Google's own pages so the answer isn't out of date.

**Ask for**

```text
Does our site follow Google's latest search policies?
```

```text
I read that Google penalises underscores in URLs. Is that true?
```

**What you get**

An answer that links the official page, gives the date it was checked and says whether the rule is a policy, a recommendation or a rumour. If the page can't be reached, the agent says so. Code that breaks a policy is fixed, such as a script that stops the Back button from working.

### site-migrations

Plans a domain or URL move as a controlled release with a redirect map from real URLs, parity checks, monitoring and rollback.

**Ask for**

```text
We are moving from example.com to example.org. Plan the redirects
```

```text
We are changing /blog/post to /guides/post. What breaks?
```

**What you get**

A redirect map built from real URLs, including images and PDFs. Every old URL maps in one hop to a relevant 200 page or returns 404 or 410, with tests over the map. For a move to a new domain, you also tell Google through Search Console's Change of Address tool once the redirects are live; path changes don't need it. Old redirects stay at least a year. Rollback steps are recorded.

### index-submission

Submits sitemaps and changed URLs through free official routes after checking the pages are ready, and treats every accepted response as receipt only.

**Ask for**

```text
Submit the new sitemap to Google Search Console
```

```text
Send these changed URLs to Bing and IndexNow
```

**What you get**

Before sending, the agent checks each URL returns 200 with the right canonical and raw HTML, then asks for confirmation. It uses Search Console sitemaps, Bing Webmaster Tools or IndexNow, reads keys from the environment and records status codes. Submission means received, not indexed; index status is checked later. Paid services and old sitemap pings are not used.

### measurement-and-audit

Reports search and traffic data from Search Console, GA4, CrUX and server logs, and labels what is observed, inferred or unknown.

**Ask for**

```text
Pull Search Console clicks and impressions by page for November
```

```text
Show how often we appear in Google's AI features
```

**What you get**

A report stating its source, property, date range, filters and row limits. Missing query rows are marked unknown, not zero. Core Web Vitals use CrUX field data from real Chrome users over 28 days, never a lab score. After a technical change, trends wait 28 days.

### audit-rubric

Runs priority checks over the code, local build and local responses, without contacting your live site or accounts.

**Ask for**

```text
Audit the public pages against the SEO skill
```

```text
/audit seo/crawl-and-index
```

**What you get**

Findings grouped by priority: P0 blocks indexing, P1 suppresses crawling or trust, P2 covers hygiene. Each cites `file:line` or local command output. Production-only facts need validation with a safe read-only check. The agent may read Google's public documentation to check for new rules, but no external account or deployed site is touched.

## Related

- [Frontend](frontend.md) for routes, pages and data loading.
- [Production](production.md) for serving, caching and security headers.
- [Codebase](codebase.md) for public docs and documentation checks.
- [`/audit`](../commands/audit.md) to audit an existing app, including its public pages.
- The full rules your agent follows: [`skills/seo`](../../skills/seo/SKILL.md).
