# Motion performance

Make each frame finish in time: 16.7 ms at 60 Hz, about 8 ms at 120 Hz. A fast laptop hides most of these problems, so a mid-range phone is the bar. Name the cause before changing code; "added `will-change`, seems smoother" is not a diagnosis.

## What each property costs

| Work per frame | Properties |
| --- | --- |
| Composite only (cheapest) | `transform`, `opacity` |
| Paint | `box-shadow`, `border-radius`, `color`, `background-color` |
| Layout, then paint (most expensive) | `width`, `height`, `padding`, `margin`, `top`, `left`, `border-width` |

Move down a tier where the result looks the same: `translate()` for `top` or `margin`, `scale()` for a size change. For a shadow, fade a pseudo-element that carries the larger shadow instead of animating `box-shadow`. A short colour or shadow change on one small element is fine.

## Where it runs

- **CSS transitions, CSS animations and the Web Animations API can run off the main thread** for `transform` and `opacity`, so they stay smooth while the page works. **A `requestAnimationFrame` loop can't.**
- **Motion that plays during navigation, loading or hydration goes in CSS.** A tab indicator driven by a shared-layout animation drops frames exactly when the next page loads.
- **Motion (the library):** `x`, `y`, `scale` and `rotate` are accelerated from 14.2. Before that, upgrade or animate the full `transform` string. Layout animations, `onUpdate` and values driven by a motion value stay on the main thread in every version.

## Find the cause

Work down the list; it is ordered by how often each one is to blame.

1. **An expensive property**, including those swept in by `transition: all`.
2. **A busy main thread** at that moment: navigation, fetching, a long task.
3. **A render on every frame:** state set inside `requestAnimationFrame`, `pointermove` or `scroll`. Write to the element's `style.transform` through a ref, or use a motion value.
4. **An inherited CSS variable** changed every frame on a parent, which restyles every descendant; it gets worse as content grows. Set `transform` on the moving element.
5. **Animated blur over 20 px**, slowest in Safari; 2–5 px is enough for a crossfade.
6. **A 1 px shift as motion starts or ends:** now add `will-change: transform` to that element, never to `*` or a large container. Each layer costs memory and becomes the containing block for fixed descendants.

Confirm with a performance recording, on a real phone where you can, and say which findings you read from code and which you measured.

## Before you finish

| Pattern | Fix |
| --- | --- |
| `width`, `height`, `top`, `left`, `margin` or `padding` in a transition | `transform`; a measured height for accordions |
| `setState` inside a frame, pointer or scroll handler | A ref's `style.transform`, or a motion value |
| `style.setProperty('--…')` on a parent on every move | `transform` on the moving element |
| A shared-layout animation that plays during navigation | CSS on `transform`, or no animation |
| `blur()` over 20 px in an animation | 2–5 px |
| `will-change: all`, or on something that never animates | Name the property, or delete it |
| "Smooth" judged on a laptop or the dev server | A production build on a mid-range phone |
