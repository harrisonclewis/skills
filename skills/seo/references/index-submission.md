# Index submission

Read when submitting sitemaps or URLs to Google, Bing or IndexNow, or verifying a deploy before requesting indexing.

Use free, official routes only. Confirm with the user before any external submission, credential use or automation write, keep credentials in the environment, and treat every 200 as "received", never "indexed".

Related skills: `seo/crawl-and-index` (sitemaps, robots.txt and status codes), `seo/rendering-and-metadata` (raw HTML verification), `seo/measurement-and-audit` (Search Console data).

Quotas, endpoints and retirement dates change; check the linked official docs before automating.

## 1. Non-negotiables

- **Free routes only.** Paid third-party "indexing" services are out of scope; do not integrate, recommend or spend money on them.
- **Ask before writing externally.** Submitting a sitemap, calling IndexNow/Bing/Indexing API or changing a verification property has real external side effects. Get explicit user confirmation and never commit tokens, API keys or service-account JSON.
- **A 200 is not indexing.** Submission APIs acknowledge receipt or schedule a crawl; Google and Bing decide independently whether to crawl, index and rank. Never promise instant indexing or a timeline.
- **No legacy sitemap ping.** Google and Bing sitemap ping endpoints are dead; do not call them. Discovery comes from robots.txt, Search Console/Bing WMT, IndexNow and normal crawling.
- **No public Google Request Indexing API.** Requesting indexing is a manual Search Console UI action or the restricted Indexing API for specific content types only (section 2). Do not script the UI or claim an unofficial endpoint.
- **Never submit non-canonical/error URLs.** Before submission, URLs must return 200 without redirects and contain the intended canonical, robots meta and content in raw HTML. Remove deleted/non-canonical URLs from sitemaps first.

## 2. Google Search Console and Indexing API

### Sitemap submission API

Submit a sitemap or sitemap index programmatically with OAuth scope `https://www.googleapis.com/auth/webmasters`:

```http
PUT https://www.googleapis.com/webmasters/v3/sites/{siteUrl}/sitemaps/{encoded-feedpath}
```

- `siteUrl` is the Search Console property: a URL-prefix property includes its exact prefix and trailing slash (for example `https://example.com/`), or a Domain property uses `sc-domain:example.com`. URL-encode it in the path.
- `feedpath` is the URL-encoded absolute sitemap URL (for example `https%3A%2F%2Fexample.com%2Fsitemap.xml`).
- No request body. Success is an empty 204 response. It only records the sitemap; it does not guarantee crawling.

Copy-paste recipe (token from your OAuth flow; do not paste secrets into shell history on shared machines):

```bash
SITE_URL="$(python3 -c 'import urllib.parse; print(urllib.parse.quote("https://example.com/", safe=""))')"
FEED_PATH="$(python3 -c 'import urllib.parse; print(urllib.parse.quote("https://example.com/sitemap.xml", safe=""))')"
curl -sS -X PUT \
  -H "Authorization: Bearer $GSC_ACCESS_TOKEN" \
  -w '\nHTTP %{http_code}\n' \
  "https://www.googleapis.com/webmasters/v3/sites/${SITE_URL}/sitemaps/${FEED_PATH}"
```

### Manual "Request indexing"

- In Search Console, open URL Inspection for one URL, run a live test, then use **Request indexing** when available. It is a manual UI action with its own limits and eligibility; do not automate or promise immediate results.
- Use it after the URL returns 200, is linked internally, has correct canonical/robots and is in the sitemap.

### URL Inspection API (read-only)

```http
POST https://searchconsole.googleapis.com/v1/urlInspection/index:inspect
Authorization: Bearer $GSC_ACCESS_TOKEN
Content-Type: application/json

{
  "inspectionUrl": "https://example.com/page",
  "siteUrl": "https://example.com/",
  "languageCode": "en-US"
}
```

- Requires `webmasters` or `webmasters.readonly` scope. `inspectionUrl` must be under `siteUrl`; Domain properties use `sc-domain:example.com`, URL-prefix properties include the trailing slash.
- It reports the version in Google's index and cannot test live indexability. Use it read-only to check coverage/index status after deployment, not to request indexing.
- Official quota: 2,000 queries per day and 600 queries per minute per site; per-project quota is larger. Handle 429/quota errors with backoff and cache results.

