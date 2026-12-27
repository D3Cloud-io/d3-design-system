# AGENTS.md

Instructions for coding agents working in this repository. Humans: start with [README.md](README.md).

## What this is

- The D3 Cloud design system: the design record (`design-system/`) and the React component library
  `@d3cloud/ui` (`d3-ui/`) that the D3 Cloud web apps consume.
- Stack: React 18.2+/19 (peer), TypeScript, Radix primitives, plain CSS custom properties in
  `@layer d3-ui`, Vite library build, Vitest + jsdom, Storybook 8, Playwright browser checks.
- Not a workspace monorepo: there is one npm package, in `d3-ui/`. Every npm command runs there.
  The two folders share one repo because `d3-ui`'s `check:tokens` reads `../design-system`.
  Splitting them breaks the gates.

## Setup

Prerequisites: Node 22 (what CI uses; `engines` allows `>=20`), npm (there is a `package-lock.json`).
Docker only if you need the pixel baselines (see Gotchas).

```bash
cd d3-ui
npm ci              # also runs `prepare`, which is `npm run build`
npm run verify      # proves setup: tokens → usage → typecheck → tests → build → dist check
npm run dev         # Storybook on :6006
```

## Environment

The library reads no app configuration and needs no secrets. Variables that the tooling reads:

| Variable | Read by | Purpose |
|---|---|---|
| `STORYBOOK_BASE` | `.storybook/main.ts` | Absolute base for the GitHub Pages build (`/d3-design-system/`). Leave unset locally. |
| `D3_SB_PORT` | `playwright.config.ts` | Port for the static Storybook the browser checks serve (default 6007). Set a distinct one per parallel checkout or worktree. |
| `D3_PIXEL_IMAGE` | `browser/visual.spec.ts` | Enables pixel-baseline tests. Set only inside the pinned Playwright image (the npm scripts do this). |
| `CI` | `playwright.config.ts` | Two workers, HTML report, no server reuse. |
| `NODE_ENV` | `src/**` | Left for the consuming app's bundler to replace. Development contract checks run unless it is `production`. |

## Commands

All from `d3-ui/`, exactly as `.github/workflows/storybook.yml` and `package.json` define them.

```bash
npm run verify                # the CI gate: check:tokens, check:usage, typecheck, test, build (+ check:dist)
npm run check:tokens          # node ../design-system/scripts/check-tokens.mjs
npm run check:usage           # node scripts/check-usage.mjs src
npm run typecheck             # tsc --noEmit
npm run test                  # vitest run (jsdom): every story rendered + axe, plus contract tests
npx vitest run src/components/Badge   # one folder or file
npm run test:watch
npm run build                 # tsc -p tsconfig.build.json && vite build && check:dist
npm run storybook:build       # static Storybook + the CSP fixture, into storybook-static/
npx playwright test           # browser checks against storybook-static/ (build it first)
npx playwright test browser/tabbar.spec.ts   # one spec
npm run test:browser:image    # the same checks in mcr.microsoft.com/playwright:v1.63.0-noble, pixel baselines included
npm run test:browser:update   # regenerate pixel baselines (visual.spec.ts) in that image
```

There is no linter or formatter config in the repo. `check:usage` is the lint that matters.

## Definition of done

Mirror CI, which runs on every pull request:

1. `npm run verify` passes (job `build`).
2. `npm run storybook:build` then `npx playwright test` passes (job `browser`, run in the pinned
   Playwright image with `D3_PIXEL_IMAGE=1`, so pixel baselines are compared there too).
3. A new or changed component has its story (one per variant and per state) and its contract test.
   Stories are swept by axe automatically, so a component with stories has an accessibility check.
4. A token change is made in both copies (see Layout) and `npm run check:tokens` agrees.
5. A user-visible change has a `CHANGELOG.md` entry. A design decision gets a new
   `design-system/DECISIONS.md` entry (see Conventions).

## Layout

