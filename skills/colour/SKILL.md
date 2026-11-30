---
name: colour
description: Colour ramps, semantic tokens, dark mode, contrast measurement and gamut. Use when adding a colour, building or extending a palette, or checking contrast.
---

# Colour

Colour is a small system of ramps, not a bag of values picked per screen. Build the ramps once, give every step a job, and let components reference roles only. Whether a pair is required to pass is `accessibility`; keeping meaning off colour alone is `design-system`; the surfaces that consume colour are `design-system`.

## When to use

- Adding or changing a colour, a ramp or a semantic token.
- Building dark mode or a high-contrast variant.
- Measuring contrast, or checking a gradient or wide-gamut value.

## Reference files

| Read | When |
| --- | --- |
| [references/color.md](references/color.md) | Colour ramps, semantic tokens, dark mode, contrast measurement |

## 1. Colour

- **One neutral ramp, one accent, only the status ramps in use**; components use semantic tokens only, never primitives; dark mode is its own tuned ramp; contrast is measured on the rendered pair. Details in [references/color.md](references/color.md).
- **Two tiers:** primitives named by hue and step (`--blue-600`) never appear in a component; semantic tokens named by role (`--color-accent`, `--color-surface`) are the only tier components reference.
- **One purpose per hue:** the accent means interactive and selected; status colours are only for that status; keep status hues at least `15°` from the accent.
- **Filled colour marks exactly one primary action per view**, on the background, not the label.
- **Never report a contrast value you did not measure.**

## Pre-merge checklist

- [ ] Colour rules hold: semantic tokens only, no raw values where a token exists, one purpose per hue.
- [ ] Dark mode is its own tuned ramp with one switching mechanism.
- [ ] Contrast measured on the rendered pair, in both themes, with alpha composited.
- [ ] Every **Before you finish** detection in [references/color.md](references/color.md) checked against the diff.
