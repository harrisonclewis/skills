# Crawl and index

Read when changing URLs, redirects, status codes, canonical tags, robots directives, robots.txt, sitemaps, pagination, hreflang or internal and outbound links.

Crawlers discover and consolidate pages through URLs, HTTP responses and links. Decide one canonical URL for every indexable page, make every other URL point to it unambiguously, and keep crawl paths small and honest.

Related skills: `seo/rendering-and-metadata` (server HTML and framework status handling), `seo/bots-and-ai-search` (crawler access), `seo/content-quality` (user-generated and affiliate content), `seo/site-migrations` (redirect maps and moves), `seo/index-submission` (sitemaps and submission).

## 1. One canonical URL per page

- **Host, protocol and path:** pick one origin (`https://www.example.com` or apex), redirect the others permanently, and prefer HTTPS with valid certificates. Pick trailing-slash behavior per route and redirect the other form. Do not serve the same page on both forms with 200.
- **Canonical tag:** emit one absolute self-referencing `<link rel="canonical" href="https://...">` in the server `<head>` on every indexable page. Duplicate or filtered URLs point to the canonical page. Do not point canonical at a URL that redirects, returns an error, is `noindex`, or is blocked by robots.txt.
- **Cross-domain canonicals for syndication:** when the same article is republished on another site, the copy may point its canonical to the original publisher's URL while the original remains self-canonical and returns 200. Never cross-canonical pages with different content, and never let syndicated copies canonicalize to each other. Use the HTTP `Link` canonical header for non-HTML files such as PDFs.
- **Consistency:** canonical tag, sitemap entry, internal links, `og:url` and hreflang must all use the same canonical URL. Do not declare different canonicals in the HTML and an HTTP `Link` header.
- **Fragments and tracking:** never use a URL fragment as canonical. Strip tracking parameters and session IDs from canonical URLs and internal links.
- **Canonical vs `noindex`:** use canonical for duplicates that should consolidate signals; use `noindex` only when the page must stay out of the index. Never add `noindex` to a page you canonicalize elsewhere, and never rely on canonical alone to remove a page from the index.

## 2. Status codes, soft 404s and redirects

| Situation | Response |
| --- | --- |
| Real page | `200` with useful HTML in the source |
| Removed page, no replacement | `404` (or `410` when permanently gone) |
| Removed page with a close replacement | `301`/`308` to the replacement, one hop |
| Temporary move or maintenance | `302`/`307`; keep short-lived and not for permanent URL changes |
| Rate limiting or overload | `429` or `503` with `Retry-After`; do not serve a 200 error page |

- **Never return 200 for an error state.** A "not found" or empty template served with `200` is a soft 404; return the framework's 404 status with the error page. Also avoid a 200 page that is only an app shell or "loading" state with no content.
- **Never redirect removed pages to the home page.** It is a soft 404 and confuses users and crawlers. Redirect only to a relevant replacement; otherwise return 404/410 and remove the URL from sitemaps.
- **No chains or loops.** Redirect directly to the final canonical URL in one hop. Audit legacy redirect maps for chains, loops and redirects to error pages.
- **Canonicalize host/protocol mistakes with redirects**, not by serving duplicate 200s. Keep redirect targets on the canonical origin.
- **5xx is not a content page.** An error page must not be cached as valid content or indexed; fix the failure rather than masking it.

## 3. Robots meta, preview controls and `X-Robots-Tag`