```
design-system/
  AUDIT.md BRIEF.md DECISIONS.md MIGRATING.md   the record (DECISIONS.md is append-only)
  PRINCIPLES.md                 what a screen should do for the person using it; guides v2 (D-092)
  tokens/*.json                 token sources
  tokens/build/*.css            stylesheets for those tokens, hand-maintained
  tokens/fonts/                 self-hosted Inter + JetBrains Mono (OFL licence texts travel with them)
  scripts/check-tokens.mjs      gate: JSON and CSS agree; the d3-ui copy matches
  migration/mui-to-lucide.json  icon mapping artifact
  explorations/                 throwaway HTML from each decision round
d3-ui/
  src/index.ts                  the public export surface
  src/components/<Name>/        <Name>.tsx  .css  .stories.tsx  .test.tsx  index.ts
  src/patterns/                 full-screen composition stories (console.tsx is the running example)
  src/guides/                   usage-guide stories
  src/lib/                      cn, slot, dev-only contract checks (dev.ts), styleNonce, glyphs
  src/styles/                   components.css (component base), base.css (opt-in document base)
  src/tokens/                   VENDORED copy of design-system/tokens; tokens.css and theme.css differ on purpose
  src/test/                     setup, axe helper, cross-cutting tests (stories, contracts, tokens, sizing, motion)
  browser/                      Playwright specs; __screenshots__/ holds the pixel baselines
  scripts/                      check-usage.mjs (also the `d3-check-usage` bin), check-dist.mjs, serve-static.mjs
  .storybook/                   Storybook config (viteFinal strips the library-build parts)
```

Never hand-edit: `d3-ui/dist/`, `d3-ui/storybook-static/`, `playwright-report/`, `test-results/`
(all build output, gitignored). `browser/__screenshots__/` changes only through `npm run test:browser:update`.

## Conventions

- Before designing or changing a component, pattern or screen, read `design-system/PRINCIPLES.md` and answer its
  questions. It guides version 2 (D-092). It does not override a v1 decision: where they disagree, add a
  `DECISIONS.md` entry first.
- Code style, as observed: 2-space indent, single quotes, no semicolons, `forwardRef` components,
  class names via `cn()`, BEM-ish `d3-<abbr>` classes (`.d3-btn`, `.d3-bdg--danger`).
- CSS uses only semantic tokens. No raw hex, no Tailwind palette classes, no off-scale values, no
  primitive `--p-*` tokens, and only the two shadows `--shadow-sheet` and `--shadow-float` (D-075).
  A real exception carries `d3-allow: <reason>` on the line or the line above. The reason is required.
- Development contract checks go inside `if (process.env.NODE_ENV !== 'production') { … }` at the call
  site, so consumer bundlers delete the message strings too (`src/lib/dev.ts`; `check:dist` enforces it).
- Prop naming: `label` where the component builds the accessible name, `aria-label` verbatim on groups;
  `tone` = colour carries meaning, `variant` = emphasis or shape, `kind` = the situation.
- Adding a component: find the need in `design-system/AUDIT.md` first; decide semantics (roles) before
  pixels; write the story and test with it; export it from `src/index.ts`; then measure it in a real
  browser. See `d3-ui/CONTRIBUTING.md`.
- Adding a token: edit the JSON, edit the built CSS by hand, mirror both into `d3-ui/src/tokens/`,
  run `npm run check:tokens`. A token that is deliberately not a custom property sets
  `"$extensions": { "d3": { "emit": false, "why": "…" } }`.
- Versioning is semver. Public surface = `src/index.ts` exports + token names. CSS class names are not
  public. Patch = no API or geometry change; minor = new component, optional prop or token; major =
  removed or renamed export, changed default, token meaning moves. Deprecate before removing:
  `@deprecated` TSDoc naming the replacement, a one-time dev warning, at least one minor carrying both,
  removal in the next major.
- A release bumps `d3-ui/package.json` and `package-lock.json`, adds a `CHANGELOG.md` section
  (`## vX.Y.Z — date · title`), and updates the README's current-release line.
- Decisions: `### D-NNN · vX.Y · <title>` with Date, the question or what prompted it, Chosen, why,
  and what it rules out or amends. Next number follows the last entry. Append, never rewrite old ones.
