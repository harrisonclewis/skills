# Gestures

Read when building or fixing anything the user drags, swipes, flicks, holds or dismisses by hand: a sheet, a swipeable toast or card, a sortable list, a carousel, a slider.

While the finger is down, the element is the finger. When it lifts, physics finishes the move. Nearly every gesture that feels wrong mixes up those two phases. Curves, durations and reduced motion are `design/motion`; touch behaviour of the page itself is `design/mobile`; the button alternative every gesture needs is `design/accessibility`.

## When to use

- Building a drawer or sheet that can be dragged, a swipe to dismiss, a reorder, a carousel or a hold to confirm.
- A drag that lags, trails the finger, jumps on release or can't be caught while moving.
- Choosing a spring, a dismissal threshold or snap points.

## 1. Use a library for the hard ones

- **Take drawers, sheets and drag-to-reorder from the project's component foundation or an established library.** Swipe dismissal, snap points, focus trapping, Escape and nested scrolling are weeks of edge cases. Keep a library the project already uses. Build by hand only what none covers.
- The rules below are how you configure it, style it and judge it.

## 2. While the finger is down

- **Track 1:1.** Position equals the pointer's movement: no easing, no duration, no spring. Turn the element's transition off for the drag.
- **Keep the grab point.** Measure from where they took hold; never snap the element's centre or edge to the finger.
- **Wait for about 10 px of movement before choosing a direction**, then commit. A tap inside a draggable element must stay a tap, and interactive children opt out of starting a drag.
- **Capture the pointer once the drag starts** (`setPointerCapture`), so it continues outside the element, and end the drag on `pointercancel` as well as `pointerup`.
- **Ignore extra fingers** after the drag begins, or the element jumps to the second one.
- **Write `transform` on the dragged element itself**, never state per move and never a CSS variable on a parent (`design/motion`).
- **Resist at the edges, don't stop dead.** Past a boundary the element follows less and less; about a fifth of the distance is a good start.
- **Derive linked values from the drag:** the backdrop's opacity is the drawer's progress, not a second animation. It stays right when the user changes direction.

## 3. When it lifts

- **Continue at the finger's speed.** Pass the release velocity to the spring; a fixed duration makes every flick land the same way. Measure it over the last few pointer moves.
- **Dismiss on distance or speed.** Past about 40–50 % of the travel, or a quick flick over a short distance. Start at a release velocity of about 500 px/s; if you only have distance over the whole gesture's time, about 0.11 px/ms. A flick back towards open cancels it.
- **Choose a snap point from where the flick is heading**, not where the finger let go:

```js
// velocity in px/s; 0.998 feels like normal scrolling, 0.99 is snappier
const project = (velocity, rate = 0.998) => ((velocity / 1000) * rate) / (1 - rate)
const target = nearestSnapPoint(position + project(velocity))
```

- **Bounce only here, and only a little** (0.1–0.3): `{ type: "spring", duration: 0.5, bounce: 0.2 }`. The same sheet closed by a button gets none, because nothing threw it.
- **Snap back quickly** when the gesture falls short. A slow return feels like an argument.
- A CSS-only drawer may finish with a transition on `--ease-drawer` instead of a spring. **Never a keyframe** on anything a hand can touch.

## 4. It can be caught at any moment

- **Grabbing a moving element stops it where it is** and hands it to the finger. Start from the position on screen, never from where the animation was heading.
- **Never lock input during the motion**, and keep the velocity when the direction changes so it doesn't hit a wall.
- Where movement is free in two directions, use one spring for each axis.

## 5. Direction

- **It leaves the way it arrived.** A toast that rose from the bottom is swiped down; a panel from the right is swiped right. That is what lets people guess the gesture.
- Horizontal gestures mirror under RTL.

## 6. Hold gestures

- **Linear while holding, fast on release:** the fill shows time passing (about 2 s), and letting go snaps back in 200 ms. The recipe is in `design/motion`.

## 7. Share the touch with the browser

- **`touch-action` names what the browser keeps.** Use the narrowest value that works:

| Surface | Value |
| --- | --- |
| Horizontal carousel or swipe | `pan-y` |
| Vertical sheet handle | `pan-x` |
| Free drag, drawing, slider in two directions | `none`, on that surface only |

- **Prefer native scroll snapping for a carousel** (`scroll-snap-type: x mandatory`): it needs no drag code and no `touch-action`.
- **A sheet that scrolls drags only when its content is at the top**; otherwise the finger scrolls.
- `user-select: none` on the handle or drag surface, so a drag doesn't select text.

## 8. Access and reduced motion

- **Every gesture has a button, menu or key that does the same thing** (`design/accessibility`): a Close button on the sheet, a dismiss button on the toast, Move up and Move down on a row.
- **Under reduced motion, tracking stays**, because the user is making the movement. Bounce, flings and parallax go; settle with a short fade or a direct move.
- Haptics only for a moment that matters (a snap, a commit), on the same frame as the visual, never as the only feedback.

## 9. Test with a finger

- **Try it on a real phone.** A trackpad and device emulation lie about touch. If you can't, say which parts are unverified.
- Catch it while it moves, reverse halfway, flick gently and hard, drag with two fingers, drag past each edge, and start the drag on a button inside it.

## Before you finish

| Pattern | Fix |
| --- | --- |
| A transition or spring active during the drag | 1:1 tracking; transition off |
| State set in `pointermove` | `transform` through a ref or motion value |
| Dismissal on distance alone | Distance or velocity |
| A release animation with a fixed duration in a scripted drag | A spring seeded with the release velocity |
| A hard stop at the boundary | Increasing resistance |
| A backdrop animated separately from its drawer | Opacity derived from drag progress |
| A keyframe on a draggable element | A spring, or a transition in CSS-only drawers |
| Bounce when a button closes it | No bounce |
| `touch-action: none` on something people scroll past | `pan-x` or `pan-y` |
| `touchmove` with `preventDefault()` | `touch-action` and `overscroll-behavior` |
| No `pointercancel` handling | End the drag there too |
| A swipe with no button alternative | Add one |

## Pre-merge checklist

- [ ] Tracking is 1:1 from the grab point, with pointer capture and extra fingers ignored.
- [ ] Release carries the velocity; dismissal works by distance or flick; edges resist.
- [ ] It can be caught and reversed at any moment, and leaves the way it arrived.
- [ ] `touch-action` is the narrowest value; page scrolling still works around it.
- [ ] A button or key does the same job; reduced motion drops bounce and flings.
- [ ] Every **Before you finish** detection checked against the diff.
- [ ] Tried on a real phone, or stated as not verified.