- **Page directives:** keep robots directives in the server HTML `<head>`; omit them for indexable pages or emit explicit `index,follow`. Use `noindex` to exclude a page, `nofollow` to stop following links on it, and `none` for both. Combine directives with commas or separate tags; when instructions conflict, the most restrictive applies.
- **Preview controls:** `nosnippet` hides text and video previews and also prevents the content from being used as direct input for AI Overviews and AI Mode; `max-snippet:<number>` limits text preview length (`0` equals `nosnippet`, `-1` lets Google choose) and similarly limits use as direct input for AI Overviews and AI Mode; `max-video-preview:<number>` limits video snippet seconds. Use `data-nosnippet` to hide only parts of the text.
- **Image previews:** `max-image-preview:large` allows large image previews in Search, Google Images and Discover; Discover recommends it for large visual cards along with a strong `og:image`. `standard` or `none` restricts previews. Limiting snippets or image previews can reduce Discover and AI-feature visibility, so apply restrictions deliberately, not site-wide by default.
- **`unavailable_after: <date/time>`:** removes a URL from search results after a valid RFC 822, RFC 850 or ISO 8601 date; invalid values are ignored. Use it for genuinely time-limited pages, not instead of returning 404/410 or removing expired content.
- **`X-Robots-Tag`:** use the HTTP header for PDFs, images, video and other non-HTML resources, or for site-wide rules at the server/CDN. It accepts the same rules as meta robots and an optional crawler prefix (`X-Robots-Tag: googlebot: noindex`). As with meta `noindex`, the resource must stay crawlable and not blocked by robots.txt for the directive to be seen.

## 4. robots.txt

- **Crawl control, not indexing control.** robots.txt tells crawlers what they may fetch. To keep a page out of the index, allow crawling and serve `noindex` (meta or `X-Robots-Tag`). A disallowed URL can still be indexed as a URL without a snippet if linked elsewhere.
- **Location and scope:** serve one UTF-8 plain-text file at the origin root (`/robots.txt`), reachable over the canonical scheme/host, without auth or a redirect chain. Rules apply only to that scheme, host and port.
- **Groups:** one or more `User-agent:` lines followed by `Allow`/`Disallow` rules; the most specific matching user-agent group applies, and `*` is a fallback. Keep rules small and test them against real paths.
- **Do not block CSS, JS, images or fonts** needed to render public pages. If a global disallow is needed, explicitly allow rendering assets for search crawlers.
- **Sitemap line:** add absolute `Sitemap: https://...` lines for the XML sitemap or sitemap index. Sitemap lines are independent of user-agent groups.
- **Errors:** a 5xx or 429 on `robots.txt` can pause crawling; a 404 means "no restrictions". Do not use `401`/`403` to throttle. Monitor `robots.txt` availability.
- **Not a security boundary.** Never put secrets, private URLs or admin tokens in robots.txt; use authentication for private areas.
- Keep crawler-specific policy (search vs training vs user-triggered) in `seo/bots-and-ai-search`.

## 5. XML sitemaps

- **Only canonical, indexable, 200 URLs.** Exclude redirects, 404s, `noindex` pages, blocked URLs, duplicates and non-canonical query variants. Every `<loc>` is absolute and matches the page's canonical.
- **Limits:** one sitemap holds up to 50,000 URLs and 50 MB uncompressed (UTF-8). Split larger sets and reference them from a sitemap index. Nested sitemap indexes are not supported.
- **`lastmod`:** use W3C Datetime; only update it for significant page changes (content, structured data, links), not cosmetic edits such as a copyright year. Omit it if you cannot keep it truthful. Google ignores `priority` and `changefreq`.
- **Discovery:** list sitemaps in robots.txt and submit the sitemap or index through Search Console (or the API) when the user confirms. A sitemap is a hint; submission does not guarantee crawling or indexing.
- **Removed pages:** remove them from the sitemap when they return 404/410 or are redirected. Do not leave stale entries.
- **Image, video and news sitemaps:** use namespace extensions inside the sitemap or separate sitemaps. Image sitemaps list `<image:loc>` for images Google might miss; video sitemaps require `<video:thumbnail_loc>`, `<video:title>`, `<video:description>` and `<video:content_loc>` or `<video:player_loc>` for primary video content that Googlebot can fetch; news sitemaps require `<news:publication>` (`name`, `language`), `<news:publication_date>` and `<news:title>`, only for articles from the last two days, up to 1,000 news entries per sitemap. The same canonical/200/accessibility rules apply.
- **Generate from the same canonical URL source as the page metadata** so the sitemap and canonical tags cannot drift. Test XML escaping and valid dates in CI or build output.

