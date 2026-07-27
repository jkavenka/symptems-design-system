# Changelog

All notable changes to `@symptems/design-tokens`. Follows semver.

## [0.3.0] — tag colours + Figma library sync

Adds the new **tag** colour set and syncs the rest of the current Figma library.
Contains **breaking renames** — see *Migration* below. (Breaking = minor bump per
pre-1.0 semver.)

### Added — non-breaking
- **Tag surfaces (20):** `surface/tag/<colour>-{light,medium}` for `blue`, `dark`,
  `flamingo`, `green`, `grey`, `lavender`, `linen`, `ocean`, `orange`, `red`.
  CSS: `--surface-tag-blue-light` … `--surface-tag-red-medium`. Each aliases an
  existing primitive (no new raw colours baked into components).
- **New primitive family `palette/flamingo`:** `50 #ffeffb`, `100 #ffd8f6`,
  `500 #d36a88` (backs the flamingo tag + icon).
- **`states/orange` light steps:** added `50 #fff0e3`, `100 #ffdebd`,
  `200 #ffb87a`, `300 #ff8c49` (previously only `400/500`).
- **`icon/palette` expanded:** new `blue-default`, `flamingo-default`,
  `lavender-default`, `linen-default`, `linen-strong`, `ocean-default`.
- **`icon/disabled`** → `{base.grey.300}` (`--icon-disabled`).

### Changed — value retunes (same names, colour shifts only)
Verify anything pinned to these primitives; the tag light/medium tints depend on them.
- `palette/blue/100` `#cfdbfe → #d8e2fe`
- `palette/lavender/50` `#f9f6ff → #f5f0ff`
- `palette/ocean/100` `#bfe4eb → #cbecf2`
- `states/green/50` `#f0fdf4 → #ebfcf0`
- `states/green/100` `#c9ecd4 → #d3f5dd`

### Migration — BREAKING (rename only; values unchanged)
Search-and-replace in consuming code. Old token → new token:

| Old | New |
| --- | --- |
| `palette/overlay-alert-light` | `surface/overlay/alert-light` |
| `palette/overlay-indigo-light` | `surface/overlay/indigo-light` |
| `palette/overlay-success-light` | `surface/overlay/success-light` |
| `palette/overlay-orange-light` | `surface/overlay/orange-light` |
| `palette/overlay-orange-faint` | `surface/overlay/orange-faint` |
| `icon/palette/indigo` | `icon/palette/indigo-default` |
| `icon/palette/orange` | `icon/palette/orange-default` |

CSS custom-property equivalents:

| Old CSS var | New CSS var |
| --- | --- |
| `--palette-overlay-alert-light` | `--surface-overlay-alert-light` |
| `--palette-overlay-indigo-light` | `--surface-overlay-indigo-light` |
| `--palette-overlay-success-light` | `--surface-overlay-success-light` |
| `--palette-overlay-orange-light` | `--surface-overlay-orange-light` |
| `--palette-overlay-orange-faint` | `--surface-overlay-orange-faint` |
| `--icon-palette-indigo` | `--icon-palette-indigo-default` |
| `--icon-palette-orange` | `--icon-palette-orange-default` |

The whole `palette/*` semantic group is gone (its only members were the overlays,
now under `surface/overlay/*`). Naive theme keys and `build/json/tokens.json`
paths follow the same rename.

### Not changed
- Radii (`corner/*`) — Figma serialises them differently now, but values are
  identical, so `dimension.tokens.json` is untouched.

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
