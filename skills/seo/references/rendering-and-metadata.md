# Rendering and metadata

Read when building or changing a public page template, head metadata, SSR/prerender, mobile parity, error pages, images or frontend performance.

Crawlers and link unfurlers read the server response first. Render the page's meaning, head and status in HTML before JavaScript, then make the client hydrate the same result rather than replacing it.

Related skills: `production/web-delivery` (serving and caching), `frontend/ui-routing` (routes and redirects), `seo/crawl-and-index` (canonical, robots and status rules), `seo/structured-data` (JSON-LD).

Framework APIs change; check the framework's current metadata and routing docs before relying on an export name.

## 1. Server HTML is the source of truth

- **Render without JavaScript:** the response must contain the primary content, one `<h1>`, title, meta description, canonical, robots directives, Open Graph/Twitter tags and JSON-LD. Disable JavaScript or use `curl` to verify the raw HTML.
- **Hydration must match:** do not remove or rewrite metadata, canonical tags, headings or structured data in a client effect after hydration. If the client changes a route, update metadata deliberately only for client navigations while keeping the initial server response correct.
- **Never inject canonical or `noindex` with JavaScript:** Google may render JavaScript, but canonicalization happens before and after rendering and conflicting or late directives behave unpredictably. Emit the canonical and robots directives in the server HTML; if a canonical cannot be server-rendered, leave it out of the HTML rather than emitting a different one and let one source define it, per `seo/crawl-and-index`.
- **Do not remove `noindex` with JavaScript:** a `noindex` in the initial HTML may stop Google from rendering or executing the page, so a client script that later removes it cannot be relied on. Only put `noindex` in the HTML when the page should stay out of the index.
- **No client-only public pages:** an SPA shell that renders all content after hydration is weak for crawlers, social previews and users on slow connections. Prerender or server-render every public, indexable route; keep authenticated app views out of the index.
- **Lazy-loading and infinite scroll:** do not hide primary content or important links behind clicks, tabs, hover or scroll-only loading; Google does not interact with the page. Load content when it enters the viewport and keep primary content in the initial DOM. For infinite scroll or "load more", give each chunk a persistent, unique, crawlable URL (for example `?page=2`), link the chunks sequentially with `<a href>` and update the URL with `replaceState` as the user scrolls, so Back still leaves the page (`seo/search-policies`).
- **Status before body:** settle redirects and 404/410 statuses on the server before streaming the body. Do not stream a 200 shell and switch to a 404 client-side; status codes cannot be corrected after headers are sent.
- **Streaming:** place title, canonical, robots and critical head tags before any streamed body chunk. Do not rely on late-streamed head content for metadata or JSON-LD.
- **Cache safety:** never cache personalized or session-bearing HTML as public; public pages must be session-free. Set `Vary` or `Cache-Control` intentionally so shared caches do not mix responses.

## 2. Mobile-first parity

Google indexes and ranks primarily from the mobile version of a page, so mobile and desktop must carry the same meaning.

- **Same content and metadata:** responsive designs share HTML automatically; with dynamic serving or separate URLs (m-dot), serve equivalent primary content, one clear `<h1>`, titles, meta descriptions and alt text on both versions. Moving content into accordions or tabs is fine if the content stays in the HTML.
- **Same directives and links:** use the same robots meta tags and robots.txt rules on mobile and desktop; never put `noindex` or `nofollow` only on the mobile version. Keep navigation and important links crawlable on mobile too.
- **Same structured data and URLs:** emit the same JSON-LD on both versions with URLs updated to that version; for separate URLs, mobile canonicals point to the desktop URL, desktop pages link the mobile alternate, and hreflang stays within each version's URLs.
- **Accessible resources and status:** do not block mobile CSS, JS, images or fonts; return the same 404/410/5xx status on both versions, and make sure mobile URLs have no fragments and do not redirect many distinct desktop URLs to one mobile home page.
- **Verify both versions:** check raw mobile HTML and rendered output after responsive or layout changes; on separate URLs verify both Search Console properties.

## 3. Head metadata

| Element | Rule |
| --- | --- |
| `<title>` | One per page, unique and descriptive, primary topic first. Around 50–60 characters is a useful display target, not a hard ranking limit; search engines may rewrite snippets. |
| `<meta name="description">` | One per page, accurate summary around 150–160 characters. It may be used for snippets; it is not a direct ranking factor. |
| Headings | One clear `<h1>` matching the page's main topic, followed by a logical `<h2>`/`<h3>` outline. Do not use headings only for styling. |
| Canonical | One absolute `<link rel="canonical">` pointing to the canonical 200 URL; see `seo/crawl-and-index`. |
| Robots | Omit for indexable pages, or emit explicit `index,follow`; use `noindex` only where intended. Never put conflicting meta robots and `X-Robots-Tag` values. |
| Open Graph | `og:title`, `og:description`, `og:url`, `og:type`, `og:image` (absolute HTTPS URL, ideally 1200×630) and `og:site_name` where available. |
| Twitter/X | `twitter:card` (`summary_large_image` when appropriate), title, description and image; set only tags the platform actually uses. |
| Language/locale | `<html lang="...">` matching the content, plus hreflang alternates where localized. |
| Favicon | Stable square icons referenced in head; crawlers and feeds use them. |

- **Template defaults are not enough:** every page needs its own title, description and canonical. Avoid appending the site name twice or emitting two `<title>` tags from layout and page templates.
- **Escaping:** user or CMS content in metadata must be HTML-escaped by the template engine; never concatenate raw strings into attributes.
- **Absolute URLs:** use absolute canonical, alternate and social image URLs so previews and canonical tags survive syndication and protocol changes.

## 4. Framework pitfalls

Examples below show common patterns, not a requirement to use one stack. The invariant is the same everywhere: metadata and status in the server response, verified in raw HTML.