## 6. Pagination, facets and internal search

- **Paginated series:** each page in a series is its own URL. Keep page 1 and page 2+ self-canonical and crawlable; do not canonicalize every page to page 1, which hides deeper items. Do not rely on `rel=next`/`prev` for Google indexing; crawlable links still matter.
- **Facets and filters:** decide which combinations deserve indexable pages. Use stable query parameter names and canonicalize only truly equivalent URLs. Blocking a facet in robots.txt does not remove it from the index: crawlers cannot see `noindex` on a blocked URL, and linked URLs can still appear without content. Keep low-value facets crawlable with `noindex`, or avoid generating crawlable links to them.
- **Internal site-search results:** make them `noindex` and keep them out of sitemaps and crawlable `<a>` links (use a form or client-side search interaction, not linked result URLs). Do not robots-block a URL that must serve `noindex`; if you disallow search paths to save crawl, accept that result URLs can still be indexed as URLs.
- **Infinite spaces:** do not expose unbounded combinations of sort, filter and pagination links. Cap crawlable combinations and make the useful subset linkable from normal navigation.
- **Sitemaps:** include only the facet or pagination pages you want indexed; never submit every generated combination.
- **Canonical test:** if two URLs show materially the same content, pick one canonical; if they show different items, each is a real page and needs its own metadata.

## 7. Internal links, orphans and click depth

- **Real links:** use crawlable `<a href="https://...">` links for navigation. A click handler on a `<div>` or a JS-only route change without anchors is invisible to crawlers and users without JS.
- **Descriptive anchors:** anchor text should describe the destination; avoid "click here" and generic links. Do not `nofollow` internal links to pages you want indexed.
- **Orphans:** every important public page should be reachable from at least one crawlable internal link, not only from the sitemap. Use navigation, hubs, related links or breadcrumbs.
- **Click depth:** keep important pages within about three clicks of the home page. Flatten deep archives and add hub pages where category trees exceed that.
- **Link to canonicals:** never link to duplicate, redirected or tracking-parameter URLs from navigation or content.
- **Audit output:** crawl a local build or inspect generated HTML for missing `href`s, 3xx internal links, 404s, orphan pages and pages only reachable via sitemap.

## 8. Outbound links and user-generated content

- **Normal editorial links:** no `rel` attribute when you trust the destination and want Google to crawl it.
- **Paid, sponsored and affiliate links:** mark advertisements, sponsorships, paid placements and affiliate links with `rel="sponsored"` (preferred; `nofollow` is still accepted). Do not hide commercial relationships or pass ranking credit through paid links.
- **User-generated content:** mark links in comments, forum posts, profiles and other user submissions with `rel="ugc"` (add `nofollow` if also untrusted). Sanitize submissions so users cannot control `rel` attributes, moderate spam, and consider `noindex` for untrusted new-user pages; see `seo/content-quality`.
- **`nofollow`:** use when other values don't apply and you would rather Google not associate with or crawl the linked page; multiple `rel` values can be combined. These are hints: linked pages may still be discovered through sitemaps or links from other sites.
- **Internal links:** never `nofollow`, `ugc` or `sponsored` links to your own indexable pages. Use crawlable internal links for discovery, or robots.txt if you truly need to stop fetching a URL.

## 9. hreflang and internationalization

