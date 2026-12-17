# Measurement and reporting

Read when reporting on Search Console, GA4, CrUX or server logs or interpreting changes in search performance.

Measure what the tools actually report, separate observation from inference, and treat missing data as unknown rather than zero. API scopes, quotas and search features change; check the linked official docs before building reports or automation.

Related skills: `seo/audit-rubric` (SEO audit checks), `seo/index-submission` (submission and URL Inspection APIs), `seo/rendering-and-metadata` (field CWV), `production/observability` (logs and metrics), `security/privacy` (consent and PII).

## 1. Search Console API

### Search Analytics query

`POST https://www.googleapis.com/webmasters/v3/sites/{siteUrl}/searchAnalytics/query` with OAuth scope `webmasters.readonly` (or `webmasters`). `siteUrl` is `https://example.com/` for URL-prefix properties or `sc-domain:example.com` for Domain properties.

```json
{
  "startDate": "2026-11-01",
  "endDate": "2026-11-30",
  "dimensions": ["query", "page"],
  "type": "web",
  "scope": "overall",
  "rowLimit": 25000
}
```

- **Dates:** `startDate`/`endDate` are `YYYY-MM-DD` in Pacific Time; data is finalized by default. `dataState: "all"` includes fresh, possibly incomplete data; if you group by `date`, check `metadata.first_incomplete_date` before treating recent days as final.
- **Dimensions and fields:** `query`, `page`, `country`, `device`, `date`, `hour`, `searchAppearance`; results are rows with `keys`, `clicks`, `impressions`, `ctr`, `position`, sorted by clicks descending (unless grouped by date). Use filters (`dimensionFilterGroups`) and `aggregationType` (`auto`, `byPage`, `byProperty`) deliberately.
- **`type`:** filters the surface (`web`, `webMultimodal`, `image`, `video`, `news`, `googleNews`, `discover`); default is `web`. Do not mix Discover or News data into web totals without labeling.
- **Branded classification:** `brandedClassification` is available as a filter/grouping for top-level properties with sufficient query/impression volume (data from February 21, 2026), with values `BRANDED` and `NON_BRANDED`. It only supports `equals` filtering and cannot be combined with a `query` filter in the same request. Missing classification is not proof a query is non-branded; use an explicit regex brand definition if you need one and state that it is heuristic.
- **Generative AI scope:** `scope: "generativeAi"` returns performance in Google Search generative AI features only, supported for `type` `web`, `webMultimodal` or `discover`, with data starting May 18, 2026; `position` is not returned in that scope. The default `scope: "overall"` includes generative AI results. Search Console's UI also has generative AI performance reports; treat them as a separate surface and never compare them directly to classic web totals without checking definitions.
- **Limits:** `rowLimit` is 1–25,000 (default 1,000), `startRow` pages through results, and the API returns top rows rather than guaranteeing every row. Low-volume/anonymized queries may be omitted. Load limits are strict for queries grouped/filtered by both `page` and `query`; QPS limits include 1,200 queries/min per site and per user, and larger per-project caps. Cache responses, narrow date ranges and avoid repeated identical queries.
- **Do not infer:** missing query rows are not zero demand; query data is sampled/omitted for privacy and threshold reasons. CTR and position are averages over impressions, not fixed slot metrics.

- **Other AI reporting:** Search Console's Insights report groups the queries that led to AI features. For UK users only, Google adds `googsrc=ai-uk` to links from its AI features, so keep the query string through redirects and leave it out of canonicals. It covers part of AI traffic, never the total.

### URL Inspection API

Use the read-only `POST https://searchconsole.googleapis.com/v1/urlInspection/index:inspect` endpoint from `seo/index-submission` for index status; it reports the indexed version, not live indexability. Official limits: 2,000/day and 600/min per site (plus per-project caps). Batch jobs should throttle, cache and stop on 429.

## 2. GA4 Data API, Measurement Protocol and SPA tracking

- **Use the right surface:** GA4 Data API for aggregated reports (standard and realtime report endpoints), BigQuery export for raw event-level analysis, and Measurement Protocol for server-side or offline events. Do not use Measurement Protocol for bulk historical import or as a replacement for the SDK on web.
- **Measurement Protocol requirements:** send to the Measurement Protocol endpoint with the stream's `api_secret` and `measurement_id`, plus a `client_id` (and `session_id` when continuing a session); validate in GA4 DebugView or the validation endpoint before production. Read secrets from config, never hardcode them in client code.
- **SPA pageviews:** GA4's enhanced measurement sends an initial `page_view`; client-side history changes may need a manual `page_view` event on route change with updated `page_location`/`page_title`. Avoid sending a second initial pageview (double counting) and do not fire pageviews before consent where consent is required.
- **Quotas:** GA4 Data API and Measurement Protocol have documented per-property/project quotas and payload limits that change; read current official quotas, handle 429/`RESOURCE_EXHAUSTED` with exponential backoff, cache reports and never build a per-request dashboard call.
- **Consent and privacy:** follow the project's consent policy (for example Consent Mode); do not send data before consent where required. Never send PII (email, name, phone, address, IP-linked identifiers, tokens) in event names, parameters, page paths or URLs; scrub query strings and use user-data features only with proper consent and controls. Document retention/deletion settings.

## 3. Bing Webmaster Tools caveats

