# Site migrations

Read when moving domains, replatforming, changing URL paths or schemes, or planning redirect maps, sitemap cutovers and rollback.

A migration changes URLs; search engines must discover the new URLs and follow redirects from the old ones. Treat it as a controlled release: inventory real URLs before launch, prove parity at launch, monitor both sides after launch and keep a rollback path.

Related skills: `seo/crawl-and-index` (canonicals, redirects, status codes), `seo/rendering-and-metadata` (metadata and raw HTML parity), `seo/index-submission` (sitemaps and submission), `seo/measurement-and-audit` (reporting), `production/deployment` (release and rollback).

## 1. Redirect map from real crawled URLs

- **Inventory the old site:** collect URLs from every sitemap, Search Console indexed pages and links, server/CDN logs and analytics (a full seasonal cycle where possible), CMS routes and menus. Include images, videos, PDFs and downloads, CSS/JS assets, feeds, robots.txt and sitemap files, not only HTML pages.
- **Normalize before mapping:** decide the new scheme/host/trailing-slash/parameter rules first, strip tracking parameters and fragments, and group parameter variants so one rule does not leave duplicates behind.
- **Map every URL to a relevant final destination:** use exact mappings for one-offs and pattern rules for sections. Every old URL with an equivalent new page gets a `301`/`308` to that page; consolidated pages redirect to the consolidated page; removed pages with no replacement return `404`/`410`. Never send large sets of unrelated URLs to the home page.
- **One hop only:** redirect each old URL directly to the final canonical URL on the new site. Fix chains and loops, keep targets on the canonical origin/scheme, and do not mix temporary `302`/`307` redirects into a permanent move.
- **Keep the map in code or config with tests:** store redirects in version control or a CMS export, review changes and test every mapping programmatically. Do not leave the only copy in a hosting dashboard.

## 2. Parity checks before and at launch

- **Production readiness:** every new URL returns `200` with a self-referencing canonical on the new URL. Remove staging `noindex` tags, robots.txt disallows, basic auth or password gates that were only for development; confirm the production robots.txt and sitemap list only new canonical URLs.
- **Content and metadata parity:** carry over titles, descriptions, H1s, body content, images and alt text, internal links, structured data, `og:url` and hreflang, all rewritten to the new URLs. Update navigation, breadcrumbs, canonical tags and JSON-LD so no old URLs remain.
- **URL and status parity:** check old-to-new redirects, slash and case normalization, query handling, hreflang reciprocity, mobile/desktop parity and 404/410 behavior. Ensure no catch-all route returns `200` for unknown paths and no removed page redirects to home.
- **Hreflang and syndication:** update every alternate URL to the new host and keep the cluster reciprocal; if pages were cross-canonicalized to another domain for syndication, switch them to self-canonical new URLs unless the syndication relationship still applies.
- **Automated checks:** run a redirect-map test over the inventory asserting one-hop 301/308, final target status, no loops, no chains and no redirects to `noindex`/blocked URLs. Run metadata and link checks on a production-like build before cutover.

## 3. Launch and submission

- **Cut over cleanly:** switch DNS, TLS, server routing and CDN in a planned window, ideally during lower traffic. Verify redirects with `curl -I` without following redirects and check HTML/status parity on sample URLs from each section.
- **Capacity and crawl readiness:** make sure the new host can handle redirected crawler traffic plus normal crawling; check TLS certificates, DNS for all variants, WAF/CDN allowlists and asset availability.
- **Search Console:** verify the old and new properties, including all www/non-www, HTTP/HTTPS and subdomain variants. For a domain or subdomain move, file **Change of Address** on every verified old variant after redirects are live; do not use it for HTTP-to-HTTPS or www/non-www moves on the same domain. Do not chain moves (A to B then B to C) without waiting for stabilization.
- **Sitemaps and links:** submit the new sitemap in Search Console/Bing (with user confirmation; see `seo/index-submission`), keep the old sitemap temporarily for comparison or remove it once the new one is established, and update internal links, social profiles, ads and important external links to point to the new URLs.
- **Immediately confirm:** spot-check robots.txt, sitemaps, key landing pages, canonical tags, structured data and response headers on the live new site.

## 4. Launch-day and post-launch monitoring

- **Watch both hosts:** monitor redirect hit volume, 404/410s, 5xx, TLS errors and crawler access on old and new domains using server/CDN logs, uptime checks and alerts. A spike in old-site 404s or redirect chains means the map is incomplete.
- **Search Console and analytics:** track Index Coverage/Page Indexing, sitemap status, crawl stats and query/page performance on both properties; compare old versus new landing pages, clicks and impressions. Expect temporary fluctuation over weeks to months depending on site size; allow the 28-day evidence window in `seo/measurement-and-audit` before judging trends.
- **Fix issues in the map, not ad hoc:** when logs or Search Console show 404s, redirects to error pages, canonical conflicts or missing pages, add explicit mappings and tests rather than broad catch-all redirects.
- **Keep redirects long term:** keep old redirects for at least a year (Google's site-move guidance recommends generally at least one year, and Search Console keeps its Change of Address relationship for 180 days), and longer or indefinitely while old links still receive traffic. Keep paying for the old domain for at least a year to prevent takeover.

## 5. Rollback and safe timing

- **Prepare rollback before launch:** keep the old deployment and data available, document how to reverse DNS/routing changes, and keep redirect rules reversible. If the move fails badly, restore the old site, point traffic back, and make redirects one-hop back to the old canonical URLs rather than leaving a mixed chain.
- **Change one thing at a time:** do not combine a domain move, URL structure change, replatform and redesign in one release; split large sites into sections so a failure is contained. Stage and test the new site against a crawlable preview that is not exposed to search engines.
- **Cancel a move cleanly:** a Search Console Change of Address can be canceled within 180 days of filing; remove the old redirects and add `301`s from the new site back to the old for the reversal, then verify both properties and update sitemaps and internal links.
- **Document the cutoff:** record the launch date, redirect-map version, property variants, Change of Address date and monitoring owners so later audits and rollbacks can trace what changed.

## Pre-merge checklist

- [ ] Redirect map is built from real crawled URLs (sitemaps, logs, analytics, Search Console, CMS), covers assets and media, and maps each old URL to a relevant final `200` URL in one hop or returns `404`/`410`.
- [ ] New pages return 200 with self-canonical new URLs, no staging `noindex`/robots/auth blocks, and parity of content, metadata, hreflang, structured data, internal links, mobile and status codes.
- [ ] Automated redirect tests cover every mapping for status, one-hop final target, no loops/chains and no redirects to blocked or error URLs; unknown routes do not return 200.
- [ ] Domain moves file Change of Address for all verified old variants after redirects are live; HTTP/HTTPS and www/non-www moves skip it; new sitemap is submitted after confirmation and internal/external links are updated.
- [ ] Launch-day and post-launch monitoring covers old and new status codes, logs, Search Console and analytics; fixes go into the tested map; expectations are set for weeks-to-months recrawl.
- [ ] Rollback steps, old deployment availability and Change of Address cancellation (within 180 days) are documented; old redirects are kept at least a year or while traffic remains.

## Sources

- [Google: How to move a site](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Google: Change of Address tool](https://support.google.com/webmasters/answer/9370220)
- [Google: Move a site with no URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-no-url-changes)
- [Google: 301 redirects](https://developers.google.com/search/docs/crawling-indexing/301-redirects)
- [Google: Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
