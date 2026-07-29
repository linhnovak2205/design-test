# Demo — Biên Studio

A fictional design-agency landing page, built to exercise the design system in
[`../design-system/`](../design-system/). Content is invented; the studio,
clients, projects, quote and contact details are not real.

Open `demo/index.html` directly, or serve the repo root:

```sh
python3 -m http.server 8000
# → http://localhost:8000/demo/index.html
```

Two files, no build step and no dependencies: `index.html` and `styles.css`,
which imports `../design-system/tokens.css`.

## Sections

1. **Hero** — page title, lede, and the capsule (the DS search-bar pattern
   repurposed as a brief-intake form), plus a client mark row.
2. **Dự án chọn lọc** — horizontal-scroll rail of listing cards with the trust
   badge, wishlist heart, and working carousel arrows.
3. **Chúng tôi làm gì** — 8-up capability grid on the category-icon-button pattern.
4. **Quy trình** — stat block beside hairline-separated numbered steps.
5. **Testimonial + CTA** — quote card next to an inverse-surface call to action.

Plus the fixed 80px top nav and the 3-column footer with bottom bar.

## Where it follows the system, and where it strains

Every color, size, radius, spacing step and shadow comes from a token — there
are no loose hex values in `styles.css`. The scarce rules are respected: Rausch
appears only on the logo, the capsule submit, and an active wishlist heart, so
the primary CTA uses the inverse-surface button instead; listing cards carry no
border and no shadow; card media is 1:1 at `--radius-cards`.

Two places worth knowing about:

- **The headline is 28px.** That is the top of the DS scale, so a hero that
  would normally run 56–72px is held at page-title size and carries its weight
  through whitespace and measure instead. An agency site may well want a real
  display step — that means adding one to the system (e.g. `--text-display`),
  not overriding it here.
- **Imagery is layered CSS gradients.** The DS is explicit that photography
  carries the experience and that abstract graphics don't belong, so the tiles
  are built as tonal stand-ins in the exact frame real photos will occupy —
  1:1, `--radius-cards`, full-bleed. Replacing a `.ph--n` class with an `<img>`
  changes nothing else in the layout.

`Airbnb Cereal VF` is not bundled, so the page renders in the fallback chain
(system geometric sans). Metrics differ slightly from the real face.
