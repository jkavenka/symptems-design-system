# Symptems Design System (`@symptems/design-tokens`)

The single source of code-ready design tokens for Symptems. Generated **from the
Figma library** (the design source of truth) and consumed by the app — so Figma
and code never drift.

## How it works

```
Figma library (variables)         ← design source of truth
        │  export  (see "Sync" below)
        ▼
tokens/*.tokens.json              ← canonical tokens in code (W3C / DTCG)
        │  npm run build  (Style Dictionary)
        ▼
build/naive/theme-overrides.ts    → Naive UI <n-config-provider :theme-overrides>
build/css/variables.css           → CSS custom properties (anything)
build/json/tokens.json            → flat JSON (docs / other tools)
```

### Token layers (`tokens/`)
- **`reference.tokens.json`** — primitives: the `base/brand`, `base/neutral`
  ramps, `states/*`, `palette/*`, `alpha/*`. Raw values, no meaning attached.
- **`semantic.tokens.json`** — roles that *alias* primitives: `text/primary`,
  `surface/canvas`, `action/primary-rest`, `border/default`, … Components use
  these, never raw primitives.
- **`dimension.tokens.json`** — radii (`corner-*`).
- **`typography.tokens.json`** — Golos Text + Chivo Mono families, size/weight/
  line-height scale.

Names mirror the Figma variables 1:1 so the two map cleanly.

> **v0.1.0 is the Figma library exactly as-is.** Known issues from the audit
> (`../design-system-audit.md`) — e.g. `text/tertiary` failing AA, the
> consultation/warning color clash, radius naming — are intentionally preserved
> here and will land as tracked, versioned fixes. See `CHANGELOG.md`.

## Consume it (developers)

### Naive UI (primary path)
```ts
import { NConfigProvider } from 'naive-ui';
import { symptemsTheme } from '@symptems/design-tokens/naive';
```
```vue
<n-config-provider :theme-overrides="symptemsTheme"><app /></n-config-provider>
```

### Plain CSS
```css
@import '@symptems/design-tokens/css';
.panel { background: var(--surface-canvas); border: 1px solid var(--border-default); border-radius: var(--corner-sm); }
```

## Hand-off & sync (the contract)

**Source of truth = the Figma library.** Don't hand-edit `tokens/` and Figma
independently, or they drift. The flow for any change:

1. **Edit the value in Figma** (a variable in the library).
2. **Export to `tokens/`** — currently a deliberate step (one of: the designer +
   Claude pulling the variables and regenerating; a Tokens Studio sync; or a
   small Figma-API script in CI). *This is the only non-automatic step.*
3. **`npm run build`** — regenerates the Naive theme + CSS.
4. **Commit + bump version** (semver, below). The git diff is your audit trail.
5. **Devs update** the dependency (`npm update` / `git pull`), then rebuild/deploy.

### Versioning (semver)
- **patch** — a value changed (a color got darker). Safe; auto-mergeable.
- **minor** — a token added. Safe.
- **major** — a token renamed or removed. **Breaking** — needs a human (most of
  the audit's naming cleanups are major).

### Automating delivery (optional)
- Publish on tag via CI (no manual `npm publish`).
- **Renovate/Dependabot** on the app repo to auto-open update PRs; auto-merge
  patch/minor. A rebuild + review checkpoint always stays in the loop — design
  changes never ship to production unreviewed.

## Edit / build

```
npm install      # first time
npm run build    # regenerate build/ from tokens/
```

Only ever hand-edit files in `tokens/` (and prefer syncing those from Figma).
Never edit `build/` — it's generated. `preview.html` shows the system in a
browser.

## Adding another export (Tailwind, iOS, Android…)

The token core is stack-agnostic. Register a new `platform`/format in `build.mjs`;
the tokens don't change. Add targets only when a project needs them.