```bash
curl -sS -X POST \
  -H "Authorization: Bearer $GSC_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  "https://searchconsole.googleapis.com/v1/urlInspection/index:inspect" \
  -d '{"inspectionUrl":"https://example.com/page","siteUrl":"https://example.com/"}'
```

### Search Analytics basics

- `POST https://www.googleapis.com/webmasters/v3/sites/{siteUrl}/searchAnalytics/query` returns clicks, impressions, CTR and position grouped by dimensions such as `query`, `page`, `country`, `device`, `date`, `searchAppearance`; see `seo/measurement-and-audit`.
- Use it for read-only performance reporting, not as an indexing trigger.

### Google Indexing API: only two types

- The Indexing API (`https://indexing.googleapis.com/v3/urlNotifications:publish`) is **only** for pages with `JobPosting` structured data or `BroadcastEvent` embedded in `VideoObject` (livestreaming video). Do not use it for ordinary articles, products, home pages or "all URLs".
- Default quota is 200 notifications per day per project; additional quota is controlled by Google (see the current quota page). Abuse can revoke access.
- If the site genuinely publishes eligible jobs/livestreams, use a service account or OAuth with the `https://www.googleapis.com/auth/indexing` scope and send explicit URL notifications; otherwise use Search Console sitemaps and normal crawling.

## 3. IndexNow

IndexNow is a free open protocol that notifies participating search engines of changed URLs. Google does not participate; submitting to IndexNow does not affect Google Search.

### Constraints

- **Endpoint:** global `https://api.indexnow.org/indexnow`; engine-specific endpoints also exist (for example `https://www.bing.com/indexnow` and `https://yandex.com/indexnow`). Submitting to one participating engine shares the verified URLs with the other participants.
- **Key:** 8–128 characters, only `A-Z`, `a-z`, `0-9` and `-`. Host it as UTF-8 text at `https://<host>/{key}.txt` containing exactly the key. The file must return 200 with no redirect and must be reachable by the search engine.
- **Key scope:** the root key file covers the whole host. If you use `keyLocation` to place the key elsewhere on the same host, URLs must be under that directory path (for example a key at `/catalog/key.txt` only covers `/catalog/...`). Use one key file per host as needed; a key file on another host does not verify this host.
- **Request:** one host per POST, JSON `urlList` of up to 10,000 URLs for that host. `host` is the hostname (no scheme); include `keyLocation` only when not using the root key path.
- **Response codes:** `200` accepted/submitted; `202` received, key validation pending; `400` invalid format; `403` key invalid or not found; `422` URLs do not belong to the host or key does not match protocol schema; `429` too many requests (slow down). On errors, verify key URL, host and URL scope before retrying.
- **Debounce and resubmission:** submit on meaningful create/update/delete events, not on every page view or build. Batch changes within a short window, do not resubmit unchanged URLs repeatedly, honor `429` with backoff, and do not treat submission as a retry loop. A deleted URL should return 404/410 and can be notified as removed.

Copy-paste recipe:

```bash
# The key file must already be live at https://example.com/$INDEXNOW_KEY.txt
curl -sS -X POST "https://api.indexnow.org/indexnow" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d "$(python3 - <<'PY'
import json, os
print(json.dumps({
    "host": "example.com",
    "key": os.environ["INDEXNOW_KEY"],
    "urlList": ["https://example.com/new-page"]
}))
PY
)" -w '\nHTTP %{http_code}\n'
```

## 4. Bing Webmaster Tools JSON API

- Use either OAuth 2.0 (recommended) or a Bing Webmaster API key generated in Bing Webmaster Tools. For API-key calls, the JSON base is `https://ssl.bing.com/webmaster/api.svc/json/<Method>?apikey=$BING_API_KEY`; keep the key in the environment and never commit it.
- **`SubmitUrlBatch`** accepts up to **500 URLs per batch** for a verified site:

```bash
curl -sS -X POST \
  "https://ssl.bing.com/webmaster/api.svc/json/SubmitUrlBatch?apikey=${BING_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"siteUrl":"https://example.com/","urlList":["https://example.com/new-page"]}'
```

