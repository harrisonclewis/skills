# Worst-case data

Demo data flatters a design: names that fit, counts that need no separator, every optional field filled in. Replace it with values a real person could produce. Random strings prove nothing, because the reply is "that never happens"; use a realistic value or the longest one the API accepts.

## Build the fixture

- **List every value the component renders** with its source and its limit (validation schema, database column, form `maxlength`). Include counts, timestamps, badge text, images and the length of the list itself. "No limit found" is a finding, and so is a form and an API that disagree.
- **One worst-case fixture, many failures:** spread them across the first few rows, a long name in one and a one-letter name in the next, as real data does.
- **Keep separate states for empty, exactly one and very many.**
- **Change the data, never the component**, and feed it at the same boundary as the other states ([verifying-states.md](verifying-states.md)).
- Use `example.com` or `.test` addresses, so nothing points at a real person.

## Values

Use the rows that match the component's fields.

| Field | Values | What tends to break |
| --- | --- | --- |
| Name | `Aleksandra Wiśniewska-Kowalczyk`, `Christopher Alexander Montgomery III` | Wrapping, initials |
| | `J`, `Jo`, or no name at all | Empty-looking rows, tiny link targets, no fallback |
| | `Đặng Thị Ngọc Hân`, `王秀英`, `نور الهدى عبد الرحمن` | Clipped accents, initials, direction |
| | `Seán O'Brien-Ó Súilleabháin`, `🦊 Fox`, `👩🏽‍💻 Priya` | Escaping, half an emoji as an initial |
| Email, URL, ID | `bartholomew.fitzgerald@northwind-industries-holdings.example.com`, a UUID | Nowhere to wrap; pushes the row's menu off the edge |
| | `first.last+billing@example.com` | Validation that rejects `+` |
| File name | `Q3 Board Deck — FINAL (revised) v12 [approved by legal].pdf` | Truncation hides the version |
| Label | `Benachrichtigungseinstellungen`, a French string 30 % longer | Fixed-width buttons, wrapped badges |
| | Twelve tags on one item, or one very long tag | A wall of tags |
| Free text | `<script>alert(1)</script>`, `&amp;`, a line break, 2,000 characters | Escaping, clamping |
| Number | `0`, `1`, `1284`, `12345678.9`, `-42.5`, missing | "1 members", separators, width, `NaN` |
| Percentage | `0`, `142`, a total of zero | Bars past their end, division by zero |
| Time | now, 12 days ago, 3 years ago, tomorrow, an empty date | "0 seconds ago", "1 January 1970", the wrong day in another time zone |
| Image | missing, a broken URL, 4000 × 200, a dark logo on a dark theme | No fallback, stretching, invisibility |
| List | 0, 1, the page size, the page size plus one, 1,000+ | Empty state, an empty last page, slow scrolling |
| Status | every status at once; the current user in the list | Uneven badges, actions you shouldn't have on yourself |

## Read what broke

| What you see | Usual cause | Fix in |
| --- | --- | --- |
| An avatar or icon squashed into an oval | It is allowed to shrink | `flex-shrink: 0` (`design/layout`) |
| Text past its box, or the row's menu pushed off | The text column won't shrink | `min-width: 0`, and `overflow-wrap: anywhere` on emails and URLs (`design/layout`) |
| A badge on two lines | It is allowed to wrap | `white-space: nowrap` (`design/typography`) |
| Two items that look identical | Cut at the end, where they differ | Middle truncation (`design/typography`) |
| A stray dash or blank line | A placeholder for a missing optional value | Leave the line out, or reserve it on purpose (`design/ux-copy`) |
| Wrong initials or `�` | Splitting on spaces and taking the first code unit | Split by grapheme (`Intl.Segmenter`), with a fallback icon |
| "1 members" | A hard-coded plural | `Intl.PluralRules` (`design/ux-copy`) |
| Accents cut off | Tight leading with hidden overflow | Looser line height (`design/typography`) |
| Digits that jitter | Proportional figures | `tabular-nums` (`design/layout-shift`) |
| Scrolling stutters on a long list | Every row rendered | Pagination (`frontend/ui-lists`) |

## Report

- **Say which are broken** (unreadable, unreachable or wrong), **which are ugly**, and **which are fragile** (fine today, no limit or fallback).
- **List choices separately**, with a recommendation: wrap or truncate, what a missing role shows.
- **Say what held up**, so nobody "fixes" it.

## Before you finish

| Pattern | Fix |
| --- | --- |
| `aaaaaaaa…` or lorem ipsum as the long case | A realistic value, or the schema's limit |
| Only long text tried | Also short, missing, one, zero and very many |
| Markup or CSS edited to cause a break | Change the fixture |
| A real person's details in a fixture | Invented names on `example.com` |
