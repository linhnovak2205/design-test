# Design System — Airbnb Style Reference

A white-canvas, photograph-first visual system: monochrome neutrals, a single
coral-red accent (Rausch `#ff385c`) reserved for action, geometric sans type at
small confident sizes, and flat rounded surfaces separated by whitespace rather
than chrome.

## Files

| File | Purpose |
|------|---------|
| [`DESIGN.md`](./DESIGN.md) | Full spec — tokens, component recipes, do's & don'ts, layout, imagery. The source of truth. |
| [`tokens.css`](./tokens.css) | Plain CSS custom properties on `:root`. Framework-agnostic. |
| [`theme.css`](./theme.css) | Tailwind v4 `@theme` block generating matching utilities. |

## Usage

Plain CSS:

```css
@import "./design-system/tokens.css";

.listing-card__title {
  font-family: var(--font-airbnb-cereal-vf);
  font-size: var(--text-body);
  line-height: var(--leading-body);
  font-weight: var(--font-weight-medium);
  color: var(--color-hof);
}
```

Tailwind v4 — import after Tailwind itself:

```css
@import "tailwindcss";
@import "./design-system/theme.css";
```

```html
<h2 class="text-heading-sm font-medium text-hof tracking-heading-sm">Popular homes</h2>
```

Use only one of the two in a given app; they define the same token names and
importing both is redundant.

## The rules that matter most

- **Body text is 14px/400 in Hof (`#222222`) at 1.43 line-height.** This is the
  content backbone; almost everything else is an exception to it.
- **Rausch is an action color, never paint.** Logo, search submit, active
  wishlist heart, one primary action per surface. Never on text, headings, or
  backgrounds. No second accent hue.
- **Listing cards get no border and no shadow.** Elevation reads through value
  contrast — `#f7f7f7` canvas behind `#ffffff` cards.
- **Two radii only.** `12px` (cards) and `9999px` (search bar, pills, circular
  buttons); `8px` for inputs and ghost/inverse buttons.
- **Section headings are 22px/500 with `-0.02em` tracking.** The tight tracking
  is the geometric-sans signature at that size.
- **700 weight is reserved** for 28px page titles and 21px card-title emphasis.
  Body and metadata stay 400–600.

Full list in [`DESIGN.md` § Do's and Don'ts](./DESIGN.md#dos-and-donts).

## Notes on the token files

Both files stay faithful to `DESIGN.md`, with two deliberate additions:

- **Extra type sizes.** The spec's type-scale table covers 11 / 16 / 20 / 22 /
  28px, but its typography section lists 12, 13, 14, and 21px as well — including
  the 14px body size that carries most content. Those are exported as
  `--text-badge`, `--text-meta`, `--text-body`, and `--text-card-title`.
- **Named elevation.** `DESIGN.md` § Elevation defines overlay, dropdown, and
  tooltip shadows in prose only; they are exported as `--shadow-overlay`,
  `--shadow-dropdown`, and `--shadow-tooltip`.

One inconsistency is carried over as-is rather than silently resolved: the raw
radius ramp has `--radius-xl: 14px` while `--radius-cards` is `12px`, and the
spec's component notes describe cards as "12–14px". Prefer the semantic
`--radius-cards` for cards so the choice stays in one place.
