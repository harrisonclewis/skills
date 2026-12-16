---
name: design
description: "Use when touching anything users see: a component, colour, type, spacing, animation, label or error. Covers the design system, colour, type, layout, motion, gestures, mobile, accessibility and copy."
---

# Design

How interfaces look, move, read and work for everyone. Accessibility and copy apply to every UI change. Each reference below is one job: read every one the task touches, in full, before the first edit. `.ai/rules/` names them as `design/<reference>`.

## References

| Reference | Read when |
| --- | --- |
| [design-system](references/design-system.md) | Adding or styling a component |
| [colour](references/colour.md) | Adding a colour, extending a palette or checking contrast |
| [typography](references/typography.md) | Setting a type scale, sizing text, truncating a value or loading a font |
| [layout](references/layout.md) | Laying out a page or fixing spacing, overflow or direction |
| [layout-shift](references/layout-shift.md) | Content, images, fonts or banners load late, a label or number changes size, or something jumps |
| [motion](references/motion.md) | Adding or reviewing any animation or transition |
| [gestures](references/gestures.md) | Building anything dragged, swiped, flicked or held |
| [mobile](references/mobile.md) | Building for phones: touch, viewport height, safe areas, inputs, browser bar |
| [accessibility](references/accessibility.md) | Adding a control, focus, form field, image, chart, table or tooltip; applies to every UI change |
| [ux-copy](references/ux-copy.md) | Writing a label, title, toast, error, empty state, placeholder or confirmation |

## Always

- Reuse or extend an existing component; role-named tokens only, never raw colours, never colour alone.
- Keyboard and screen-reader usable: names, focus, live regions, hit areas.
- Every visible word is sentence case, specific and in the product's voice; never render text taken from the URL.
- Animate only with a reason, never on a keyboard action, and respect reduced motion.
- Nothing moves unless the user moved it: reserve the final size of anything that arrives late.
- Never report a contrast value you didn't measure, or a phone or visual check you didn't do.
