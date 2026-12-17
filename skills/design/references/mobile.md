# Mobile

Read when a page or component will be used on a phone: an app shell, a full-height layout, a fixed bar, an input, a tappable control; or when something works in desktop Chrome but feels wrong on a phone.

Most "it feels janky on mobile" reports are not animation problems. They are a stuck hover, a grey flash on tap, a page that zooms into an input or a button under the browser bar, and nearly all of them are one line of CSS or a meta tag. Page structure and safe-area offsets are `design/layout`; drags and swipes are `design/gestures`; touch target size is `design/accessibility`; the phone-width pass is `review-ui`.

## When to use

- Setting up the viewport, global touch styles or browser bar colour for an app.
- Building a full-height screen, a fixed header or bottom bar, or a form used on phones.
- Fixing sticky hover, tap flashes, lag, input zoom, pull-to-refresh or content under the notch.
- Building an installable web app.

## 1. The baseline

Put this in place before the first component:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, interactive-widget=resizes-content">
<meta name="theme-color" media="(prefers-color-scheme: light)" content="#ffffff">
<meta name="theme-color" media="(prefers-color-scheme: dark)" content="#0a0a0a">
<meta name="color-scheme" content="light dark">
```

```css
html {
  -webkit-tap-highlight-color: transparent;
  -webkit-text-size-adjust: 100%;
}
button, a, [role="button"] { touch-action: manipulation; }
button, [role="button"], [role="tab"] { -webkit-user-select: none; user-select: none; }
```

- **NEVER `user-scalable=no` or `maximum-scale=1`.** Zoom is how many people read. If a page zooms into an input, fix the input.
- **Ask the browser what it can do, never which device it is:** `(hover)`, `(pointer)`, `env()` and `dvh`, not the user agent or the screen width. A tablet can have a trackpad and a laptop a touchscreen, so support both at once.

## 2. Symptoms

| On the phone | Fix |
| --- | --- |
| Hover style stays after a tap | `@media (hover: hover) and (pointer: fine)` (section 3) |
| Grey or blue flash on tap | `-webkit-tap-highlight-color: transparent`, with your own pressed state (section 3) |
| A tap feels late | Feedback on press, and `touch-action: manipulation` (section 3) |
| The bottom of the screen is hidden, or jumps while scrolling | `100dvh` or `100svh` (section 4) |
| Content sits under the notch or home bar | `viewport-fit=cover` with `env(safe-area-inset-*)` (section 4) |
| The page zooms into an input | A 16 px field (section 5) |
| Pulling down a sheet refreshes the page | `overscroll-behavior` (section 6) |
| Holding a button selects its label | `user-select: none` on controls (section 7) |
| The page scrolls while swiping a carousel | `touch-action: pan-y` (`design/gestures`) |
| The browser bar is the wrong colour | One `theme-color` per scheme (section 8) |

## 3. Taps

- **Gate every hover style** behind `@media (hover: hover) and (pointer: fine)`. A tap applies `:hover` and leaves it there. Check the compiled CSS, because a utility framework's `hover:` class may gate on hover alone or not at all.
- **Respond when the finger lands, not when it lifts.** Style `:active` (the press in `design/motion`) on every tappable element: you have removed the browser's own flash, so this is the only feedback left. The action still runs on `click`, so people can slide off to cancel.
- **Keep `:focus-visible`** as it is; none of this touches the focus ring.

## 4. Height and edges

- **`100dvh` for an app shell, a drawer or a full-screen overlay:** it follows the browser bar. **`100svh` for a hero or first screen:** it stays still while the page scrolls. `100vh` is the height with the bar hidden, so a pinned button ends up underneath it.
- **Fixed bars, sheets and toasts pad for the safe area:** `padding-bottom: calc(1rem + env(safe-area-inset-bottom, 0px))`. The insets are `0` without `viewport-fit=cover`.
- **Check with the keyboard open.** `interactive-widget=resizes-content` makes it shrink the page on Android Chrome; iOS Safari lays the keyboard over the page, so a pinned action there needs checking by hand.

## 5. Inputs

- **Field text is at least 16 px on touch screens**, or iOS zooms in and doesn't zoom back. Both ways to do it are in `design/typography`.
- **Choose the keyboard:** `type` and `inputmode` are in `design/accessibility`. Add `enterkeyhint` (`search`, `send`, `next`, `done`) so the return key says what it does, and `autocapitalize="none"` with `autocorrect="off"` on usernames, codes and keys.

## 6. Overscroll

- **`overscroll-behavior: contain` on every inner scroller**: a sheet's content, a chat, a sidebar.
- **`overscroll-behavior: none` on `html` only in an app shell** that does its own scrolling. On an ordinary page, people expect pull-to-refresh.
- **NEVER block scrolling with `touchmove` and `preventDefault()`.**

## 7. Selection

- **Controls aren't selectable; content is.** `user-select: none` (with `-webkit-`) belongs on buttons, tabs, chips and drag handles. Never on `body`, a layout root, table cells, errors, IDs or link text in prose.
- `-webkit-touch-callout: none` only on an image or link used as a control, because holding a real link is how people open it in a new tab.

## 8. Browser bar colour

- **One `theme-color` per colour scheme**, matching the colour at the very top of the page, not the brand colour. If the app has its own theme switch, update the tag when it changes.
- An installable app uses the same colours in its manifest (`theme_color`, `background_color`).

## 9. Test on a phone

- **Device emulation shows none of this:** sticky hover, the tap flash, the moving browser bar, input zoom, overscroll, safe areas and the keyboard need real hardware. Open the dev server on a phone over the local network, with remote devtools.
- Use a phone a few years old, turn it sideways once, and test installed if that is supported.
- **No phone available? Say which fixes you read from code and which the user must check.** Never call it fixed from emulation.

## Before you finish

| Pattern | Fix |
| --- | --- |
| `user-scalable=no` or `maximum-scale` in the viewport meta | Remove it; 16 px fields |
| `:hover` outside `@media (hover: hover) and (pointer: fine)` | Wrap it |
| Tap highlight removed and no `:active` style | Add the pressed state |
| `100vh` on an app shell or pinned bar; `100dvh` on a hero | `100dvh`; `100svh` |
| `env(safe-area-inset-*)` without `viewport-fit=cover` | Add it to the meta tag |
| A fixed bottom bar with no safe-area padding | Add the inset |
| A field under 16 px on touch | One of the two fixes in `design/typography` |
| User-agent or width checks to detect touch | `(hover)` and `(pointer)` queries |
| `user-select: none` on `body` or content | Controls only |
| One `theme-color` in an app with two themes | One per scheme |

## Pre-merge checklist

- [ ] The viewport and global touch baseline are in place, and zoom still works.
- [ ] Hover is gated, and every control has a pressed state.
- [ ] Full-height screens use `dvh` or `svh`; fixed bars clear the safe area and the keyboard.
- [ ] Fields don't zoom and open the right keyboard.
- [ ] Inner scrollers contain their overscroll; controls don't select, content does.
- [ ] Every **Before you finish** detection checked against the diff.
- [ ] Tried on a real phone, or stated as not verified.
