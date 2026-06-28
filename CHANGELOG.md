# Changelog

All notable changes to `@symptems/design-tokens`. Follows semver.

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