- Bing Webmaster Tools reports are delayed and aggregated differently from Search Console. Traffic/query reports can be weekly or refreshed on a weekly cadence, and query/page tables may expose only a limited top-row set rather than every row.
- Never sum a partial top-row table as if it were the site total, and do not compare Bing query rows one-to-one with Google Search Console rows. Label the source, date range and whether data is partial.
- The AI Performance report (public preview) shows citations in Copilot and Bing's AI answers, the pages cited and the grounding queries. It has no click data, so report it as visibility, not traffic.
- Use Bing's crawl/index reports, URL submission quota (`GetUrlSubmissionQuota`) and verified site data for diagnostics; missing rows in a report are unknown, not zero demand.

## 4. CrUX field Core Web Vitals

- **CrUX API:** `POST https://chromeuxreport.googleapis.com/v1/records:queryRecord` with an API key; query an origin or specific URL. Official API quota is 150 queries per minute per project; cache results and aggregate offline.
- **Field data is a 28-day rolling window** at the 75th percentile (p75), from real Chrome users who opted in. It lags deployments, has no data for low-traffic URLs (returned as no data/404, not zero), and includes mobile and desktop form factors unless filtered.
- **Use field data for pass/fail:** LCP p75 ≤ 2.5 s, INP p75 ≤ 200 ms, CLS p75 ≤ 0.1 are "good" thresholds per form factor. Use lab tools (Lighthouse, WebPageTest) to diagnose causes; never report a lab score as field CWV.
- **Origin vs URL:** origin data can hide slow template groups; URL data needs enough traffic. If URL field data is unavailable, mark it unknown and rely on RUM if the app has it.
- **CrUX History API** can show trends; still respect the 28-day window and quota.

## 5. Server logs and AI bot activity

- **Use edge/CDN logs first** behind a proxy/CDN; origin logs miss blocked/challenged requests and may not see the client IP. Reconcile with the CDN's logs where possible.
- **What to track:** verified crawler requests by token and verified IP/DNS, status codes (200 vs 403/429/5xx), fetches of HTML, robots.txt, sitemaps and assets, crawl rate, and AI/search fetcher hits separately. A 403/429 spike for a verified bot is an access issue, not "no interest".
- **Verify before counting:** match user-agent with the operator's published IP ranges/reverse DNS; spoofed UAs inflate numbers. Sample high-volume logs and document retention; scrub query strings, tokens, IPs and other personal data where not needed.
- **AI surfaces:** log `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot` and training/user agents separately according to policy; vendor tokens change, so keep the list versioned. Server logs show fetches, not citations or ranking.

## 6. Evidence discipline

- **Label every claim:** **observed** (raw HTML/status, API row with query/date, log line), **inference** (likely explanation from observed evidence), or **unknown** (no data, blocked measurement, third-party algorithm). Only observed facts are evidence; inferences need a safe check to confirm.
- **Missing is not zero:** omitted Search Console queries, absent CrUX URL data, partial Bing tables, unsampled logs and unconsented analytics all mean "unknown".
- **Timing is not causation:** a deploy, algorithm update, seasonality and competitor change can coincide. Compare like-for-like periods, control pages/queries and avoid claiming a single cause without evidence.
- **28-day change grace window:** after a significant technical or content change, allow at least a 28-day window before judging trend impact, and expect re-crawl/reindex lag. Do not churn changes daily on noisy data.
- **Learn from high-CTR pages and your own CTR curve:** identify high-CTR pages at similar average positions and compare their titles/snippets/intent; use your own position-banded CTR baseline rather than an industry CTR table. High impressions with low CTR can indicate title/intent mismatch; low impressions can indicate demand, indexing or relevance issues.
- **Report uncertainty and sample sizes:** include date ranges, property/site format, filters, row counts and known gaps. Do not promise recovery timelines or ranking outcomes.

## Pre-merge checklist

- [ ] Reports state source, property/site format, date range, filters, row limits and whether data is final/fresh/partial; missing rows are not treated as zero.
- [ ] Search Analytics requests use correct dimensions/type/scope, pagination and quota handling; branded/AI figures are labeled with their definitions.
- [ ] GA4 events respect consent, contain no PII, avoid duplicate SPA pageviews and use documented API/Measurement Protocol quotas.
- [ ] CrUX data is treated as 28-day rolling p75 field data; no-data URLs are unknown; lab scores are not reported as field CWV.
- [ ] Server-log bot counts are verified by IP/DNS and separate search, user-triggered and training crawlers; logs are scrubbed.

## Sources

- [Google: Search Analytics query API](https://developers.google.com/webmaster-tools/v1/searchanalytics/query)
- [Google: Search Console API limits](https://developers.google.com/webmaster-tools/limits)
- [Google: AI optimization guide and measurement](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google: Search Console generative AI performance](https://support.google.com/webmasters/answer/16984139)
- [Google: Identify Google Search traffic](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic)
- [Google Analytics: Data API](https://developers.google.com/analytics/devguides/reporting/data/v1)
- [Google Analytics: Measurement Protocol](https://developers.google.com/analytics/devguides/collection/protocol/ga4)
- [Google Analytics: API quotas](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)
- [Chrome UX Report API](https://developer.chrome.com/docs/crux/api)
- [web.dev: Core Web Vitals thresholds](https://web.dev/articles/vitals#core_web_vitals)
- [Bing: AI Performance report](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview)
- [Microsoft Learn: Bing Webmaster API](https://learn.microsoft.com/en-us/bingwebmaster/)