- **Language-region codes:** use valid BCP 47 (`en`, `en-GB`, `pt-BR`), not country-only codes. Use `x-default` for the global fallback if provided.
- **Reciprocal cluster:** each localized page links to every version, including itself, with `<link rel="alternate" hreflang="...">` in the head or equivalent `Link` headers. Every target must return 200 and be indexable.
- **Canonical alignment:** each language page's canonical should be that same-language URL (or the best same-language substitute), never another language; hreflang and canonical must not conflict.
- **Distinct content:** do not create hreflang pages for machine translations that are identical or empty. Same-language duplicates use canonical, not hreflang.
- **Sitemaps:** add `xhtml:link` alternates only if you keep them in sync with the page tags; incorrect alternates hurt more than none.

## 10. URL structure

- **Separate words with hyphens, not underscores.** Google reads a hyphen as a word boundary and an underscore as joining words (`/summer-dresses`, not `/summer_dresses`). Make slug helpers output hyphens, and check framework defaults and file-based routes.
- **Don't rename live URLs just to remove underscores.** It is a recommendation with no stated penalty, and every move risks traffic. Switch when the URL is changing anyway, with a one-hop `301`.
- Use lowercase, readable paths with stable slugs. Paths are case sensitive, so `/Apple` and `/apple` are two URLs; redirect to one. Use words in the audience's language and percent-encode non-ASCII characters in `href`s.
- Use `key=value` parameters joined with `&`, and as few as possible. Never use a fragment to load different content. Avoid session IDs, dates unless meaningful, and unnecessary parameters.
- Keep URLs stable after publication. If a slug or route changes, add a one-hop 301 from the old URL to the new canonical and update internal links and sitemaps.
- Do not expose internal IDs, stack names or file extensions unless required. Shorter is not automatically better; clarity and permanence are.
- Avoid parameter order permutations and trailing-slash variants; normalize at the edge or router and redirect to the chosen form.

## Pre-merge checklist

- [ ] Every indexable page returns 200, has one absolute self-referencing canonical, and uses the canonical host/protocol/trailing-slash form; canonical and sitemap use the same URL.
- [ ] New URLs are lowercase and hyphen-separated; no live URL was renamed only for style.
- [ ] Removed pages return 404/410 or 301 to a relevant replacement; no redirect chains, loops or home-page redirects.
- [ ] Error states use real 4xx/5xx statuses; no soft 404s return 200.
- [ ] No indexable page or required asset is blocked by robots.txt; no noindex page is canonicalized elsewhere; robots.txt has the sitemap URL, and robots directives are not hidden behind a robots.txt block.
- [ ] Sitemap contains only canonical 200 URLs, is within size limits, `lastmod` is truthful, and any image/video/news extensions follow their required fields and freshness limits.
- [ ] Preview controls (`nosnippet`, `max-snippet`, `max-image-preview`, `unavailable_after`) are intentional and set via meta or `X-Robots-Tag` for non-HTML resources, without accidentally hiding Discover or AI visibility.
- [ ] Pagination/facets are crawlable and not all canonicalized to page 1; internal site-search results are noindexed and not exposed as crawlable links; important pages are linked, within reasonable click depth, and have hreflang/canonical alignment where localized.
- [ ] Paid/affiliate and user-generated links carry `sponsored`/`ugc` (plus `nofollow` where appropriate); internal links to indexable pages are unqualified; syndicated copies use cross-domain canonical correctly.

## Sources

- [Google: How to specify a canonical URL](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Google: URL structure best practices](https://developers.google.com/search/docs/crawling-indexing/url-structure)
- [Google: How Google interprets robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt)
- [Google: Robots meta tag, data-nosnippet and X-Robots-Tag specifications](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag)
- [Google: Qualify your outbound links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links)
- [Google: Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [Google: Image sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/image-sitemaps)
- [Google: Video sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/video-sitemaps)
- [Google: News sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap)
- [Google: Block indexing](https://developers.google.com/search/docs/crawling-indexing/block-indexing)
- [Google: Localized versions (hreflang)](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Google: Managing crawling of faceted navigation](https://developers.google.com/crawling/docs/faceted-navigation)
- [Google: Prevent user-generated spam](https://developers.google.com/search/docs/monitor-debug/prevent-abuse)
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