- **Next.js App Router:** export `metadata` or `generateMetadata` from server layout/page files; metadata exports are ignored in client components. Use `app/robots.ts` and `app/sitemap.ts` for generated files, `notFound()` for 404s and `redirect()`/`permanentRedirect()` for redirects. Check `metadataBase` so relative URLs resolve to the canonical origin. Dynamic params are async in current App Router versions.
- **Nuxt:** set SEO tags with `useSeoMeta`/`useHead` so SSR emits them, and avoid client-only overrides. Use Nitro server routes or modules for `robots.txt`/sitemaps; return real 404s with `createError({ statusCode: 404 })` and redirects with `navigateTo(url, { redirectCode: 301 })` where supported.
- **SvelteKit:** put head tags in layouts/pages (`<svelte:head>`), load data in `+page.server.ts`/`+layout.server.ts`, and throw `error(404)` or `redirect(301, url)` from load functions. Verify whether a route is prerendered; do not disable SSR for public pages without a prerender path.
- **Astro:** frontmatter runs at build/server time; a shared layout should own `<head>` metadata and accept title/description/canonical/JSON-LD slots. Generate `robots.txt` and sitemaps with endpoints or the framework integration; static builds need configured redirects/404 output, while server output must return real statuses.
- **Remix / React Router:** export `meta` based on loader data, throw/return real 404 responses from loaders, and use `redirect()` for server redirects. Check that the route's `meta` merges layout data rather than overwriting it.
- **Server templates (Blade, Django, Jinja, Razor, Go templates):** pass metadata through a single layout partial with escaped values, render 404 templates with the 404 status, and ensure redirects happen before rendering. Add a test that hits the raw response and asserts head tags and status.

## 5. Error, auth and private pages

- **404/410 pages:** keep navigation and helpful links, but return the correct status. A styled error page served as 200 is a soft 404.
- **Auth walls:** signed-in or account pages should be `noindex` and excluded from sitemaps; do not gate public content behind a login unless it is intentionally not indexable.
- **Maintenance and previews:** return 503 with `Retry-After` for maintenance, and add authentication or `noindex` to preview/staging deployments. Never expose staging URLs as canonical.
- **Client-side navigation:** an in-app route change to a missing view must still surface a real 404 when requested directly; do not break deep links or browser back/forward.

## 6. Core Web Vitals and performance budgets

- **Field targets at the 75th percentile (mobile and desktop):** LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Treat these as "good" thresholds, not guarantees or direct ranking scores; use field data (CrUX/RUM) first, lab tools for diagnosis.
- **LCP:** reduce TTFB, eliminate render-blocking CSS/JS in the initial path, preload only the actual LCP image/font, serve the hero image at the right size, and avoid lazy-loading above-the-fold media.
- **INP:** keep long JavaScript tasks off the main thread, break up hydration, defer non-critical scripts, avoid heavy event handlers and third-party scripts. Chrome's Interaction to Next Paint replaced FID in 2024.
- **CLS:** reserve dimensions for images, video, ads, embeds and fonts; use `font-display` and fallback metrics; never inject banners or consent UI above existing content without space.
- **Budgets in CI:** set measurable budgets (for example LCP/resource size/JS bytes on key templates) and fail on regressions. Do not claim a field metric from a single lab run; field data is 28-day rolling and may lag deploys.

## 7. Responsive images and media

- Use `<img>` with `srcset` and `sizes` (or `<picture>` for art direction/formats), and set intrinsic `width` and `height` or `aspect-ratio` to prevent layout shift.
- Serve modern formats (WebP/AVIF) with fallbacks, resize on the server/CDN rather than shipping a large image scaled down in CSS, and keep explicit dimensions in Open Graph images.
- `loading="lazy"` only for below-the-fold images; keep the likely LCP image eager with `fetchpriority="high"` and avoid lazy-loading it. Use `decoding="async"` where appropriate.
- Meaningful images need descriptive `alt` text; decorative images use `alt=""`. Do not put text in images as the only way to convey page meaning.
- Video: use a poster image, captions/transcript where useful, and structured data only for primary video content (see `seo/structured-data`).

## Pre-merge checklist

- [ ] Raw HTML (JavaScript disabled or `curl`) has title, description, one H1, canonical, robots directives, social tags and JSON-LD.
- [ ] Initial server response uses the correct 200/301/404/410/503 status; redirects and errors happen before streaming.
- [ ] Client hydration does not overwrite or remove head tags or main content; canonical and `noindex` are in server HTML and not injected or removed by JavaScript; no public page is client-rendered only.
- [ ] Primary content and links are present without interaction; lazy-loading is viewport-based and infinite scroll chunks have persistent crawlable URLs.
- [ ] Mobile and desktop versions share primary content, headings, metadata, robots directives, structured data, links, alt text and status (or the responsive page serves the same HTML).
- [ ] Framework metadata, sitemap/robots and error handling patterns are verified against raw output, not just browser DOM.
- [ ] Field CWV budgets are defined and lab checks catch regressions; images are responsive, sized and not lazy-loaded above the fold.
- [ ] Staging/preview/auth pages are noindexed or protected and excluded from sitemaps and canonicals.

## Sources

- [Google: Valid page metadata](https://developers.google.com/search/docs/crawling-indexing/valid-page-metadata)
- [Google: Snippets and title links](https://developers.google.com/search/docs/appearance/snippet)
- [Google: JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Google: Fix lazy-loaded content](https://developers.google.com/search/docs/crawling-indexing/javascript/lazy-loading)
- [Google: Mobile-first indexing best practices](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing)
- [web.dev: Core Web Vitals](https://web.dev/articles/vitals)
- [web.dev: Responsive images](https://web.dev/learn/design/responsive-images)
