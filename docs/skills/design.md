---
title: Design
description: Make interfaces look, move, read and work well for everyone, including accessibility and copy.
order: 8
section: Skills
---

# Design

`design` covers how interfaces look, move, read and work for everyone: the design system, colour, typography, layout, motion, gestures, phones, accessibility and every visible word. Accessibility and copy apply to every UI change.

Use it to get consistent components and themes, readable text on small screens and at zoom, controls that work by keyboard and screen reader, and labels, toasts and errors that say the same clear thing everywhere.

## When your agent uses it

Your agent loads `design` by itself when it creates or edits anything users see: a component, colour, type, spacing, animation, label or error. Accessibility and copy are checked on every UI change.

To ask for it directly, name it in your prompt:

```text
/design add a confirmation dialog for deleting a project
```

## What's inside

| Part | Use it for |
| --- | --- |
| [design-system](#design-system) | Styling approach, tokens, variants, overlays and toasts |
| [colour](#colour) | Colour ramps, semantic colours, dark mode and contrast |
| [typography](#typography) | Type scale, fonts, wrapping, numbers and input sizes |
| [layout](#layout) | Grouping, spacing, responsive structure, overflow and RTL |
| [layout-shift](#layout-shift) | Content, images, fonts and labels that jump |
| [motion](#motion) | When to animate, durations, easing, interruption and smoothness |
| [gestures](#gestures) | Dragging, swiping, sheets and hold to confirm |
| [mobile](#mobile) | Touch, screen height, safe areas, the keyboard and the browser bar |
| [accessibility](#accessibility) | Keyboard, focus, names, announcements, charts and zoom |
| [ux-copy](#ux-copy) | Labels, titles, toasts, errors, empty states and confirmations |

### design-system

Sets one styling approach, role-named design tokens, component variants and a fixed layering order for overlays.

**Ask for**

```text
Add a warning badge component for the projects list
```

```text
Place a tooltip inside a dialog without it hiding behind the dialog
```

**What you get**

The component uses role-named tokens such as `--color-surface` and `--color-accent` instead of hex values, and one component takes a `variant` prop rather than a new component per look. The z-index scale is fixed: dialogs 50, popovers and menus 60, tooltips 70, toasts 80. Every status colour is paired with a word or icon. A success toast lasts 5 seconds; error and Undo toasts stay until dismissed. Any toast can be swiped away or closed with its button.

### colour

Builds one neutral ramp, one accent and status colours with light and dark modes, and makes components reference colours by role.

**Ask for**

```text
Add dark mode to the app
```

```text
Check the contrast of the primary button in both themes
```

**What you get**

Two tiers of colour: primitives such as `--blue-600` that components never use, and semantic tokens such as `--color-accent` that they do. Dark mode gets its own tuned ramp rather than an inverted filter. Contrast is measured on the rendered pair in both themes before any value is reported. The accent marks interactive and selected things only, and status colours stay distinct from it.

### typography

Sets a small type scale named by role, loads only the font files in use, and handles wrapping, truncation and numbers.

**Ask for**

```text
Set up the font and type scale for the app
```

```text
Make the budget totals line up in the projects table
```

**What you get**

Sizes are named by role, such as `text-body` rather than `text-sm`, in `rem` with unitless line-height. Only the weights and styles the design uses are loaded. Numbers that change use `tabular-nums`, so columns stay steady. Long text wraps instead of overflowing, every truncated value keeps a way to read the full text, file names are cut in the middle so their endings stay visible, and inputs are at least 16 px so iOS does not zoom.

### layout

Groups and spaces content, sets the order of elements and keeps pages working on small screens, with long text, zoom and right-to-left languages.

**Ask for**

```text
Fix the spacing on the project settings page
```

```text
Make the members table work at 320 px wide
```

**What you get**

Space groups related items before lines are added, and the visual order matches the order in the HTML. Reusable components adapt to their container with container queries. Controls look interactive, and status or metadata never copies a control's shape. The layout is checked at 320 px width and 200 % zoom, and text boxes grow instead of clipping.

### layout-shift

Stops content jumping when fonts, images, data or banners arrive late, or when a label or number changes size.

**Ask for**

```text
The projects page jumps around while it loads. Fix it
```

```text
Make the Save button keep its width while it says "Saving…"
```

**What you get**

Everything that arrives late has its final size reserved: images carry their dimensions, skeletons match the content they stand in for, and the web font's fallback has matching metrics. Buttons stay as wide as their longest label, changing numbers use fixed-width digits, and opening a dialog doesn't move the page. The cause is fixed, so jumps are never hidden behind a fade or a delay.

### motion

Adds animation only where it explains a change, with short durations, and makes sure it can be interrupted.

**Ask for**

```text
Add an animation when the side panel opens
```

```text
The app feels slow and over-animated. Remove the motion it doesn't need
```

```text
The drawer animation stutters when the page is loading
```

**What you get**

The agent first decides whether to animate at all. Keyboard shortcuts, the command menu and moving between pages in the app don't animate. Menus take 150 to 250 ms, tooltips 125 to 200 ms and most dialogs about 250 ms, with faster exits that leave the way they came. Buttons shrink slightly when pressed, and popups grow from the element that opened them. Close something while it is still opening and it turns round from where it is. With reduced motion turned on, movement becomes a plain fade.

### gestures

Makes anything you drag, swipe, flick or hold follow the finger and carry its speed when you let go.

**Ask for**

```text
Let people swipe the filter sheet down to close it
```

```text
The drawer jumps when I let go of it. Fix it
```

**What you get**

The element follows the finger exactly, resists at its edges and can be caught while it is still moving. A quick flick closes it as well as a long drag, and it leaves in the direction it came from. Drawers and sorting use an established library rather than hand-written code. Every gesture also has a button or key that does the same thing.

### mobile

Makes a web app feel right on a phone: taps, screen height, the notch, the keyboard and the browser bar.

**Ask for**

```text
The app works on desktop but feels wrong on my phone. Fix it
```

```text
Set up the viewport and touch styles for a new app
```

**What you get**

Hover styles don't stick after a tap, buttons respond as the finger lands, and fields don't zoom the page. Full-height screens follow the browser bar, fixed bars clear the notch and home bar, and the browser bar matches the theme. Pinch to zoom always stays on. These problems don't show up in a desktop browser's phone view, so the agent tells you which fixes need checking on a real phone.

### accessibility

Makes every control reachable by keyboard and screen reader, with clear names, visible focus, announced errors and charts that include their data as a table.

**Ask for**

```text
Check the new dialog for keyboard and screen reader use
```

```text
Add a chart of monthly spending to the dashboard
```

**What you get**

Every control has an accessible name and a visible focus style. Errors are announced with `role="alert"` and status updates with `role="status"`. When an overlay closes, focus returns to the button that opened it. Touch targets reach at least 44 × 44 px. A chart carries a one-sentence summary, a visually hidden table of every value and a visible "Show as table" toggle. The page works at 200 % text and 320 px wide.

### ux-copy

Writes every visible word, from labels and titles to toasts, errors, empty states and confirmations, in the product's voice and sentence case.

**Ask for**

```text
Write the empty state for the projects list
```

```text
Our error messages are inconsistent. Rewrite them
```

**What you get**

Sentence-case headings and labels, with actions named as verb and object such as "Delete project". A confirmation title is a question naming the target, such as "Delete Website?", and the success toast is a past-tense fact with a full stop: "Project deleted." Errors use the API's own message and say what to do next. Text from the URL is never shown on the page; a message parameter selects a fixed message by key instead.

## Related

- [Frontend](frontend.md) for data, forms, lists and routing.
- [Testing](testing.md) for tests of roles, states and accessibility.
- [Production](production.md) for serving the built frontend.
- [`/ui-verify`](../commands/ui-verify.md) to check a UI change on phone and desktop, with worst-case data and on a slow connection.
- The full rules your agent follows: [`skills/design`](../../skills/design/SKILL.md).
