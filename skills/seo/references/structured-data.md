# Structured data

Read when adding or changing JSON-LD, schema.org types, `@graph` entities or rich-result markup.

Structured data describes what is already visible on the page. Use JSON-LD as the default format, keep entities consistent and serialized safely, and validate against current feature docs instead of promising rich results.

Related skills: `seo/rendering-and-metadata` (head and server output), `seo/crawl-and-index` (canonical pages), `seo/measurement-and-audit` (Search Console enhancement reports).

Rich-result features and eligibility change; always check Google's current Search Gallery before implementing a type.

## 1. Ground rules

- **Describe visible content only.** Every fact in markup (name, price, rating, author, date, address, FAQ text) must be visible to users on the same page. Do not create blank pages for markup or mark up hidden/inaccurate data.
- **Match the page's primary topic.** Use one coherent entity graph per page; do not mark up unrelated products, reviews or organizations just because they appear in a footer.
- **No fake or undisclosed incentivized reviews/ratings.** `AggregateRating` and `Review` require genuine, visible reviews and must follow current review-snippet guidelines. Never self-serve fabricated ratings. A review given in exchange for money, discounts or free products must say so clearly on the page.
- **JSON-LD is recommended** because it is easiest to maintain and validate. Microdata and RDFa are supported, but do not mix formats for the same entity in conflicting ways.
- **Markup is not a ranking boost.** Rich results are eligibility-based and not guaranteed; they can vary by query, device, locale and region. Incorrect markup can trigger manual actions or lose eligibility.
- **Remove or update markup with the page.** When content changes, price/availability ends, a job closes or an event passes, update or remove the corresponding JSON-LD in the same change.

## 2. JSON-LD graph and identity

