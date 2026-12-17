# Motion

Motion is functional first: it shows where a surface came from, that a state changed and that an action landed. Work through the sections in order, because the first two decide whether there is anything to build. Values here are exact: use the project's motion tokens where they exist, these where they don't, and never an invented curve.

## 1. Should it animate at all?

How often people see it decides first:

| Seen | Decision |
| --- | --- |
| 100+ times a day, or triggered by the keyboard: shortcuts, the command menu, arrow-key navigation, page changes inside the app, sidebar navigation | **No animation, opening or closing** |
| Tens of times a day: row hovers, tabs, frequent toggles | None, or barely visible: `opacity` or colour, ≤ 150 ms |
| Occasionally: dialogs, drawers, toasts, a settings menu | Standard animation |
| Rarely or once: onboarding, a success step, an empty state | Room for delight |

- **Keyboard-triggered is a disqualifier, not a judgement call.** The same menu may animate when clicked and must not when opened by its shortcut.
- **One exception for hover: a background that slides between neighbouring items** (a sidebar, a menu, a row of tabs) may follow the mouse, in 150 ms or less with `--ease-out` and no bounce. It retargets when the pointer changes direction, jumps straight there for keyboard focus, and becomes a plain fade under reduced motion. The current-page indicator is not part of this: it moves at once.
- **Data people read or act on doesn't move for style.** A chart never redraws from zero on a refresh, a number never counts up on page load, table rows never animate in when data arrives. A value that changes because of the user's action may tick from old to new.
- **Marketing pages get one entrance**, not a reveal on every section.

## 2. What is it for?

Name one purpose, or don't build it. "It looks nice" on something seen often is a reason to stop.

- **Feedback:** the interface heard the press.
- **Spatial consistency:** where something came from or went.
- **State:** a change is easier to read.
- **Preventing a jarring change:** something would otherwise teleport.
- **Explanation:** how a feature works, on marketing and onboarding only.
- **Delight:** rare moments only.

**Every animated change also leaves a static cue** (a colour, icon or label). Motion is never the only feedback.

## 3. Cheapest tool that works

| Need | Tool |
| --- | --- |
| Hover, press, colour, a state you control with a class or attribute | CSS transition |
| An entrance on mount | CSS `@starting-style`, or the kit's starting and ending state attributes |
| Fixed motion that must stay smooth while the page loads | CSS animation on `transform` or `opacity` |
| Control from script with no library | Web Animations API (`element.animate()`) |
| Springs, shared layout, exits of unmounted components, gestures | The project's motion library |

Never add a motion library for a fade.

## 4. Easing

| Situation | Curve |
| --- | --- |
| Entering or exiting | `--ease-out` |
| Moving or morphing while on screen | `--ease-in-out` |
| Hover or colour change | `ease` |
| Edge-attached drawer or sheet | `--ease-drawer` |
| Constant motion: spinner, progress, hold to confirm | `linear` |
| Anything else | `--ease-out` |

```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
}
```

- **The built-in keywords are too weak** for deliberate motion; `ease` on a hover is the exception.
- **NEVER `ease-in`.** It delays the first movement, the moment people are watching, so 200 ms of it feels slower than 200 ms of ease-out.
- **Springs and bounce:** a spring is for something the user can grab or reverse. Use no bounce by default, and a bounce of 0.1–0.3 only where a drag or flick supplied the momentum (`design/gestures`). A playful product may spend a little on a rare moment; a menu or dialog never bounces.

## 5. Duration

| Element | Enter |
| --- | --- |
| Button press | 100–160 ms |
| Tooltip, small popover | 125–200 ms |
| Menu, dropdown, select | 150–250 ms |
| Dialog | 200–500 ms, usually 250 |
| Drawer, sheet | 200 ms for a small floating one, up to 500 ms for a full-width, edge-attached one |
| Toast | 400 ms, `ease` |

- **Everything else stays under 300 ms.** A 180 ms menu feels faster than a 400 ms one.
- **An exit is faster than its entrance**: 250 ms in, about 200 ms out.
- **An exit goes back the way it came.** A panel that slid in from the right leaves to the right; a toast that rose from the bottom leaves through the bottom.
- **Slow where the user is deciding, fast where the system responds:** hold to confirm fills over 2 s and lets go in 200 ms.
- **A component's parts share one timing family.** A drawer that opens in 500 ms and resizes its content in 200 ms reads as two objects.
- Timings come from motion tokens, not a number per component.

## 6. Scale, origin and travel

- **NEVER enter from `scale(0)`**, or anything below 0.9. Start at 0.95–0.97 with `opacity: 0`; a dialog at 0.96.
- **Scale from the trigger.** An anchored popup sets `transform-origin` to the variable the positioning code publishes (such as `--transform-origin`), so the origin follows when the popup flips. A dialog centred on the screen keeps `center`.
- **Press scale 0.97 over 100–160 ms** on every pressable element, and **NEVER on a disabled button** (`:not(:disabled):active`; `:enabled` never matches a link). Where a pressed scale would distract, the component offers an opt-out.
- **Use percentages to move an element by its own size:** `translateY(100%)` hides a drawer or toast of any height.
- **Other travel is only far enough to show direction**: 8–12 px for an entrance, about 4 px for a text swap.

## 7. Interruption

People close a menu while it is still opening. The animation turns round from where it is.