- **`SubmitFeed`** submits the sitemap/feed URL for the site:

```bash
curl -sS -X POST \
  "https://ssl.bing.com/webmaster/api.svc/json/SubmitFeed?apikey=${BING_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"siteUrl":"https://example.com/","feedUrl":"https://example.com/sitemap.xml"}'
```

- **`GetUrlSubmissionQuota`** returns the site's remaining URL submission quota. Read it before each batch and stop/schedule later when the quota is exhausted; do not hardcode a per-site daily number because Bing's quota is dynamic per site.

```bash
curl -sS \
  "https://ssl.bing.com/webmaster/api.svc/json/GetUrlSubmissionQuota?apikey=${BING_API_KEY}&siteUrl=https%3A%2F%2Fexample.com%2F"
```

- **Legacy SOAP/POX APIs are marked for retirement on August 31, 2026.** Use the REST/JSON API only; do not build new integrations against SOAP/POX endpoints or old WSDL URLs.
- Verify method parameter names and response shapes against the current Microsoft Learn Bing Webmaster API reference before automating; API keys are per user, not per site.

## 5. Post-deploy verification loop

Run this only against a deploy the user has authorized, with a read-only check first:

1. **Live URL check:** request the canonical URL without following redirects; require HTTP 200 (not 3xx, 403, 429 or 5xx) and the final canonical host/protocol. Verify the raw HTML contains the intended title, meta robots, canonical, H1 and JSON-LD, and that the content is not an empty shell.
2. **Internal link and sitemap check:** confirm the URL is linked internally and appears in the canonical sitemap; confirm removed/redirected URLs are removed from the sitemap. Check `robots.txt` and `sitemap.xml` return 200 and parse.
3. **Submit only after confirmation:** submit the sitemap through Search Console/Bing and send changed URLs to IndexNow or Bing `SubmitUrlBatch` as appropriate. Record status codes; 200/202/204 means received/accepted only.
4. **Verify later, not instantly:** after search engines have had time to crawl, check URL Inspection API/UI (Google) and Bing Webmaster Tools crawl/index reports. Use site-restricted search only as a rough smoke signal, not proof of indexing.
5. **Measure and wait:** allow crawl/reindex time (often days to weeks) and use the 28-day evidence window in `seo/measurement-and-audit`; investigate errors (5xx, blocked, canonical conflicts) before resubmitting.

## Pre-merge checklist

- [ ] Only free official routes are used; no paid indexing service and no legacy sitemap ping call exists.
- [ ] URLs return 200 without redirects, are canonical, have correct raw HTML metadata and are linked/sitemapped before submission.
- [ ] User confirmation was obtained before external writes; tokens/keys are read from the environment and never committed or logged.
- [ ] Google Indexing API is used only for eligible `JobPosting`/`BroadcastEvent` URLs; URL Inspection API is read-only and within quota.
- [ ] IndexNow key file returns exact key with 200/no redirect, host/key scope is correct, batches respect 10,000 URLs/host and debounce; Bing batches respect 500 and `GetUrlSubmissionQuota`.
- [ ] Post-deploy verification records status and raw HTML, treats submission success as receipt only, and schedules a later index check.

## Sources

- [Google: Sitemaps API submit](https://developers.google.com/webmaster-tools/v1/sitemaps/submit)
- [Google: URL Inspection API](https://developers.google.com/webmaster-tools/v1/urlInspection.index/inspect)
- [Google: Search Console API limits](https://developers.google.com/webmaster-tools/limits)
- [Google: Indexing API quickstart](https://developers.google.com/search/apis/indexing-api/v3/quickstart)
- [Google: Indexing API quotas](https://developers.google.com/search/apis/indexing-api/v3/quota-pricing)
- [IndexNow: Protocol documentation](https://www.indexnow.org/documentation)
- [Microsoft Learn: Bing Webmaster API](https://learn.microsoft.com/en-us/bingwebmaster/)
- [Microsoft Learn: Bing Webmaster API access](https://learn.microsoft.com/en-us/bingwebmaster/getting-access)
- [Microsoft Learn: Bing Webmaster API protocols and SOAP/POX retirement](https://learn.microsoft.com/en-us/bingwebmaster/api-protocols)