- **Use stable `@id` values** (absolute URLs with fragments, such as `https://example.com/#organization`) for entities reused across pages: Organization, WebSite, LocalBusiness, Person. Reference them with `{"@id": "..."}` instead of duplicating divergent copies.
- **`@graph`** is convenient for a page with several linked nodes:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Example Co",
      "url": "https://example.com/",
      "logo": "https://example.com/logo.png"
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com/",
      "name": "Example Co",
      "publisher": { "@id": "https://example.com/#organization" }
    },
    {
      "@type": "WebPage",
      "@id": "https://example.com/guides/seo#webpage",
      "url": "https://example.com/guides/seo",
      "name": "Technical SEO guide",
      "isPartOf": { "@id": "https://example.com/#website" }
    }
  ]
}
```

- **Keep IDs identical across templates.** Do not emit two Organization nodes with different names or logos on the same site. Put site-wide entities in the root layout and page-specific entities in the page template.
- **Use absolute URLs** for `url`, `@id`, `image`, `logo`, `sameAs` and `mainEntityOfPage`.
- **Do not over-mark:** fewer complete, accurate properties beat every possible schema.org property filled with guesses.

## 3. Types to use

Check the current Google feature docs for required and recommended properties; the table lists the usual core fields and where rich results apply.

| Type | Core fields | Notes and eligibility |
| --- | --- | --- |
| `Organization` | `name`, `url`, `logo`; `sameAs`, `contactPoint`, `address` | Site-wide identity on home/About; `sameAs` only official profiles. |
| `WebSite` | `name`, `url`; `publisher` | Site identity and search/name understanding. The sitelinks search box rich result is retired; do not add a `SearchAction` expecting one. |
| `BreadcrumbList` | `itemListElement` with `position`, `name`, `item` | Reflect visible breadcrumbs; paths must match real URLs. |
| `Article`, `NewsArticle`, `BlogPosting` | `headline`, `image`, `author` (Person/Organization), `datePublished`, `dateModified`, `publisher`, `mainEntityOfPage` | For editorial content; dates must match visible/actual publish and update dates. |
| `Product` | `name`, `image`, `offers` (`price`, `priceCurrency`, `availability`, `url`); `brand`, `sku`, `description` | Merchant/product snippets require visible price and availability and often Merchant Center/feed eligibility; add `aggregateRating`/`review` only when genuine and visible. |
| `SoftwareApplication` | `name`, `applicationCategory`, `operatingSystem`; `offers` or `aggregateRating` where applicable | Use for apps/tools; ratings must be real and visible. |
| `LocalBusiness` (and subtypes) | `name`, `address`, `url`, `telephone`, `image`; `geo`, `openingHoursSpecification`, `priceRange` | Match the real business location and Business Profile; do not use for virtual businesses without a physical location unless a subtype fits. |
| `Event` | `name`, `startDate`, `location`; `endDate`, `eventStatus`, `offers`, `performer`, `organizer`, `image` | Only upcoming/real events; update or remove canceled/past events. |
| `VideoObject` | `name`, `thumbnailUrl`, `uploadDate`, `description`; `contentUrl` or `embedUrl`, `duration` | Video must be primary and visible/playable on the page; keep thumbnail and duration accurate. |
| `JobPosting` | `title`, `description`, `datePosted`, `hiringOrganization`, `jobLocation` (or `jobLocationType`), `validThrough`, `baseSalary` where applicable | Only real open jobs; remove expired postings. Also one of the few types eligible for the Google Indexing API. |

- **Page-specific types** (`Product`, `Event`, `JobPosting`, `VideoObject`, `Article`) can be on one page each; avoid multiple incompatible primary entities without clear `mainEntity`.
- **FAQ and HowTo:** do not add `FAQPage` or `HowTo` markup expecting rich results. Google retired FAQ rich results in May 2026 and HowTo rich results are gone; the schema types may still exist for other consumers, but they are not a Google rich-result feature.
- **Sitelinks search box:** retired; no `SearchAction` markup can bring it back.
- **Check the gallery:** types such as `Recipe`, `Book`, `Course`, `Review` and others remain only if listed in the current Google Search Gallery with their current requirements.

## 4. Safe `<script>` serialization

- **Do not interpolate raw strings into JSON.** Build a data structure and serialize it with the framework's JSON encoder, escaping `<` as `\u003c` (and optionally `>`/`&` and U+2028/U+2029) so user text cannot close the script tag.
- **Escape all user-controlled values** (titles, product names, reviews, addresses) before serialization. A string containing `</script><script>` must remain inert data.
- **Place JSON-LD in head or body**, once per page, with `type="application/ld+json"`. With a strict CSP, serve it as normal DOM or allow its nonce/hash consistently; do not break the page to bypass CSP.
- **Server-render the markup** with the visible content; if a client updates it on navigation, keep the initial HTML valid for crawlers and avoid duplicate conflicting nodes.

## 5. Validation and monitoring

- **Validate rendered HTML**, not just the JSON object: use Google's Rich Results Test for eligible Google features and schema.org's validator for general vocabulary. Check the raw server output with JavaScript disabled.
- **Test after deployment in Search Console:** Review enhancement reports (Products, Articles, Breadcrumbs, Events, Jobs, Videos, etc.) for errors and warnings. A valid page can still be ineligible or simply not shown.
- **Add a build/test check** that parses each generated `<script type="application/ld+json">` block, verifies JSON, checks required fields for the chosen types, and asserts serialization escaping on hostile input.
- **Do not validate only syntax:** required-field errors, mismatched URLs, invalid dates, missing visible content and expired offers are all failures even when JSON parses.
- **Compare with visible page facts** in tests or review: price, availability, rating count, title, author, dates, address and breadcrumbs must match exactly.

## Pre-merge checklist

- [ ] JSON-LD is server-rendered, valid JSON, safely escaped, and describes only visible, accurate page content.
- [ ] IDs and URLs are absolute and consistent across page templates; no duplicate conflicting Organization/WebSite nodes.
- [ ] Chosen type is in the current Google feature docs; required fields are present and `@id` references resolve.
- [ ] No `FAQPage`/`HowTo`/sitelinks-search-box rich-result promises; no fake reviews or ratings; expired jobs/events/products are removed or updated.
- [ ] Rich Results Test/schema validator and a local parse/field test pass on generated HTML.

## Sources

- [Google: Introduction to structured data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Google: Structured data general guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- [Google: Search Gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery)
- [Google: Article structured data](https://developers.google.com/search/docs/appearance/structured-data/article)
- [Google: Product structured data](https://developers.google.com/search/docs/appearance/structured-data/product)
- [Google: VideoObject structured data](https://developers.google.com/search/docs/appearance/structured-data/video)
- [Google: JobPosting structured data](https://developers.google.com/search/docs/appearance/structured-data/job-posting)
- [Google Search Central: Updates (FAQ rich result deprecation, May 2026)](https://developers.google.com/search/updates)
- [schema.org](https://schema.org/)