- Commits: imperative, specific subjects, often prefixed with a version or a Foreman task ID
  (`v1.8.0: true-grey neutrals (D-091)`, `DS-T-3.2: coarse rail targets …`). Cite the D-number a change
  implements. Bodies explain why.
- Branches seen: `feat/…`, `fix/…`, `docs/…`, `tokens/…`, `release/…`, `fleet/ds-…`. Work lands on
  `main` through pull requests.
- Comments explain why, often with the defect that prompted the code. Keep that habit, and keep the
  existing reasoning comments in the token stylesheets when you change their values.

## Rules / never do

- Never push to `main`. A push to `main` publishes Storybook to GitHub Pages.
- Never cut a tag, create a GitHub release, run `npm pack` for a release, or publish to any registry
  unless the owner asks. Releases are git tags with the packed tarball attached, and apps install by
  that URL. The package is not on npm (D-064).
- Never edit a published release tarball or move a tag. Apps' lockfiles pin its integrity hash.
- Never weaken a gate to get green: no new rules switched off in `check-usage.mjs` or
  `check-tokens.mjs`, no pixel budget above zero, no `d3-allow` without a real reason.
- Never commit regenerated pixel baselines without looking at each changed image.
- Never edit or reorder past entries in `DECISIONS.md` or `CHANGELOG.md`.
- Never select on or document CSS class names as API.
- Never add a dependency that bundles a second copy of React, Radix or `get-nonce`. They stay
  external in `vite.config.ts` (two Reacts break hooks; a bundled `get-nonce` breaks `setStyleNonce`).
- This repo is public. Keep secrets, internal hostnames and private infrastructure out of it. Other
  apps appear in `AUDIT.md` as App A–E on purpose.

## Gotchas

- The browser checks need `storybook-static/`. Run `npm run storybook:build` before `npx playwright test`.
- Pixel baselines only match inside `mcr.microsoft.com/playwright:v1.63.0-noble`. Outside it
  `visual.spec.ts` skips itself. Use `npm run test:browser:image` (needs Docker).
- jsdom cannot compute layout, animation or colour contrast. `color-contrast` is off in the unit suite,
  and computed animation reads as an empty string there. Put geometry, motion and contrast checks in `browser/`.
- A green unit suite has shipped broken geometry and a package with no CSS. `check:dist` and the
  browser job exist for that. Check the built artifact, not just `src`.
- `theme*.css` files still open with "GENERATED", but no generator is committed. They are edited by hand.
- `@theme inline` names in `theme.css` (`--font-weight-*`, `--text-*--line-height`) do not exist at
  runtime. Use the runtime tokens (`--weight-*`, `--leading-*`) in CSS. `check-usage` reports the
  Tailwind names unless run with `--tailwind`.
- Apps cannot install from a git tag. The package is in a subdirectory, so npm fails with ENOENT. Use the
  release tarball URL.
- An app linked with `file:` gets a second React (dedupe `react`/`react-dom`; Vitest needs
  `server.deps.inline`), and its fonts 403 in dev unless `server.fs.allow` covers the package.
  See `design-system/MIGRATING.md`.
- Consumer Vitest fails on `Unknown file extension ".css"` unless `@d3cloud/ui` is in
  `test.server.deps.inline`.
- Parallel checkouts running browser checks need different `D3_SB_PORT` values, or one reuses another's
  server.
- v1.6 is reserved for the canvas-ready work (DS-P-1). Don't take that number for something else.

## Related

- Foreman project code: **DS**. Task IDs look like `DS-T-3.1`, phases `DS-P-3`.
- Published Storybook: https://d3cloud-io.github.io/d3-design-system
- Consumers: Bindery, D3 Auth (console), Foreman, Postroom, Shipyard, D3 Floorspec, d3cloud.io,
  D3 QR. A breaking change reaches all of them. `npx d3-check-usage src` is how they run the gate.
- Deeper docs: `d3-ui/README.md` (consumer API, CSP nonce, overriding), `d3-ui/CONTRIBUTING.md`
  (gates, versioning, health check), `design-system/MIGRATING.md`.
