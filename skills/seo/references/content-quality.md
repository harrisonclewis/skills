# Content quality

Read when writing, templating or generating public content, titles, descriptions, programmatic pages or user and third-party content.

Search rewards pages that satisfy a real need. Agents can mass-produce templates, copy and generated text faster than anyone can review them, so treat content as a product decision: one clear intent per page, unique value and honest attribution.

Related skills: `seo/rendering-and-metadata` (titles and descriptions), `seo/structured-data` (visible facts), `seo/crawl-and-index` (canonical and noindex), `seo/audit-rubric` (auditing content), `seo/search-policies` (the other spam policies and live sources).

## 1. Search intent per page

- **One page, one intent:** identify the page's primary job (informational, navigational, commercial or transactional/local) and write the title, H1, body and structured data for that intent. Do not combine unrelated intents or create a separate thin page for every keyword variant.
- **Match the query's expected answer:** check what the top results and the page itself actually provide. A comparison page, a how-to and a product page need different structures; a page that only repeats the question or keyword fails the intent.
- **Titles and descriptions match the page:** titles should describe the page accurately with the primary topic first, no clickbait, withheld information or stale year; descriptions should summarize the specific page. Google may rewrite title links and snippets when they are vague, boilerplate or inaccurate; see `seo/rendering-and-metadata`.
- **Distinct purpose:** before adding a page, ask what a person gains that they cannot get from an existing page on the site. If the answer is nothing, consolidate or do not publish it.

## 2. Thin and duplicate content

- **Thin pages:** placeholder pages, empty directories, search/filter combinations with no results, auto-filled location or tag pages and stub articles add little value. Keep them `noindex` or out of the build until they have unique, useful content, and keep them out of sitemaps.
- **Duplicate and near-duplicate pages:** do not publish the same content on multiple slugs, subdomains or locales without a clear reason. Choose one canonical page and redirect or `noindex` variants; for genuinely localized versions use hreflang with real translation, not machine translation of the same text.
- **Boilerplate and scraping:** don't repackage feeds, search results, product descriptions from merchants or other sites' articles with only superficial changes (synonyms, reordered sentences, translation, stitching). Thin affiliate pages and copied descriptions are spam policy violations; add original tests, data, comparison or functionality.
- **Consolidate, don't multiply:** one strong page with the full answer beats several overlapping pages competing for the same query. Merge and redirect overlapping pages when they serve the same intent.

## 3. Programmatic and scaled page generation

- **Safe when each page has unique, useful data or functionality:** templates are fine for real inventory, distinct records, local business data, original research, calculators or tools where the page changes meaningfully per URL and is accurate. Programmatic titles and descriptions are appropriate when they are human-readable, page-specific and diverse.
- **Spam when the purpose is ranking with little value:** generating many pages from keyword permutations, city/ZIP swaps, AI paraphrases, scraped feeds, search results or translations without adding value is Google's **scaled content abuse** policy, regardless of whether the content was created by humans, automation or generative AI. It covers pages that make little sense to readers or exist mainly to capture search traffic.
- **Guardrails in code:** require a minimum of useful unique data before a page becomes indexable; keep generated or unreviewed output `noindex` or unreleased; set thresholds and alerts on published page counts, near-duplicate rates and thin-content ratios; review generated metadata, alt text and structured data for accuracy before publishing. Fact-check AI output: models predict plausible text, not guaranteed facts.
- **Disclose automation when a reader would expect it:** explain how automated or AI-assisted content was produced and what human review it received. Do not present generated content as hand-written expertise.

- **Review AI output before it ships:** a person checks facts, titles, descriptions, alt text and structured data. For Merchant Center, AI-generated images keep the IPTC `TrainedAlgorithmicMedia` metadata, and AI-generated titles and descriptions are labelled as such.

## 4. Site reputation and expired domains

- **Site reputation abuse:** do not host third-party or low-quality commercial content (for example sponsored affiliate articles, unrelated gambling or loan pages, white-label sections) on a strong domain mainly to borrow its ranking signals. Content created by users, freelancers or partners must be editorially integrated, clearly attributed and disclosed, consistent with the host site's quality and purpose, and not duplicated across many sites. Third-party content alone is not a violation. Outside the EEA a violation can bring a manual action; inside it, Google may instead treat the section as separate from the main site.
- **Keep sections accountable:** every section needs an owner, editorial standards and a way to report problems. Do not rent out subfolders or subdomains for content you would not publish on the main site.
- **Expired domains:** do not buy an expired domain and repurpose it for low-value or unrelated commercial content to inherit its links or history. Before using an acquired domain, check Search Console for manual actions and URL removals and clean up previous spam.
- **User-generated content:** publish a spam policy, moderate or rate-limit new accounts, `noindex` new-user content until it earns trust, and mark user links `ugc`; see `seo/crawl-and-index`. Monitor for spikes in published pages or spammy keywords.

## 5. Authorship and E-E-A-T signals kept honest

- **E-E-A-T is not a single ranking factor:** Google's systems look for experience, expertise, authoritativeness and trustworthiness, with trust most important, especially for health, financial, safety and other YMYL topics. Signals must describe real people and real work.
- **Real authors:** add bylines where readers expect them and link to author pages with real names, roles, backgrounds and credentials. Never fabricate authors, credentials, AI-generated headshots or expertise. If AI assisted, say so honestly rather than inventing a human expert.
- **Show the work:** include first-hand evidence such as tests, measurements, photos, original data, sources and clear dates. Keep facts current and update dates only for substantive changes, not cosmetic refreshes.
- **Trust pages and consistency:** maintain accurate About, Contact, ownership and policy pages; use the same organization name, URL, logo and key facts across the site and structured data; never fake reviews, ratings, citations or third-party mentions.

## 6. Titles matched to intent

- **One unique title per page:** make the main title and `<title>` agree, use the same language as the page, avoid boilerplate suffixes repeated across every page, keyword stuffing and multiple competing headings. Update stale years or "2024" templates.
- **Descriptions and snippets:** write page-specific descriptions that state what the page offers and match its content; programmatic descriptions should combine real page data, not keyword lists. Preview controls such as `nosnippet` or `max-snippet` belong in `seo/crawl-and-index`.
- **Test for content accidents:** add checks for empty or duplicated titles/descriptions/H1s, placeholder lorem/`undefined`/template tokens, pages with no main content, unexpected new indexable routes and missing canonical or unintended `noindex` after generation.

## Pre-merge checklist

- [ ] Every indexable page has one clear search intent and unique value; thin, empty, near-duplicate and placeholder pages are not indexable or in sitemaps.
- [ ] Titles, descriptions, H1s and structured data match the page's intent and content; no stale, duplicated, keyword-stuffed or untranslated boilerplate metadata.
- [ ] Programmatic/scaled pages have unique useful data or functionality per page, are fact-checked, and have thresholds, noindex gating and alerts against low-value mass generation.
- [ ] No site-reputation, expired-domain or thin-affiliate patterns; third-party and user-generated content is moderated, integrated, attributed and disclosed; user links are qualified.
- [ ] Authorship and expertise signals are truthful; no fabricated authors, credentials, reviews or citations; dates reflect real updates and automation is disclosed where expected.

## Sources

- [Google: Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies)
- [Google: Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google: Guidance on generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)
- [Google: Prevent user-generated spam](https://developers.google.com/search/docs/monitor-debug/prevent-abuse)
- [Google: Influencing title links](https://developers.google.com/search/docs/appearance/title-link)
- [Google: Control your snippets](https://developers.google.com/search/docs/appearance/snippet)
