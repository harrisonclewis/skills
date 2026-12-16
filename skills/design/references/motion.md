# Motion

Read when adding or reviewing any animation or transition.

Motion is functional first: it shows where a surface came from, that a state changed and that an action landed. Before choosing a curve, decide whether to animate at all; removing an animation is a valid fix. Anything dragged, swiped or held is `design/gestures`; overlays and their state styling are `design/design-system`; content that jumps with no animation is `design/layout-shift`; the full state and stress checks are `verify-ui`.

## When to use

- Adding, removing or reviewing an animation, transition or keyframe.
- Choosing a duration, easing, scale or travel distance.
- Coordinating several elements that move on the same event.
- Fixing an animation that stutters, jumps, restarts or blocks clicks.
- Handling `prefers-reduced-motion` or a theme switch.

## Reference files

| Read | When |
| --- | --- |
| [motion/motion.md](motion/motion.md) | Always: the gate, curves, durations, scale, interruption, reduced motion and the detections |
| [motion/recipes.md](motion/recipes.md) | Building a press, menu, tooltip, dialog, drawer, toast, accordion, hold to confirm, tab highlight or icon swap |
| [motion/choreography.md](motion/choreography.md) | Two or more elements move on the same event: a stagger, a view swap, a removed row |
| [motion/performance.md](motion/performance.md) | An animation drops frames, or it runs while the page is loading |

## 1. Motion

- **Pass the gate first:** nothing triggered by the keyboard or seen 100+ times a day animates, and every animation that stays has a named purpose. Details in [motion/motion.md](motion/motion.md).
- **Interface motion stays under 300 ms**; only dialogs, drawers, sheets and toasts may run longer. Exits are faster than entrances and leave the way they came.
- **Ease-out to enter or exit, ease-in-out to move on screen, `ease` for hover and colour, linear for constant motion.** Never ease-in. Use the strong curve tokens, not the built-in keywords.
- **Every animation can be interrupted.** It turns round from where it is; it never jumps, restarts, queues or ignores a click.
- **No bounce unless a drag or flick put momentum into the element** (`design/gestures`).
- **Animate `transform` and `opacity`, by name**; never `transition: all`.
- **Every animated change leaves a static cue**, and under `prefers-reduced-motion` movement becomes a plain fade.

## Pre-merge checklist

- [ ] Each animation passes the gate and has a named purpose; nothing animates on a keyboard action or inside-the-app page change.
- [ ] Curves and durations come from the tokens; exits are faster than entrances and use the same path.
- [ ] Anchored popups scale from their trigger; nothing enters from below `scale(0.9)`.
- [ ] Reversed halfway, every animation turns round from where it is and no click is lost.
- [ ] One entrance per container; a stagger is 30–80 ms, uneven and under about 300 ms in total.
- [ ] Reduced motion and hover gating ship with the animation.
- [ ] Every **Before you finish** detection in the files read checked against the diff.
- [ ] New animations replayed at 10 % speed, then at full speed (`verify-ui`).
