---
title: /review-ui
description: Look at every state of a UI change before calling it done, at phone and desktop widths.
order: 14
section: Commands
---

# /review-ui

`/review-ui` checks a user-interface change by rendering every state it can reach on a throwaway page, trying worst-case data, checking phone and desktop widths, interrupting animations, loading on a slow connection and reading what a diff removed. It reports what it saw and removes its test page afterwards. It doesn't fix the change itself.

## When to use it

- Before calling any UI change done.
- Building a component or page from a design file or screenshot.
- Reviewing a frontend diff, including the lines it deleted.
- Checking how a component behaves at phone and desktop width.
- Trying to break a component with awkward but realistic data.
- Finding out why a page jumps while it loads.

Use something else when:

- You want automated UI tests written: use the [`testing`](../skills/testing.md) guidance.
- You want a design reviewed before code exists: use the [`design`](../skills/design.md) guidance.
- The change has a bug with a clear cause: use [`/fix`](fix.md).

## How to run it

```text
/review-ui [component or page]
```

`/review-ui` takes no options.

| Argument | What it does |
| --- | --- |
| nothing | Verifies the change in your current diff |
| a component or page | Verifies that component or page |

## Examples

### Review the change in your diff

```text
/review-ui
```

The agent reads your diff, builds a temporary dev-only page for each non-trivial component, and flips through loading, empty, error, one item, many items, stale data and each role the code can reach. You get a short report of what broke and where the page is running so you can look yourself.

### Check a component at phone and desktop width

```text
/review-ui projects table
```

The table is checked at phone width (about 375 px) and desktop width, in light and dark. The report names anything that widens the page, hides the page numbers, makes a touch target smaller than 44 px or depends on hover.

### Build a page from a design

```text
/review-ui settings card from the design file
```

Design values are mapped to the project's existing tokens and controls. You get a comparison table showing what matches, what was rounded to the nearest token, and what the design draws but the code can't reach. A difference of more than 2 px or a colour on a different step is a question for you, not a silent change.

### Try to break a component

```text
/review-ui the members list with worst-case data
```

The demo data is swapped for values real people produce: a long hyphenated name, a one-letter name, an email with nowhere to wrap, a missing photo, and lists of 0, 1 and over 1,000. You get what broke and what held up, plus any choice that is yours to make, such as whether a long name wraps or is cut short.

### Find out why a page jumps

```text
/review-ui the projects page on a slow connection
```

The page is loaded with a slow connection and an empty cache at both widths, then used: forms submitted, tabs hovered, dialogs opened. The report names each thing that moved, what caused it and how serious it is, starting with buttons that move just as you tap them.

### Check an animation or a frontend diff

```text
/review-ui the new dialog animation and its diff
```

The animation is replayed at about a tenth of its speed and stepped through, then watched at full speed. It is also reversed halfway and toggled quickly, to find jumps and lost clicks. The diff's removed lines are read for lost labels, focus rings, announcements, reduced-motion rules and button types. Only what visibly broke is reported, with the skill that owns the fix.

## What to expect

- **A throwaway page that is removed.** One folder holds the page, its fixtures and a state switcher, excluded from production builds. It is deleted, with its route and fixtures, when the work lands.
- **It never edits the component to fake a state.** Fixtures are fed at the data boundary and look like real product data. A state the code cannot reach is listed as missing, not invented.
- **It checks for real.** Phone and desktop, light and dark, long unbreakable text, emoji, right-to-left text, 320 px containers, both themes, 200% zoom and reduced motion, where the component varies.
- **It can't replace a real phone.** Sticky hover, input zoom and swipes only show on real hardware, so it tells you what is left to try by hand.
- **If no browser is available, it says so.** It hands over the URL, the state list and the widths to check, and never claims a visual check it didn't do.
- **It reports, it doesn't fix.** Fixes belong to the owning skill, and automated tests for these states belong to testing.

## Related

- [Design](../skills/design.md) for layout, colour, typography and motion rules.
- [Frontend](../skills/frontend.md) for components, data and routing.
- [Testing](../skills/testing.md) for automated UI tests.
- The full procedure your agent follows: [`skills/review-ui`](../../skills/review-ui/SKILL.md).
