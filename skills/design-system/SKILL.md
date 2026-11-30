---
name: design-system
description: One styling approach and token set, state styling, component foundation and variants, the never-colour-alone rule, z-index and overlays, toasts, surfaces and persisted UI preferences. Use when adding or styling a component.
---

# Design system

A restrained, neutral look: one neutral scale, one accent, light and dark modes following the system setting, one or two fonts, one icon set. Whatever the stack uses for styling (utility classes, CSS modules, scoped styles, CSS-in-JS) and for behaviour (a headless kit, a copied-in component registry, hand-built parts), the rules below are the same. Pick one of each per project, record it in the project docs, and follow it everywhere.

Typography is `typography`; colour ramps and contrast are `colour`; spacing, order and responsive structure are `layout`; animation is `motion`; where a page or component file lives is `structure`.

## When to use

- Adding or styling a component, or choosing a variant.
- Setting or changing design tokens, spacing, radii, shadows or z-index.
- Building an overlay, toast or persisted UI preference.
- Reviewing frontend code for styling consistency.

## Reference files

| Read | When |
| --- | --- |
| [references/design-system.md](references/design-system.md) | Styling approach, tokens, components, state, overlays, toasts and preferences |
| [references/surfaces.md](references/surfaces.md) | Radii, shadows and borders, image outlines, hover on touch, overlay scroll, icons |

## 1. Styling approach and tokens

- **One styling approach for the whole app**, whatever it is (utility classes, CSS modules, scoped styles…). Never two side by side.
- **Design tokens named by role** (`background`, `surface`, `foreground`, `accent`, `danger`…) for colour, spacing, radii, type and motion. NEVER raw hex, one-off sizes or arbitrary font sizes in a component. No dynamic style names the build can't see.
- **Global CSS stays small:** tokens, the font, element defaults (box sizing, the focus ring) and nothing else.

## 2. Caller props and state styling

- **A caller's class or style prop is for placement and spacing only**; never to override a component's own look.
- **State is styled from what the element exposes** (`:hover`, `:focus-visible`, `:disabled`, ARIA attributes, the kit's data attributes), never from class names computed in script. Focus rings on `:focus-visible` only.

## 3. Components and variants

- **Alternatives are a `variant` prop**, never `tone`, never one component per look. A wrapper that only binds data (`ErrorNotice` = an action's error → `Notice variant="error"`, re-keyed per failure) is allowed.
- **One component foundation for behaviour** (focus, keyboard, overlays, ARIA); never a second component kit beside it. Pages use the project's own components (wrappers, or copied-in source the project owns), never a third-party UI package directly.
- **Reuse before adding:** extend an existing component rather than writing new markup.

## 4. Never colour alone

- **NEVER colour alone:** every status/level colour comes with a word or icon.

## 5. Z-index and overlays

- **A fixed z-index scale:** dialogs 50, popovers/menus 60, tooltips 70, toasts 80.
- Overlays portal into `<body>`, so stacking is by z-index alone; a dialog over a dialog uses the kit's nested dialog support. Overlays lock page scroll and return focus to the opener; the details are in the reference.

## 6. Surfaces

- **Surfaces:** concentric radii (outer = inner + padding); shadows for elevation, borders for structure; hover styles only under `@media (hover: hover)`; `overscroll-behavior: contain` on scrolling overlays; icons in `currentColor`. Details in [references/surfaces.md](references/surfaces.md).

## 7. Persisted UI preferences

- **Persisted UI preferences** (a hidden sidebar) are read from storage during render so the first paint is right; never flipped by an effect after mount (it flashes).

## Pre-merge checklist

- [ ] Styling follows the project's one approach, tokens only (no raw values), no interpolated class names, no colour-only meaning, z-index from the scale.
- [ ] Surfaces follow concentric radii, shadow/border roles, hover under `@media (hover: hover)` and contained overlay scroll.
- [ ] Overlays lock scroll, return focus and use the kit's nested dialog support.
- [ ] Toasts follow the reference: 5 s successes, errors and action toasts until dismissed.
- [ ] Persisted preferences are read during render, not in an effect.
