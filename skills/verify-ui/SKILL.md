---
name: verify-ui
description: Run when the user asks to verify a UI change before calling it done. Covers state pages, worst-case data, design matching, interrupted animations, slow loads, diffs and phone width.
argument-hint: "[component or page]"
disable-model-invocation: true
---

# Verify UI states

A UI change is done when someone has looked at every state it can reach, not when the happy path compiles. This command is the workbench: a throwaway page per component, the stress cases its inputs allow, the comparison against a design, the animation slowed down and interrupted, the page on a slow connection and the removed lines of a diff. It reports what it saw; the fix belongs to the skill that owns it, and automated tests to `testing/ui-tests`.

`$ARGUMENTS` may name the component or page. If not, verify the change in the current diff.

## When to use

- Before calling any UI change done.
- Building from a design file or screenshot.
- Reviewing a frontend diff.
- Checking a component at phone and desktop width.
- Trying to break a component with realistic worst-case data.
- Checking that animations can be interrupted and that nothing jumps on a slow connection.

## Reference files

| Read | When |
| --- | --- |
| [references/verifying-states.md](references/verifying-states.md) | State pages, stress scenarios, design comparison, slowed animations, diff review |
| [references/worst-case-data.md](references/worst-case-data.md) | The component renders names, numbers, text, images or lists it doesn't control |
| [references/moving-and-loading.md](references/moving-and-loading.md) | The change animates, can be dragged, or shows anything that loads after the page |
| [references/mobile-and-desktop-checks.md](references/mobile-and-desktop-checks.md) | Before calling any UI done: phone and desktop checks |

## 1. Mobile and desktop

- **Check every UI change at phone width (~375 px) and desktop width** (full list in [references/mobile-and-desktop-checks.md](references/mobile-and-desktop-checks.md)) before calling it done: actions bottom right (stacked full width on phones, primary on top), header actions wrap below the title, tables scroll horizontally inside their container, page numbers hide on small screens, touch targets ≥ 44 px, nothing widens the page.

## 2. See every state before calling it done

- **Look at the states, don't assume them.** For a non-trivial component, render each state its code can reach (loading, empty, error, one, many, stale, each role) on a throwaway dev-only page fed with product-shaped fixtures, plus the stress cases its inputs allow (long and unbreakable text, emoji, RTL, 320 px, 200 % zoom, both themes). Building from a design maps every value to an existing token and reports what was rounded. Reviewing a diff reads the removed lines for lost labels, focus styles and motion guards. Details in [references/verifying-states.md](references/verifying-states.md).
- **Use realistic worst-case data, not demo data:** long and one-letter names, unbreakable emails, missing fields, 0, 1 and very many. Values and failure signs in [references/worst-case-data.md](references/worst-case-data.md).
- **Never claim a visual check you didn't do.** No browser at hand: say so and hand over the URL.

## 3. Interrupt it, and load it slowly

- **Reverse every animation halfway and toggle it quickly.** It must turn round from where it is, end in the state of the last click and never lose a click.
- **Load the page throttled with the cache off, at both widths, then use it.** Nothing moves unless the user moved it. Both passes are in [references/moving-and-loading.md](references/moving-and-loading.md).

## Pre-merge checklist

- [ ] Checked at phone and desktop width, light and dark.
- [ ] Every reachable state and the relevant stress cases seen in a browser (or stated as not verified).
- [ ] Worst-case data tried: long, short, missing, zero, one and very many.
- [ ] Animations interrupted halfway; nothing jumped, restarted or ignored a click.
- [ ] Loaded on a slow connection at both widths, then used; no unexplained movement.
- [ ] A design build maps every value to a token and lists what was rounded.
- [ ] Removed lines read for lost labels, focus styles, announcements and motion guards.
- [ ] Every **Before you finish** detection in the references touched by the change checked against the diff.
- [ ] State page, fixtures and route removed; tests per `testing/ui-tests`.
