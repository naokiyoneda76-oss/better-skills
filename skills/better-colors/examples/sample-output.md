# Sample output — better-colors

What this skill produces: a color ramp where every step has a named job,
semantic tokens that point at primitives, and contrast values that were
measured, not estimated.

The ramp below was generated for this sample (one blue hue, 11 steps).
OKLCH values and WCAG contrast ratios were computed from the hex values with
a script (sRGB → linear → OKLCH; WCAG 2.2 relative-luminance formula) on
2026-12-24. They are calculation results, not measurements of a rendered
screen.

## The ramp

| Step | Hex | OKLCH | vs White | vs Step 50 |
|------|-----|-------|----------|------------|
| 50 | #F2F7FD | oklch(0.974 0.010 252.8) | 1.08:1 | 1.00:1 |
| 100 | #E3EDFA | oklch(0.942 0.021 254.9) | 1.18:1 | 1.10:1 |
| 200 | #C0D8F5 | oklch(0.874 0.048 253.2) | 1.46:1 | 1.36:1 |
| 300 | #94BDEF | oklch(0.787 0.084 253.7) | 1.95:1 | 1.81:1 |
| 400 | #619CE6 | oklch(0.684 0.126 254.8) | 2.84:1 | 2.63:1 |
| 500 | #3B7EDD | oklch(0.598 0.160 257.6) | 4.03:1 | 3.74:1 |
| 600 | #2563C4 | oklch(0.516 0.165 259.4) | 5.74:1 | 5.33:1 |
| 700 | #1F4FA3 | oklch(0.445 0.146 260.7) | 7.76:1 | 7.21:1 |
| 800 | #1E4285 | oklch(0.393 0.120 261.5) | 9.66:1 | 8.97:1 |
| 900 | #1E3A6E | oklch(0.357 0.096 261.5) | 11.14:1 | 10.34:1 |
| 950 | #14264A | oklch(0.275 0.071 262.6) | 14.94:1 | 13.87:1 |

## Every step has a job

| Step | Role |
|------|------|
| 50 | Page background |
| 100 | Component background (subtle) |
| 200 | Border on light surfaces |
| 300 | Border, strong |
| 400 | Decorative only — fails text contrast on white (2.84:1) |
| 500 | Large text / UI components only on white (4.03:1; below 4.5:1 for body text) |
| 600 | Body text on white (5.74:1); solid fill with white text (5.74:1) |
| 700 | Body text, stronger emphasis (7.76:1) |
| 800–900 | Headings and text on step-50 backgrounds (900 on 50 = 10.34:1) |
| 950 | Highest-emphasis text |

## Two tiers of names

```css
/* Primitives: name a value. Never applied in a component. */
--blue-600: #2563C4;

/* Semantics: name a job. The only tier components reference. */
--color-action-primary: var(--blue-600);
--color-text-link: var(--blue-600);
--color-surface-page: var(--blue-50);
```

That seam is what lets a theme repoint colors without touching components.

---

Sample prepared for this redistribution package (2026-12-24), following the
sample specification recorded when this skill was selected for free release.
The skill itself is by Jakub Krehel — see `../LICENSE` and `../README.md`.
