# Layout shift

Read when content arrives late (fonts, images, data, banners), when a label, count or state changes size, or when something "jumps".

Content must not move unless the user just moved it. Developers rarely see the problem, because their cache is warm and their data takes 40 ms; people on a slow connection tap the wrong button. One rule fixes nearly all of it: **make the final size known before the content arrives**. Recording shifts on a slow connection is `review-ui`; the CLS target for public pages is `seo/rendering-and-metadata`; movement inside an animation is `design/motion`.

## When to use

- Building a skeleton, a list, a card with an image, or anything that loads after the page.
- Adding a button whose label changes, a live number, an inline error or a banner.
- Loading a web font, or rendering on the server something only the browser knows.
- "The page jumps", "the button moved as I clicked", a poor CLS score.

## 1. Cause, not symptom

- **NEVER hide, fade or delay content to mask a shift**, and never put a tall `min-height` on a wrapper to absorb it. The jump is still there and the page is slower.
- **The element that moved is rarely the cause.** Look above and beside it for whatever changed size, and fix that in the shared component.
- **Movement the user asked for is fine**, at the moment they ask: opening an accordion, adding a row. A result that lands a second after the click and pushes the page is a shift; show the pending state at its final size at once.

## 2. Fonts

- **Give the web font a fallback with matching metrics** (`size-adjust`, `ascent-override`, `descent-override`, `line-gap-override`), generated from the font file by the framework or a tool. Never guess the numbers.
- **Preload the one or two files used above the fold.** One variable font avoids a second jump when bold arrives.
- Inline SVG icons with `width` and `height`, never an icon font.

## 3. Images and embeds

- **`width` and `height` on every `<img>`, `<video>` and inline SVG**, with `height: auto; max-width: 100%`. For uploads, store the dimensions and render them.
- **Size the box, not the picture:** an avatar's wrapper has the size, and initials or an icon fill the same box.
- `aspect-ratio` on video and iframes; a `min-height` near the usual size for embeds that grow.

## 4. Data and skeletons

- **A skeleton is the size of what replaces it:** each bar sits in a box of the text's full line height, the row count matches the page size, and every line a typical item has is there. The surest way is the real component in a loading state.
- **Refreshing keeps the old data on screen** (`frontend/ui-data`); never collapse a list to a spinner.
- **A block that may not exist doesn't push its way in.** For "3 pending invites" or a usage warning: reserve its place, put it where it pushes nothing, or know before the first paint.
- **`table-layout: fixed` with set column widths** where rows load or re-sort.

## 5. Text and numbers

- **`tabular-nums` on every number that changes**, and a `min-width` in `ch` where it can gain a digit.
- **A button keeps its width when its label changes** (Save to Saving…, Copy to Copied). Stack the labels in one grid cell and hide the inactive ones; a spinner goes over the hidden label, not in its place:

```css
.labels { display: inline-grid; }
.labels > * { grid-area: 1 / 1; }
.labels > [data-hidden] { visibility: hidden; }
```

- **Text that turns bold when selected reserves its bold width** with a hidden bold copy (`::after` with `content: attr(data-text)`, `height: 0`, `visibility: hidden`).

## 6. States

- **A border that appears on hover, focus or selection is there all along**, transparent, or drawn with `outline` or `box-shadow`.
- **An inline error doesn't push the submit button** out from under the pointer: reserve a line under the field where it can appear as the user leaves the field.
- **"Saved" and "Copied" have a place reserved**, or appear in the button or a toast. Toasts always float.

## 7. Scrollbars and banners

- **Opening a dialog doesn't move the page.** `scrollbar-gutter: stable` on `html`, or the scroll lock adds the scrollbar's width back, to fixed headers too. Don't do both.
- **The same setting stops the jump when a page grows long enough to scroll.** Test with scrollbars always shown; macOS hides this from you.
- **Cookie, announcement and "new version" banners** are in the first paint or float over the page; never inserted at the top after load.

## 8. First paint

- **What the browser knows, the server must know too.** A collapsed sidebar, theme or signed-in header read only on the client paints one layout and swaps to another: use a cookie, or a placeholder of the final size (`design/design-system`).
- **CSS decides layout by width, not script.** A script media query guesses on the server and corrects itself in front of the user.
- **`if (!mounted) return null` is a shift.** Render the same size from the start.

## 9. Scroll position

- **NEVER insert above what someone is reading.** Show "3 new posts" and insert on click.
- **Loading earlier messages keeps the place:** add the height gained to the scroll position.
- `scroll-margin-top` on linked sections under a sticky header; a sticky header never changes its height in the flow.

## Before you finish

| Pattern | Fix |
| --- | --- |
| An `<img>`, `<video>` or inline SVG without `width` and `height` | Add them |
| A web font with no metric-matched fallback | Generate one |
| A spinner or `fallback={null}` where a list or card will appear | A skeleton of the final size |
| Skeleton bars sized to the font, not the line height | A box of the full line height |
| A button whose width follows its current label | Stacked labels |
| A changing number without `tabular-nums` | Add it |
| `border` only in `:hover`, `:focus` or a selected state | A transparent border throughout |
| A conditional block above content, shown once data loads | Reserve it or move it |
| `overflow: hidden` on `body` with no scrollbar compensation | `scrollbar-gutter: stable`, or pad by its width |
| `if (!mounted) return null`, or layout from a script media query | Same size from the server; CSS media queries |
| `opacity` or a delay added to hide a jump | Remove it and fix the size |

## Pre-merge checklist

- [ ] Everything that arrives late has its final size reserved, skeletons included.
- [ ] Labels, numbers, errors and selected states don't move their neighbours.
- [ ] Dialogs, scrollbars, banners and toasts don't move the page.
- [ ] The server and browser paint the same layout first.
- [ ] Nothing is inserted above what the user is reading.
- [ ] Every **Before you finish** detection checked against the diff.
- [ ] Loaded on a throttled connection with the cache off, at phone and desktop width (`review-ui`), or stated as not verified.
