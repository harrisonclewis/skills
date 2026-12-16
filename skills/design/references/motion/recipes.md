# Motion recipes

Start from the recipe and adapt it to the project's tokens. Curves are the tokens in [motion.md](motion.md). The state attributes (`data-starting-style`, `data-ending-style`, `data-instant`) are Base UI's; use the equivalents your component foundation publishes. Every recipe also needs the reduced-motion rule from [motion.md](motion.md#9-reduced-motion-and-hover).

## Button press

```css
.button { transition: transform 160ms var(--ease-out); }
.button:not(:disabled):active { transform: scale(0.97); }
```

The label and icon scale with it, which is what makes it feel pressed.

## Menu, dropdown, select, popover

```css
.popover {
  transform-origin: var(--transform-origin);
  transition: opacity 200ms var(--ease-out), transform 200ms var(--ease-out);
}
.popover[data-starting-style],
.popover[data-ending-style] { opacity: 0; transform: scale(0.95); }
.popover[data-ending-style] { transition-duration: 150ms; pointer-events: none; }
```

Its items are already there when it opens; never stagger them.

## Tooltip

```css
.tooltip {
  transform-origin: var(--transform-origin);
  transition: opacity 125ms var(--ease-out), transform 125ms var(--ease-out);
}
.tooltip[data-starting-style],
.tooltip[data-ending-style] { opacity: 0; transform: scale(0.97); }
.tooltip[data-instant] { transition-duration: 0ms; }
```

**The first tooltip waits; its neighbours don't.** A delay stops accidental tooltips, and once one is open, moving to the next shows it at once with no delay and no animation.

## Dialog

```css
.dialog { transition: opacity 250ms var(--ease-out), transform 250ms var(--ease-out); }
.dialog[data-starting-style],
.dialog[data-ending-style] { opacity: 0; transform: scale(0.96); }
.backdrop { transition: opacity 250ms var(--ease-out); }
.dialog[data-ending-style],
.backdrop[data-ending-style] { opacity: 0; transition-duration: 200ms; pointer-events: none; }
.backdrop[data-starting-style] { opacity: 0; }
```

The origin stays `center`: a dialog isn't anchored to its trigger. Dialog and backdrop move as one.

## Drawer and sheet

```css
.drawer { transition: transform 500ms var(--ease-drawer); }
.drawer[data-starting-style],
.drawer[data-ending-style] { transform: translateY(100%); }
.drawer[data-swiping] { transition: none; } /* no transition while a finger holds it */
```

500 ms suits a full-width sheet attached to the screen edge, because the curve does most of its travel at the start. A small floating drawer takes about 200 ms with `--ease-out`. A drawer the user can drag also follows `design/gestures`.

## Toast

```css
.toast {
  transition: opacity 400ms ease, transform 400ms ease;
  @starting-style { opacity: 0; transform: translateY(100%); }
}
```

Always a transition: toasts arrive while others are still moving, and a keyframe makes the stack jump. It leaves by the edge it came from. Timers, dismissal and stacking are `design/design-system`.

## Accordion

```css
.content { overflow: hidden; transition: height 200ms var(--ease-out), opacity 200ms var(--ease-out); }
```

Animate to a measured height, not `auto`. It costs a layout on every frame, so keep it short.

## Hold to confirm

```css
.fill { clip-path: inset(0 100% 0 0); transition: clip-path 200ms var(--ease-out); }
.button:active .fill { clip-path: inset(0 0 0 0); transition: clip-path 2s linear; }
```

The fill shows time passing, so it is linear; letting go snaps back. It never replaces the confirmation rules in `frontend/ui-forms`, and the keyboard and screen readers need another way to confirm.

## Tab highlight

Only for tabs people switch occasionally; tabs used all day change at once. To keep the text colour in step with the moving background, stack a copy of the list styled as active (`aria-hidden`, not focusable) and clip it to the current tab:

```css
.tabs-active-copy { clip-path: inset(0 60% 0 20%); transition: clip-path 200ms var(--ease-in-out); }
```

Set the inset from the active tab's measured position. The content below changes instantly.

## Icon swap

For an occasional state change (copy to copied, play to pause). Keep both icons mounted in one grid cell so the size never changes, and crossfade over 200 ms with `scale(0.9)` and 2 px of blur on the hidden one. Row icons shown on hover and tab icons change instantly.

## A crossfade that shows two objects

When both states stay visible however you tune the timing, soften the middle:

```css
.content { transition: filter 200ms ease, opacity 200ms ease; }
.content[data-swapping] { filter: blur(2px); opacity: 0.7; }
```

## Reveal on scroll

Marketing pages only, once per visit, for one or two moments.

```css
.reveal { clip-path: inset(0 0 100% 0); transition: clip-path 600ms var(--ease-in-out); }
.reveal[data-visible] { clip-path: inset(0 0 0 0); }
```

Content must be visible without script and under reduced motion, so add the hidden state from script.

## Before you finish

| Pattern | Fix |
| --- | --- |
| Every tooltip in a toolbar waits its full delay | Skip delay and animation once one is open |
| Menu items that fade in one after another | Show them with the menu |
| A keyframe on a toast | A transition with `@starting-style` |
| A dialog whose backdrop fades at a different speed | One duration for both |
| A transition still active while a drawer is being dragged | `transition: none` during the drag |
| A duplicated tab list that screen readers or Tab can reach | `aria-hidden` and not focusable |
| Scroll reveals that leave content hidden without script | Add the hidden state from script |