- **Transitions for anything with two states; keyframes only for what can't be reversed** (a spinner, a one-time entrance). A transition retargets from the current value; a keyframe starts again from its first frame.
- **State changes on the click, not when the animation ends.** The animation shows the state, it never decides it.
- **NEVER make the user wait:** no `isAnimating` guard, no trigger disabled until the motion finishes, no queue. That hides a jump by making the app slower.
- **An overlay stops catching clicks as soon as it starts closing** (`pointer-events: none`).
- **Cancel timers and end listeners on every change**, and check the current state before unmounting.
- **A swap doesn't wait for the old view to leave**, except between two dense views (`motion/choreography.md`).

| What you see | Cause | Fix |
| --- | --- | --- |
| Jumps to fully open, then closes | A keyframe | A transition with `@starting-style` |
| Restarts from zero on each click | A changing `key`, or starting values applied again | Keep it mounted and change its state |
| Clicks do nothing until it finishes | An `isAnimating` guard | Delete the guard |
| The page stays blocked after closing | The backdrop catches clicks as it fades | `pointer-events: none` on close |
| Disappears or sticks after quick toggles | An old timeout or `animationend` | Cancel it on every change |

## 8. Properties

- **Animate `transform` and `opacity`.** `clip-path` is fine for reveals, and a small `filter: blur()` for softening a crossfade.
- **NEVER `transition: all`.** It animates whatever changes next, including layout properties and every colour on a theme switch.
- **A measured height is the one layout property worth animating**, for an accordion or a container whose content swaps. Measure an inner wrapper with a `ResizeObserver` and animate the outer element; the measuring ref never goes on the element whose height animates. Skip it where content changes on every keystroke.
- **`will-change` only after you see dropped frames or a 1 px shift**, naming the property. Detail in `motion/performance.md`.
- **Leave no transform behind:** end at `transform: none`, because a leftover one creates a containing block that breaks fixed and sticky children.

## 9. Reduced motion and hover

Both ship with the animation, not after it.

```css
@media (prefers-reduced-motion: reduce) {
  .panel { transition: opacity 200ms ease; transform: none; }
}
@media (hover: hover) and (pointer: fine) {
  .card:hover { border-color: var(--color-border-strong); }
}
```

- **Reduced means gentler, not none.** Keep opacity and colour changes that help people follow; drop movement, scale, blur, bounce and stagger delays. A brief press scale may stay.
- **Gate both CSS and script.** A global stylesheet reset doesn't reach a script-driven animation.
- If the closed state is an off-screen transform, make sure it is still hidden when the transform is dropped (`opacity: 0`, then `visibility: hidden`).

## 10. When not to play it

- **No animation on the first render of a state swap.** A toggle already on or a tab already selected paints in place; only an intentional entrance animates.
- **Nothing animates when only the tenant, the search or the page number changes.**
- **Suppress transitions during a theme switch.** Disable them, force a style flush, swap the theme, restore after the next frame; otherwise every colour smears at once.

## 11. Removing an animation

Deleting the animation alone can leave the element invisible or the page waiting. Remove with it:

- its hidden start state (`opacity: 0` in a base rule, or a library's initial values);
- anything that waited for it: `transitionend`, `onAnimationEnd`, exit callbacks, timeouts matched to a duration, focus moved in a callback;
- keyframes, variants, wrappers and imports nothing else uses.

If a jump appears once it has gone, the animation was hiding a layout shift; fix that (`design/layout-shift`).

## 12. Check how it feels

- **Replay at 10 % speed** (the devtools animation panel, or `document.getAnimations().forEach(a => (a.playbackRate = 0.1))`), then at full speed on a production build. `review-ui` lists what to look for.
- **Interrupt it** at about a third and two thirds of the way, and toggle it five times in a second.
- **Judge it as the fiftieth time today.** If you would skip it by then, cut it.
- **Say what you couldn't judge from code**, such as whether a crossfade reads as one object, instead of guessing.

## Before you finish

| Pattern | Fix |
| --- | --- |
| An animation on a shortcut, command menu, sidebar link or in-app page change | Remove it |
| A sliding hover background over 150 ms, with bounce, or sliding on keyboard focus | 150 ms, `--ease-out`, mouse only |
| `transition: all` or `transition-all` | Name the properties that change |
| `ease-in`, or a built-in `ease-out` on an entrance | `--ease-out` |
| `ease-out` on something moving between two on-screen positions | `--ease-in-out` |
| A curve or duration written in a component | The motion token |
| Over 300 ms on anything but a dialog, drawer, sheet or toast | 150–250 ms |
| An exit as long as its entrance, or leaving by another side | Faster, back the way it came |
| `scale(0)` or any entrance below 0.9 | 0.95–0.97 with `opacity: 0` |
| An anchored popup with no `transform-origin` or a centre origin | The positioning code's origin variable |
| A press scale other than 0.97, or with no `:disabled` exclusion | 0.97 on `:not(:disabled):active` |
| Bounce on anything not dragged or flicked | No bounce |
| `animation:` on `.open`, a toast or another toggled state | A transition on the same properties |
| An `isAnimating` guard, or a trigger disabled during motion | Delete it; retarget instead |
| A spinner, progress bar or hold fill with easing | `linear` |
| `height: auto` animated, or a measuring ref on the animating element | Measure an inner wrapper |
| `opacity: 0` in a base rule that only an animation reveals | Put the hidden state in the `from` keyframe with `fill-mode: both` |
| Movement with no `prefers-reduced-motion` handling | A plain fade under the preference |
| Hover motion outside `@media (hover: hover) and (pointer: fine)` | Wrap it |
| A toggle or tab that animates in on mount | Paint the current state in place |
| A leftover `transform` after the animation ends | `transform: none` |
