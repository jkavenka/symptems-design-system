# Changelog

All notable changes to `@symptems/design-tokens`. Follows semver.

## [0.2.0] — sync to updated Figma library

Regenerated as-is from the current Figma library (no fixes added by hand). This
revision includes several of the cleanups the audit recommended. **Breaking**
(renames/removals) — minor bump per pre-1.0 semver.

- **Neutrals consolidated to one ramp:** cool `base/neutral-*` removed; neutrals
  now resolve to `base/grey-*` (pure grey). `grey-300` retuned `#d4d4d4`→`#c9c9c9`.
- **`palette/indigo-*` renamed `palette/blue-*`** (+ ramp retuned). *(breaking)*
- **Overlay tokens normalized** to `overlay-<x>-light` order; `red-overlay-light`
  → `overlay-alert-light`. *(breaking)*
- **Legacy primitives removed:** `dark`, `primary-light`, `primary-dark`. *(breaking)*
- **Nested naming:** `action/primary-rest` → `action/primary/rest`;
  `corner-xs` → `corner/corner-xs`; `border/light-hover` → `border/default-hover`.
  *(breaking)*
- Brand `100/200/300` renamed to `-light` variants; `brand-50` retuned.
- `states/green`, `palette/ocean`, `lavender-500`, `linen-50` ramps retuned.

Still preserved (not yet fixed): `text/tertiary` now `grey-300` (~1.6:1, still
fails AA); consultation/warning share orange; line-height 120%.

## [0.1.0] — baseline

- Initial token set, generated **as-is from the Figma library** (reference
  primitives + semantic aliases + radii + typography).
- Naive UI theme, CSS variables, and flat JSON exports.

Known issues preserved from the source (see `../design-system-audit.md`),
slated for upcoming versioned fixes:

- `text/tertiary` & `border/default` (`#9ea8a7`) fail WCAG AA (2.44:1). *(patch)*
- `action/consultation-*` shares orange with `warning`; white text on orange
  fails AA. *(needs design decision)*
- Cool vs. warm neutral direction unresolved (a "warm" branch exists in the test
  file). *(patch/minor)*
- Naming cleanups: radius `corner-s/sm/m`, overlay word-order, `indigo`→`blue`,
  duplicate `palette/grey` vs `base/neutral`. *(major — breaking)*
- Line-height 120% on body/caption (tight). *(patch)*
