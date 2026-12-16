# Choreography

How several elements move on the same event. Good choreography mostly means cutting moving parts and running the rest together; a sequence earns its place only when the order means something.

## Cast the elements

Give every element a role before writing any timing:

| Role | What it is | Motion |
| --- | --- | --- |
| Lead | The one thing to notice: the title, the new view, the item acted on | First, and travels furthest |
| Support | What follows it: subtitle, actions | Shorter and smaller |
| Decoration | Pills, accents, dividers | Fade only, or nothing |
| Static | Everything else | None |

Two leads is a hierarchy problem that motion can't fix. Say so.

## Choose how each pair relates

- **Together, by default:** same start, same timing family. Order without meaning is only delay.
- **Overlap (a stagger)** when order matters, such as reading order: the second starts while the first is still moving.
- **Sequence** only when overlap would look broken: one element passes through another, or two dense views swap in a container that changes both width and height. Start the second just before the first ends.

## Rules

- **One entrance per container.** If the panel slides in, its content is already there. Never animate a parent's entrance and stagger its children as well.
- **NEVER stagger menus, tabs, command results or rows people load many times a day.**
- **A stagger is 30–80 ms between items and under about 300 ms in total.** Stagger the first handful of a long list and let the rest arrive with the last of them. A marketing hero may use 100–150 ms steps.
- **Uneven gaps, not equal ones.** Let the delays shrink as the group goes on, and give each role its own distance; equal steps read like a metronome.
- **Content is usable as soon as it is visible.** A delay never holds back a button the user is reaching for.
- **A removed item gives up its space at once.** Take it out of the flow as it starts to fade, so its siblings close the gap during the fade, not after it (Motion: `mode="popLayout"`).
- **Swapped views crossfade in place**, the old leaving while the new arrives, without both taking up space. Scale the fade with the height change, between about 150 and 270 ms, so a small change doesn't flicker.
- **Direction follows the action:** Next enters from the trailing side, Back from the leading side, mirrored under RTL. Pass the direction to the leaving view too, or it goes the old way.
- **Everything leaves together.** No reverse stagger on close.
- **Stop the running sequence before starting another**, so a second click never stacks on the first.
- **Reduced motion collapses the group:** no delays, no movement, one fade.

```css
.stagger > * {
  animation: enter 300ms var(--ease-out) both;
  animation-delay: var(--delay, 0ms); /* 0, 50, 90, 120 ms */
}
@keyframes enter { from { opacity: 0; transform: translateY(8px); } }
@keyframes enter-fade { from { opacity: 0; } }
@media (prefers-reduced-motion: reduce) {
  .stagger > * { animation-name: enter-fade; animation-delay: 0ms; }
}
```

`both` applies the hidden state during the delay, so a later item doesn't flash before it moves.

## Before you finish

| Pattern | Fix |
| --- | --- |
| A panel that slides in and then staggers its items | One entrance: the panel |
| `delay: index * 0.1`, or the same gap for every item | 30–80 ms, shrinking, capped at about 300 ms |
| A stagger on a menu, tab or everyday list | Remove it |
| A gap that closes only after the removed item has faded | Take the item out of the flow first |
| Old and new views stacked during a swap | Take the leaving one out of the flow |
| Next and Back sliding the same way | Direction from the action |
| Items leaving one after another on close | All together |
| A delayed item with no fill mode | `both` |
