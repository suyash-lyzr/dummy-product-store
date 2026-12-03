# Styleguide

## Current UI direction

Last updated: 2026-12-03

### Summary

“Tactile Market” is a warm, editorial DTC storefront: calm enough to browse, distinctive enough to feel curated. Avoid glossy tech gradients, excessive badges, and cramped marketplace density.

### Palette

- Preset: Warm Sand, tuned with espresso ink and persimmon accent
- Background: `#FAF8F5`; surface: `#F0EBE3`; foreground: `#211F1B`
- Primary: `#211F1B`; accent: `#D9623B`; muted: `#7C7469`; rule: `#D8CFC1`
- Dark mode (“Ember Night”): warm charcoal background, bone foreground, copper-orange accent, and low-contrast umber rules. Product imagery is gently dimmed and desaturated rather than inverted.

### Typography

- Preset: Outfit + Figtree
- Display: Outfit 500–600, tight tracking, 0.95–1.05 line height
- Body: Figtree 400–600, 1.5 line height
- Use oversized display type for campaign moments; small uppercase labels for utility.

### Layout

- Archetype: hero-grid
- Full-bleed asymmetric campaign hero aligned to a 12-column grid, followed by a 4-column catalog.
- Generous 24–32px gutters; collapse to two columns on tablet and one/two columns on mobile.

### Components

- Radius: 18px cards, pill controls
- Borders: 1px warm hairlines
- Shadows: shallow, warm, only on hover and floating UI
- Buttons: espresso fill or outlined neutral; 46px minimum height
- Product cards: image-forward, quiet metadata, useful hover reveal

### Motion

- Restrained 180ms ease-out transitions and a single soft hero reveal.
- Avoid spring motion, parallax, or constant animation.

### Implementation notes

- Use semantic CSS variables for every color and shadow.
- Respect the saved theme first and the operating-system preference on first visit; avoid a flash of the wrong theme.
- Preserve this styleguide unless the user explicitly changes direction.
