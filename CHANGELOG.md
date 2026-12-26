# Changelog

All notable changes to this project are documented in this file.

This project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Removed

- The **Validate use cases** CI job. It could not install the private
  `@afixt/usecase-runner` package (404), so it checked nothing. The replacement
  is a local run of `npm run validate:usecases`; no git hook runs it, because
  contributors without access to the package could then not push (#299).

### Security

- Monthly dependency health sweep (AFPP-334): in-range lockfile updates clear
  the critical `cross-spawn` advisory and others in development dependencies.
  The `minimatch` override moves from 11.0.8 to 11.0.10. No declared dependency
  range moved and the built code is unchanged.

## [2.3.1] — 2026-12-19

A patch release: no component API changes. It corrects the npm description
(#270) and carries the security, tooling and demo fixes merged since 2.3.0,
including the dependency and lockfile updates merged after the first 2.3.1
draft.

### Changed

- The lockfile takes the in-range updates `npm outdated` reported. No declared
  range moved, and every version taken is at least 7 days old. The
  `@storybook/*` packages now all resolve to 8.6.19, matching `storybook`
  itself; they had lagged at 8.6.18, and `@storybook/react`, `react-vite` and
  `test` had to be re-resolved together because they pin each other exactly. The
  library build takes `rollup` 4.68.3 and `@rollup/plugin-typescript` 12.3.1,
  and stays inside its size limits. Also `@babel/preset-env` 7.29.14,
  `jest-environment-jsdom` 30.5.2, `react-router-dom` 7.18.5 and `tslib` 2.9.1.
  All are development dependencies (#284).

### Security

- puppeteer moves to 25, which drops `extract-zip` and with it the four high
  advisories rooted in its symlink path traversal (GHSA-jmr9-qjv8-65gv). No
  override could fix it: extract-zip's latest release is inside the advisory
  range. puppeteer is a development dependency for the E2E suite only (#252,
  #253).
- The pre-commit secret scan scans the staged content (the index version of each
  staged file) instead of `--since-commit HEAD`, which scanned no staged change
  at all and failed in a git worktree (#260, #261).
- `npm run check:no-axe` (`scripts/check-no-axe.mjs`, part of `npm run check`)
  fails if `package-lock.json` resolves `axe-core` or `@axe-core/*` to a real
  tarball, or if `package.json` declares an axe package directly (#266, #267).
- `osv-scanner.toml` accepts braces 3.0.3, GHSA-vfj7-8cjw-p6xm, until
  2026-12-02. braces has no fixed release, and after the markdownlint-cli swap
  (#271) it remains only in the development tree, through stylelint 17 and jscpd
  4 (micromatch), which expand only this repository's own globs.
  `__tests__/tooling/osvConfig.test.js` pins the entry, requires an issue-citing
  reason and a date on every entry, and fails once braces leaves the lockfile
  (#269, #273).
- The pre-push hook runs the fleet-security secret gate
  (`~/.fleet-security/bin/pre-push-secrets`) before its other checks, scoped to
  the commits being pushed. It passes git's remote name and URL to the gate,
  replays the pushed refs to the rest of the hook, skips silently when the gate
  is not installed and warns when it is installed but not executable.
  `__tests__/tooling/pre-push-hook.test.js` runs the hook under `sh -e` with a
  stub gate to pin that behaviour (#255).
- The CI secret scan (`.github/workflows/ci.yml`, `secrets` job) runs TruffleHog
  with `--results=verified,unknown` instead of `--only-verified`. A candidate
  whose verification could not finish (connection refused, timeout or provider
  error) is filed as `unknown`, which `--only-verified` dropped, so the job
  passed a secret it never checked. Such a result now fails the job;
  `unverified` results (the provider said the key is dead) stay excluded. The
  job is renamed `TruffleHog (verified and unknown secrets)` to match (#262).
- The CI secret scan pins the TruffleHog scanner with `version: 3.97.0`. The
  action's commit SHA pins only its wrapper script, whose `version` input
  defaults to `latest`, so CI had been running whatever
  `ghcr.io/trufflesecurity/trufflehog:latest` was that day. The version must be
  bumped together with the action SHA (#264).
- Markdown is linted with `markdownlint-cli` 0.49.1 (exact) instead of
  `markdownlint-cli2` 0.23.2, which reached `braces` 3.0.3 (GHSA-vfj7-8cjw-p6xm,
  no patched release) through `micromatch` and `globby`. It runs the same
  markdownlint 0.41.1 engine. The rules moved from `.markdownlint-cli2.jsonc` to
  `.markdownlint.jsonc` unchanged, and the exclusions to `.markdownlintignore`,
  which every invocation reads (the npm scripts and lint-staged alike). The same
  19 files are linted. `babel-jest` moves from 29 to 30 to match `jest` 30,
  which drops its Jest 29 `micromatch` path too. `braces` still reaches the tree
  through `stylelint` 17, which has no release without it (#269). Overrides
  scoped to `markdownlint-cli` lift `js-yaml` to 5.4.1+ and `katex` to 0.18.2+,
  the root `smol-toml` override moves to 1.9.0+, and `npm audit fix` took
  in-range fixes for `fast-uri`, `shell-quote`, `source-map-js` and
  `brace-expansion`.
- postcss-selector-parser moves from 6.1.4 to 6.1.5 for GHSA-rj75-hqrm-r3gf
  (quadratic selector parsing). `osv-scanner.toml` now accepts nothing: the
  extract-zip ignores (GHSA-jmr9-qjv8-65gv, GHSA-7pqw-9j4j-h8q3) are retired
  because extract-zip left the tree with puppeteer 25 (#253), and the braces
  acceptance (GHSA-vfj7-8cjw-p6xm) because the advisory was withdrawn on
  2026-10-23. `__tests__/tooling/osvConfig.test.js` keeps the shape check for
  any future entry and fails if a retired id comes back (#275, #278).
- `npm audit fix` (no `--force`, lockfile only) takes in-range fixes: storybook
  and @storybook/core 8.6.18 to 8.6.19 (GHSA-f2ph-cmg5-wxc8, critical, and
  GHSA-px85-f4q5-jh77, both code injection into the Storybook dev server),
  markdown-it 14.3.2 to 14.3.3 (GHSA-gfr2-rv44-r23c, GHSA-vfgh-jcmw-g37q), zod
  4.5.4 to 4.6.7 (GHSA-mrhx-c7xc-m3w5; the zod 3.25.76 copy under puppeteer's
  chromium-bidi stayed until the puppeteer 25.17.0 bump below) and fast-uri
  3.1.8 to 3.1.9 (GHSA-w74x-v6f9-j3xg, GHSA-wjr9-j795-jxcr, GHSA-333x-w4r6-6crp,
  GHSA-xhq7-xmqj-769h). It also took vite to 6.4.4, since superseded by 6.4.6
  below. All are development dependencies (#279).
- vite moves from 6.4.4 to 6.4.6, inside the existing `^6.4.3` range. 6.4.4 is
  the only version affected by GHSA-8g5g-mxqh-grgj (`server.fs.deny` bypassed
  with queries). vite is a development dependency for Storybook and the demos
  server only (#280).
- puppeteer moves from 25.10.0 to 25.17.0. Its chromium-bidi 157 requires zod
  `^4.6.5`, which drops the zod 3.25.76 that chromium-bidi 17 pulled in, the
  version affected by GHSA-mrhx-c7xc-m3w5. puppeteer is pinned exactly, so this
  needed a deliberate bump. It is a development dependency for the E2E suite
  only, and the suite passes on it (#281).
- glob moves to 14.0.6 through a `package.json` override, clearing
  GHSA-3g3m-2fjr-6pw4 (AbortSignal cancellation bypass), which affects every
  glob from 9.0.0 to 14.0.1 and is fixed only in 14.0.2. It replaces glob 10.5.0
  (Storybook's react-docgen-typescript plugin, `test-exclude`,
  `license-checker-rseidelsohn`) and 13.0.6 (Jest 30 internals) with one copy;
  every consumer calls only `glob`, `globSync` or `glob.sync`, which glob 14
  still exports. glob is a development dependency only (#282).
- minimatch 10.2.6 moves to 11.0.8 through a bounded override
  (`minimatch@>=7.0.0 <11.0.1`), clearing GHSA-g3hv-75wg-m249 (denial of service
  via globparts amplification), which is fixed only in minimatch 11. It covers
  the copies under typescript-eslint, eslint-plugin-import-x,
  eslint-plugin-sonarjs, markdownlint-cli and test-exclude. minimatch 3.1.5 is
  outside the affected range and stays. eslint-plugin-import-x moves from 4.16.2
  to 4.18.1, the first release that accepts minimatch 11 (4.16 imports `makeRe`,
  which minimatch 11 removed). All of it is development tooling only (#283).

### Fixed

- The button demo renders its Submit button with `disabledStyle="aria"`, so the
  demo shows the variant the APG recommends there: it stays in the tab order and
  reports `aria-disabled="true"` (#250, #251).
- The pre-commit hook no longer suggests `--no-verify`, and says a secret it
  finds is live and must be rotated. The README drops the same advice and
  describes the workflows' real triggers (#256, #257, #259).
- The carousel docs record why the demo's two remaining audit findings stay
  (#234, #254).
- The package no longer claims to implement **every** APG pattern. The
  `package.json` description (also the npm description) and the README tagline
  said "implementing every pattern" in the APG, but the library has no Table or
  Landmarks component. Both now read "for the patterns in" the APG, and the
  README's Components section names the two patterns it does not cover. The npm
  description changes with the next publish. (#270)
- **`validate:usecases` is pinned to `@afixt/usecase-runner` 1.0.1.** Since
  2026-09-21 every version the registry had carried, 3.0.0 included, has
  returned 404, so the **Validate use cases** job failed on every run and
  checked nothing. 1.0.1, published 2026-10-04, is now the only version on the
  registry. The number is lower than 3.0.0, but the package is a current build:
  it validates all 216 `.uc.yaml` files and still rejects an invalid one. The
  pin stays exact for the reason given under 2.3.0.

  1.0.1 is younger than the 7 days `.npmrc`'s `min-release-age` requires, so
  until 2026-10-11 npm 11.10+ refuses it locally with `ETARGET`. Until then, run
  `npm_config_min_release_age=0 npm run validate:usecases` for a local check;
  `.npmrc` is unchanged. CI is unaffected: Node 22's npm 10 ignores the setting.
  (#258)

- `package.json` gains an `allowScripts` block that decides every dependency
  install script in the tree. npm 12 runs no install script unless the package
  is named there, so `npm ci` exited 0 with only a warning and a clean machine
  never got puppeteer's Chromium for the E2E suite. puppeteer is granted, pinned
  to its resolved version so a bump forces the decision to be remade;
  `@parcel/watcher`, `esbuild`, `fsevents` and `unrs-resolver` are denied by
  name, since each ships prebuilt binaries (#276, #277).

## [2.3.0] — 2026-09-09

### Added

- **`docs/RELEASING.md`**, the release runbook, with **publish as a named step**
  and a verification after it. The procedure previously existed only in the
  Context section of ADR 0008 — a record of a decision rather than somewhere
  anyone cutting a release would look, and immutable once merged, so it could
  not serve as a living procedure either. The publish step was the casualty:
  `v2.0.0`, `v2.1.0` and `v2.2.0` were each tagged and GitHub-released without
  ever reaching the registry, because nothing in the process fails when
  publishing is skipped. Every step carries a note on why its check exists
  rather than restating the command. (#226)

- **`toolbar-disabled.html`**, a per-state toolbar demo (`toolbar_disabled_url`
  in apg-qa) whose Strikethrough control is `aria-disabled` and skipped by
  roving focus, so apg-qa's `toolbar-error` has a page to run against. It gets a
  page of its own for the same reason the disabled switch did: on
  `toolbar.html`, `toolbar-keyboard-nav` expects `End` to land on Strikethrough,
  and all six runner repos assert the roving tabindex as a four-element array
  (two of them also reading the buttons by `:nth-child`), so neither a disabled
  Strikethrough nor a fifth control can live there.
  `__tests__/demoToolbar.test.js` pins both sides of that line.
  (AFixt/apg-qa#13)

- **`Menubar` menu items gain `disabled`.** A disabled item carries
  `aria-disabled="true"` rather than the native `disabled` attribute, so APG's
  requirement that it stay discoverable holds: arrow keys, `Home` / `End` and
  type-ahead still reach it, and it still takes the roving `tabindex`.
  Activation is a genuine no-op — `onSelect` is not called and, unlike an
  enabled item, the submenu stays open, so nothing reads as "that did something"
  to a user who cannot see that nothing happened. (#227)

- **Disabled states for the `menubar` and `switch` demos**, which the QA suite's
  `menubar-error` and `switch-error` cases had nothing to assert against.
  `menubar.html` marks File > Save As `aria-disabled`, which is safe on the
  default page because a disabled menuitem stays focusable and in the roving
  tabindex, leaving every case that walks the File submenu unaffected.

  The disabled switch gets a page of its own, **`switch-disabled.html`**
  (`switch_disabled_url`), rather than joining `switch.html`. The six APG runner
  repos address that page by unscoped selector — `[role=switch]`,
  `.switch-label-text`, `.switch-control .switch` — not by accessible name, so a
  second switch of any name breaks them; a trial run took apg-playwright from
  8/8 to 2/8 and apg-cypress to 6/8. Both constraints are now recorded in
  `demos/README.md`. (#227, #228)

- **`Carousel` gains `loop` and `showSlideStatus`.** The APG's carousel pattern
  admits two conformant variants and the component previously implemented only
  one. `loop={false}` makes the slides a bounded sequence rather than a ring:
  `Previous` at the first slide and `Next` at the last carry
  `aria-disabled="true"` and do nothing when activated, and auto-rotation stops
  on arrival at the last slide instead of starting over — at which point the
  rotation control is `aria-disabled` too, since there is no further slide for
  it to rotate to. As with the disabled menuitem, the marker is `aria-disabled`
  rather than the native `disabled` attribute, so the control stays focusable
  and a keyboard user can reach it to discover why it is unavailable.

  `showSlideStatus` renders a "Slide N of M" status, with a `slideStatus` entry
  added to `labels` for translation. It is opt-in because the status is visible
  content: turning it on by default would change what every existing consumer's
  carousel renders.

  Both default to the existing behaviour, so every spec addressing
  `carousel.html` is untouched — the snapshots confirm it.

- **`carousel-non-looping.html`** (`carousel_non_looping_url`), the per-state
  page for that variant, with the status turned on and rotation starting stopped
  so the page is deterministic for the QA suite. It cannot live on
  `carousel.html`: apg-playwright and apg-cypress both assert against that page
  that "Next from the last slide wraps forward and Previous from the first wraps
  back", which is precisely what this state inverts, so the two contradict each
  other and cannot share a URL. A second carousel on the page fails the same way
  the second switch did — those specs address it by unscoped selector too.
  (AFixt/apg-qa#26)

- **`carousel.html` now carries a "Slide N of 5" status**, and the `Carousel`'s
  status is safe to use on a carousel that rotates by itself. Its politeness
  follows the rotation state, the way APG's own carousel guidance couples the
  two: `aria-live="off"` while auto-rotation is driving, `polite` as soon as it
  stops — which every user-initiated path already does, whether that is a
  control, a picker, or keyboard focus entering the carousel. So a slide change
  the user asked for is announced, and one a timer produced is not.

  React commits the new slide index and the new politeness in the same update,
  so the region is already `polite` in the DOM at the instant the text it
  announces changes; there is no window in which a hand-driven change is
  swallowed.

  `showSlideStatus` stays opt-in, but for a different reason than before: the
  status is visible content, so turning it on by default would change what every
  existing consumer's carousel renders. The old reason — that a live region on a
  rotating page is noise — is what this change removes.

  The status element is not focusable, so Tab order is unchanged, and the
  downstream runner suites are unaffected: apg-playwright's carousel spec
  reports the same 21 passed / 6 failed with and without it. (#233)

- **Knip runs as a quality gate.** `npm run knip` reports unused files, unused
  exports and unused, unlisted or misplaced dependencies, and it now sits in
  `npm run check` (so also in the pre-push hook) and in the CI `test` job, so
  the report stays at zero rather than being a one-off clean-up. The
  configuration is `knip.jsonc`, and every rule in it carries a comment saying
  why it exists: the `demos/src/*.tsx` modules are entry points because the demo
  HTML shells load them and Knip does not read HTML, and the four
  `ignoreBinaries` are system tools installed by `scripts/bootstrap.sh`, not npm
  packages.

  The first pass found, and this change removes: two orphaned `example.js` usage
  sketches under `components/` that nothing built, linted or published (the
  ModalDialog one named an `ariaLabel` prop the component does not have); the
  `@storybook/blocks` and `prop-types` devDependencies, which no file imports
  (`prop-types` has been a leftover since the PropTypes-to-TypeScript rewrite,
  and both remain installed transitively where tooling needs them); and a
  handful of test-helper and internal exports that no other module read.
  `@commitlint/types`, which `commitlint.config.mjs` imports for its JSDoc type
  but was never declared, is now a devDependency. (#236)

- **A link back to the demo index on every demo page**, rendered by
  `demos/src/mount.tsx` after the demo so it is last in the tab order. The pages
  were dead ends: `demos/index.html` lists all of them, but nothing led back to
  it, so the only route from one demo to another was editing the URL (WCAG 2.4.5
  Multiple Ways).

  A link on 41 pages is exactly the kind of change that moves a downstream
  count, so it was measured rather than assumed. Against apg-playwright's full
  Chromium suite, `demos-dist` rebuilt per side, it changes two results and both
  are the suite's rather than this library's:
  - `link.spec.js` asserted an unscoped `role=link` count of 3, so the nav link
    made it 4. Fixed upstream in AFixt/apg-playwright#40, which scopes the count
    to `.demo-page` — the links the _demo_ renders, not the page chrome around
    it. apg-cypress and apg-nightwatch already scoped it that way. Tracked for
    the remaining runners in AFixt/apg-jest#30, AFixt/apg-jasmine#23 and
    AFixt/apg-mocha#15.
  - `listbox.spec.js:112` flips from pass to fail, and passed before only by
    accident. It calls `tabUntilFocused` on a listbox _option_, which can never
    receive DOM focus here because the demo uses `focusModel="activedescendant"`
    (#213). The helper gives up after 25 presses and returns -1; the spec
    ignores that and sends `ArrowDown` to whatever focus reached. On `develop`
    the tab ring's period is 4, so press 25 happens to land on the listbox and
    the assertion passes; with one more tab stop the period is 5 and press 25
    lands on the harness's own sentinel. Any change to the page's tab ring flips
    it.

  Nothing in this repository's own gate can see either: the full local gate is
  green on this branch.

### Changed

- **Coverage is now enforced, not just collected.** `collectCoverage` was on and
  nothing checked the result, which makes a report rather than a gate. A
  `coverageThreshold` now sets a floor — 95% statements, 84% branches, 87%
  functions, 95% lines, a little under the measured figures — and `npm test`
  already runs inside `npm run check:all` and the CI `test` job, so no new gate
  step was needed. Verified by raising the bar: the run fails with
  `Coverage for statements (96.56%) does not meet "global" threshold (99%)`.

  `collectCoverageFrom` is now named explicitly as `components/**/*.{ts,tsx}`.
  Jest otherwise reports only on files some test happened to import, which
  measures the tests' reach rather than the library's: a component nothing tests
  is simply absent from the denominator, so coverage does not move and the gate
  stays green. Measured both ways with a deliberately untested component added —
  named, it appears at 0% and pulls the total from 96.56 to 96.36; unnamed, it
  does not appear in the report at all and the total does not change. (#243)

- **`validate:usecases` is pinned to `@afixt/usecase-runner` 3.0.0.** The
  previous pin, 2.0.2, was tagged and GitHub-released but never reached the
  registry — npm carries 2.0.0, 2.0.1 and 2.1.0, but no 2.0.2 — so the job could
  only ever fail, never validate anything. All 216 `.uc.yaml` files validate
  against 3.0.0.

  The pin is exact rather than a range on purpose. `@^3` would let an unattended
  CI run pull a freshly published parser, and a parser change flips this gate
  with no code change here. 4.0.0 and 5.0.0 are published but are both breaking
  parser majors, so moving to them is its own change. (#235)

- **The Storybook packages are back on a single version.** `npm update` moved
  ten `@storybook/addon-*` packages _backwards_, 8.6.18 → 8.6.14, because their
  `latest` dist-tag still points at 8.6.14 while 8.6.18 is published. Left
  alone, a dependency-hygiene change would have downgraded the tree and split
  the family across two versions. `addon-essentials` and `addon-interactions`
  now declare `^8.6.18` like their siblings, and all 25 Storybook packages
  resolve to 8.6.18 — tidier than before, where `addon-interactions` alone sat
  at 8.6.14.

  Also refreshed within their existing ranges: `jest` and
  `jest-environment-jsdom` 30.4.x → 30.5.1, `babel-jest` 30.4.1 → 30.5.1,
  `react`, `react-dom` and `react-test-renderer` 18.2.0 → 18.3.1, `rollup`
  4.60.4 → 4.63.1, `@rollup/plugin-commonjs` 29.0.2 → 29.0.3,
  `@testing-library/react` 16.3.2 → 16.3.3, `eslint-plugin-jsdoc` 63.3.2 →
  63.3.3, `react-router-dom` 7.18.2 → 7.18.3.

  No major-version upgrade is included. ESLint 10, Storybook 10, React 19, Babel
  8 and the rest each carry breaking changes and deserve their own change rather
  than riding along with a security fix. (#243 follow-up)

### Fixed

- **`npm run build` cleans `dist/` first, so a stale declaration cannot ship.**
  `rollup -c` wrote into whatever `dist/` already existed and `files` ships
  `dist` wholesale, so a renamed or deleted source left its old `.d.ts` behind
  indefinitely and it went into the tarball — 51 files published where 49 were
  correct, including one declaration from a directory renamed to `_internal/`
  and another under an older camelCase name. Nothing imports them, so this was
  cruft rather than breakage, but it is silent and cumulative, and stale
  declarations can confuse editor type resolution. It only ever bit whoever
  published from a long-lived working copy, which is why CI never saw it.
  `__tests__/package-no-router.test.js` now fails on any `dist/` directory with
  no matching source. (#225)

- **The local gate no longer walks gitignored directories.** `.gitignore` lists
  `.claude/` and `release_announcement/`, but ESLint, markdownlint-cli2 and Jest
  do not consult it, and a `.claude/worktrees/<agent>/` checkout is a whole
  second copy of this repo — its own `node_modules/`, its own `__tests__/`.
  Measured with one present: `npm run lint` reported errors from a file outside
  the project, `npm run markdownlint` linted a vendored `node_modules/**/*.md`,
  and Jest collected an extra test file. CI never saw any of it, because CI
  checks out fresh — so the failure was one-directional, inventing problems on a
  clean branch and eroding trust in the local gate in exactly the direction that
  matters. All three now exclude those directories, and
  `__tests__/toolingIgnores.test.js` pins each exclusion against the tool's own
  predicate.

  No nested-`node_modules` glob was added, which the issue raised as worth
  considering. Measured rather than assumed: ESLint ignores `**/node_modules/`
  by default whatever the config says, Jest's `testPathIgnorePatterns` entries
  are regexes that already match at any depth, and excluding `.claude/` covers
  markdownlint's vendored copies whole. Each of the three would have been
  redundant. (#242)

- **The tabs demo's tablist is now named "Sample Tabs".** APG's Tabs pattern
  asks for a labelled tablist, so an unnamed one was the demo failing to render
  the pattern faithfully rather than a QA-only gap; `tabs-aria-state` could not
  locate the tablist and timed out. The two per-state pages, `tabs-manual.html`
  and `tabs-disabled-tab.html`, already carried the name, so all three tabs
  pages now agree and a case tightened to locate the tablist by name holds
  against every one of them. (#229)

- **`Carousel` controls no longer trip an accessibility audit of the demo
  page.** An `audit: page` step against `demos/carousel.html` reported 18
  findings. Eleven came from the component and are resolved here, five more are
  a documented trade-off, and the last two are page-set-wide:
  - The rotation control and the five slide pickers removed the UA focus outline
    in favour of a translucent box-shadow ring (8 × 2.4.7 / 1.4.11). Overlaid on
    arbitrary slide content that ring has no guaranteed contrast, so the
    Carousel now draws a real outline: white and inset on the dark control
    backing, the library's primary outline token on the pickers. An outline is
    also the one indicator forced colors preserves, so the `forced-colors`
    guards those rules needed are gone with them.
  - The rotation glyph sat beside the control's `aria-label` as bare text, so it
    read as a visible label missing from the name (2.5.3) and as a second
    labelling strategy. It is now `aria-hidden`, as the previous/next chevrons
    always were; what sighted users see is unchanged.
  - `:hover`/`:focus` rules toggled `opacity`, which an audit reads as content
    revealed on hover (1.4.13) even though nothing was; the pickers also faded
    to 80% at rest, dimming their digits for no reason. Hover and focus now swap
    the background only.

  The five slide pickers keep their visible digit beside the `aria-label` on
  purpose, and stay as Low "two labelling strategies" findings. The digit is
  real text, so hiding it hides visible content from assistive technology, which
  the same audit flags as a High; and the label ends with the digit, so the
  visible label is in the name.

  The remaining two findings are not the Carousel's: a `2.4.5 Multiple Ways`
  check that fires on every demo page (there is no search or sitemap link on any
  of them) and a `1.4.13` candidate on `styles.css`, which every page loads and
  which still holds `:hover` opacity rules from other components. Both need one
  page-set-wide answer rather than a per-pattern fix, so they stay recorded in
  #234 rather than half-solved here. (#234)

- **`Tooltip` was unreachable by pointer.** It set `pointer-events: none` and
  hid on its trigger's own `mouseleave`, so moving the pointer toward the
  tooltip counted as leaving the trigger and the tooltip disappeared on the way.
  That is WCAG 1.4.13's Hoverable requirement, failure technique F95. The
  container now owns the pointer enter and leave, so moving from the trigger
  onto the tooltip keeps it open, and the element no longer opts out of pointer
  events. Escape dismissal and focus behaviour are unchanged.

  The measured effect is larger than the CSS suggests: apg-qa's `tooltip` cases
  could not previously focus the trigger or locate the bubble at all, and time
  out on `develop`. All four now pass every interaction step.

  The bubble is also no longer faded in and out by CSS. It is mounted only while
  it is shown, so presence was already the whole of the state, and the `:hover`
  opacity rule it carried was what an audit reads as content revealed on hover.

- **`Tooltip` ids can be used in a selector.** `useId` returns `":r0:"`, and the
  colons make `querySelector('#tooltip-:r0:')` throw, so anything resolving
  `aria-describedby` by building a selector from it could not find the tooltip.
  Stripped, keeping the per-instance uniqueness.

- **`Toolbar` read `aria-disabled` as a presence rather than a value**, so a
  control marked `aria-disabled={false}` — which React renders as the string
  `"false"` — was treated as unavailable and dropped out of arrow-key traversal.
  It now compares against `"true"`.

- **`Toolbar` let focus move the tab stop onto an unavailable control.**
  Clicking an `aria-disabled` item put `tabindex="0"` on it, so the next Tab
  into the toolbar landed on a control that does nothing. The roving stop now
  stays where the keyboard left it. The initial stop also honours
  `aria-disabled`, not just the native `disabled` prop, so a toolbar whose first
  control is unavailable no longer starts pointing at it.

- **The `Alert` and `ModalDialog` close buttons no longer sit dimmed at 60%**
  and brighten on hover. The dim lowered the glyph's own contrast for
  decoration, and the rules that undid it read as content revealed on hover when
  nothing was. Hover changes the background instead.

### Security

- **Six dependency advisories cleared; the seventh has no fix and is recorded as
  such.** All were transitive dev dependencies, and none reached anything this
  package builds or publishes. `npm run security:osv` goes from 7 findings to
  **No issues found**.

  Five needed only a lockfile refresh — their parents' ranges already admitted
  the patched version, so no declared range changed: `colord` 2.9.3 → 2.10.0,
  `js-yaml` 3.15.1 → 3.15.2 and 4.3.1 → 4.3.2, `svgo` 2.8.3 → 2.8.4.

  `smol-toml` 1.7.0 → 1.8.0 (DoS via malformed TOML, fixed in 1.7.1) could not
  be: `markdownlint-cli2@0.23.2` pins it exactly, and 0.23.2 is the latest
  published version, so there is no upstream fix to wait for. Resolved with an
  `overrides` entry, the same mechanism already used for `uuid`.

  `extract-zip` has no published fix — the package is unmaintained — and reaches
  us only through puppeteer's browser download. It gains a second dated entry in
  `osv-scanner.toml`. Worth being precise, because the shape is easy to misread:
  the existing ignore did not expire and did not stop working. A **second
  advisory** (`GHSA-7pqw-9j4j-h8q3`, published 2026-08-17) was filed against a
  package whose version had not moved. Kept as its own entry rather than
  widening the first to the package, so the next advisory — which may well have
  a fix — still turns the job red.

- **Cleared the eight OSV advisories the dependency gate was reporting.**
  `browserslist` 4.28.2 → 4.28.8 (GHSA-73wf-gq98-2v4g, GHSA-c83g-rgw3-j3cx),
  `fast-uri` 3.1.5 → 3.1.7 (four 7.5 advisories) and `postcss-selector-parser`
  6.1.2 → 6.1.4 and 7.1.1 → 7.1.6 (GHSA-w9m9-85wc-3x92 at both lockfile
  versions).

  All dev-only, and all lockfile-only — no declared range moved. Raising
  `browserslist` raised its own dependency floor, so `baseline-browser-mapping`,
  `caniuse-lite`, `electron-to-chromium`, `node-releases` and
  `update-browserslist-db` moved with it. `osv-scanner` now reports no issues,
  with `osv-scanner.toml`'s single dated `extract-zip` ignore unchanged. (#235)

## [2.2.0] — 2026-08-27

### Added

- **`LayoutGrid` component** — the APG Grid pattern's _layout_ variant, as
  distinct from the existing `Grid`, which is a data grid. The APG separates
  them by content: a data grid "presents tabular information that has column
  titles, row titles, or both", while a layout grid holds "a single, logically
  homogenous set of elements" and needs no header cells. `LayoutGrid` arranges
  links in a roving-tabindex grid with no `columnheader`.

  The distinction is not cosmetic — the variants have different keyboard
  contracts, and the component exists so the difference is testable. Arrow keys,
  `Home` and `End` are required; `Page Up`, `Page Down`, `Control+Home`,
  `Control+End` and arrow-key wrapping are APG-**optional** for this variant.
  `Control+Home` / `Control+End` are _required_ for a data grid, which is the
  sharpest difference. All the optional behaviours are implemented so a
  conformance suite can exercise them, and skip them against an implementation
  offering only the required set.

  Added with `demos/grid-layout.html`, a Storybook story, ten unit tests, and
  four use cases. Closes the gap reported in #188, where six downstream suites
  cited `grid-layout-navigation` as a source with no demo behind it.

- **`WindowSplitter` component** — the APG Window Splitter pattern, one of two
  canonical patterns the library did not cover. The separator is the widget: it
  is the tab stop, carries `aria-valuenow` / `aria-valuemin` / `aria-valuemax`
  describing the primary pane as a percentage, and points `aria-controls` at
  that pane. Arrow keys resize, `Home` / `End` jump to the extremes, and `Enter`
  collapses the primary pane or restores the size it had beforehand, so a
  collapse does not cost the user their layout. Both arrow axes are accepted
  whatever the orientation, since a keyboard user cannot see which orientation a
  separator claims. (#210, closes #140)

- **Type-ahead in `Listbox`, `TreeView` and `Menubar`** — typing a printable
  character moves focus to the next item whose label starts with it, wrapping;
  repeating a character cycles the matches; characters typed in quick succession
  match a prefix. Implemented once in a shared helper. APG grades it Recommended
  for Listbox and Tree View and Optional for Menubar; all three are implemented,
  with the grading recorded at each call site. (#204, closes #155)

- **`Listbox` `focusModel="activedescendant"`** — the listbox holds focus and
  names the active option with `aria-activedescendant`, which is the model the
  APG's own examples use. Defaults to `"roving"`, so this is opt-in and nothing
  changes for existing consumers. The active option is scrolled into view as it
  changes, which ARIA requires and roving tabindex got for free from `.focus()`.
  (#215, closes #213)

- **`Grid` row headers and an editable-cell mode** — `rowHeaderKey` renders a
  column's cells as `role="rowheader"`, so a screen reader user navigating the
  data is told which row they are in. `editable` (per grid or per column) adds
  `F2` / `Enter` to edit, `Enter` to commit and `Escape` to cancel. Edit mode is
  a real state rather than an input in a cell: the arrow keys move the caret
  inside the field rather than between cells, which is the part implementations
  most often miss. (#207, closes #169, #170)

- **`AlertDialog` `actions`** — the dialog can now express a confirm/cancel
  choice rather than only being acknowledged. Initial focus resolves to the
  action marked `initialFocus`, failing that the first non-`destructive` action,
  so APG's guidance about focusing the least destructive choice holds regardless
  of the order the consumer lists them in. (#203, closes #143)

- **Validation and state surfaces** — `Checkbox` gains `required`, `invalid` and
  `errorMessage`, named as `Textbox` already does it (#200, closes #146).
  `Switch` gains `checked` / `onChange` and `isDisabled` (#201, closes #147).
  `Spinbutton` gains `errorMessage` and `labels.rangeError`, so an invalid value
  says which constraint it violated (#198, closes #148). `Button` gains
  `disabledStyle: 'native' | 'aria'`, and `Tabs` gains `label` / `labelledBy`
  for the tablist plus per-tab `disabled` (#202, #217, closes #139).
  `CheckboxGroup` gains `labels.selectAll` (#199, closes #145). `Listbox`
  options gain `disabled` (#216, closes #214). `Disclosure` gains `defaultOpen`
  and `unmountWhenClosed`, and `Accordion` items gain `disabled` (#208, closes
  #171).

- **Eight per-state demo pages** the QA suite addresses by name — expanded
  disclosure, lazy disclosure, all alert severities, always-open accordion,
  manual-activation tabs, a disabled tab, a vertical toolbar and a multi-select
  listbox. Several patterns need mutually exclusive load states of what would
  otherwise be one URL. (#208, #217, closes #171, #212)

### Fixed

- **`TreeView` subtree navigation was unusable.** Child treeitems render inside
  their parent, and React synthetic events bubble, so every keystroke on a
  nested node was handled again by each ancestor — the ancestor landed second
  and undid the child's move. A subtree could be entered but not navigated: the
  roving tabindex did not follow focus into a child, Down Arrow moved nowhere,
  and Left Arrow moved to the parent _and collapsed it_. Root-level navigation
  was unaffected, which is why a static ARIA audit passed. (#194, closes #154)

- **A toggle `Button`'s accessible name changed when pressed.** A CSS `::before`
  tick entered the name, so "Mute" became "✓ Mute" in Chromium, Firefox and
  WebKit alike — a voice-control user could no longer address the control once
  it was pressed. The tick is now a real `aria-hidden` element. A stylesheet
  contract test enforces the general rule. (#197, closes #151)

- **A `RadioGroup` with nothing selected was unreachable by Tab.** Every radio
  got `tabIndex={-1}`, so the group was not a tab stop at all — an unreachable
  required input. (#195, closes #138)

- **`Tooltip` announced the wrong control's text.** Every instance rendered the
  same hard-coded `id`, so focusing one trigger while hovering another put two
  elements with that id in the document and `aria-describedby` resolved to the
  first. Escape also now dismisses a hover-triggered tooltip, which WCAG 1.4.13
  requires and which a handler bound to the trigger never saw. (#193, closes
  #156, #157)

- **`Combobox` claimed an open popup that was not there.** A search matching
  nothing left `aria-expanded="true"` and an `aria-activedescendant` pointing at
  a removed option. Backspace also no longer re-expands the value: inline
  completion ran on every input event, so deleting sometimes _lengthened_ the
  text. (#192, closes #152, #153)

- **`Carousel` auto-rotation stopped itself after one advance** and then
  reported a user-initiated pause that never happened, because the timer shared
  a function with the Next button. Hovering also paused rotation permanently
  with no counterpart resume, silently relabelling Pause to Start before any
  click. The picker for the displayed slide now carries `aria-disabled`. (#191,
  closes #150, #161, #162)

- **`Spinbutton` flagged clamped values invalid.** Stepping past a bound is
  normal operation and clamping is what the APG specifies, so the same value was
  reported valid on one line and invalid on the next. (#198, closes #158)

- **`TreeGrid` Right Arrow skipped the rest of the row.** From the first cell of
  an expanded parent row it jumped into the child row, leaving every other cell
  of that row unreachable by Right Arrow. (#196, closes #163)

- **`ModalDialog` called `onClose` twice for one Escape.** It had both a
  document listener and an element handler. Invisible while `onClose` was
  idempotent, but it broke any consumer whose `onClose` is a state machine — an
  unsaved-changes confirmation was raised and dismissed in the same keypress.
  (#209, closes #172)

- **Roving-tabindex widgets became keyboard-unreachable when their collection
  shrank.** Seven components remembered a position in state without clamping it,
  so shrinking the collection beneath that index left nothing with
  `tabIndex={0}` — the widget silently left the tab order. `Tabs` degraded
  further, rendering with no tab selected and no panel visible. (#219, closes
  #218)

### Security

- **Cleared the build-toolchain advisories and made the OSV gate real.**
  `npm audit` went from 27 findings (1 critical, 17 high) to 4. Both dependency
  gates had been structurally empty — this package declares no production
  dependencies, so `npm audit --omit=dev` saw nothing and `osv-scanner.toml`'s
  blanket dev exclusion filtered all 1350 packages. That exclusion is gone; what
  remains is one specific, dated ignore naming an advisory with no published
  fix. (#211, closes #137)

- **The E2E static server was path-traversable.** `path.join` normalises `..`
  after joining, so `/../package.json` resolved outside the served directory and
  was returned with a 200 — verified against the old handler before the fix. A
  malformed percent-encoding also crashed the server outright. This was the
  repo's entire open CodeQL backlog. (#205, closes #135)

### Changed

- **Use cases are validated on every pull request.** 216 `.uc.yaml` files were
  authored and maintained with nothing ever checking them. The gate was probed
  in both directions before shipping. (#206, closes #144)

## [2.1.0] — 2026-08-24

### Fixed

- **`Feed` and `Article` keyboard conformance.** Two APG Feed gaps that
  compounded: no keyboard user could get into a feed, and the key that should
  get them out was not implemented.

  `Article` now renders `tabindex="0"` instead of `tabindex="-1"`, so each
  article is "focusable and included in the page Tab sequence" as the pattern
  requires. Previously Tab skipped the feed entirely, which meant `Feed`'s Page
  Down / Page Up handling — correct in itself — acted on elements no
  keyboard-only user could reach.

  `Feed` now implements `Ctrl+Home` and `Ctrl+End`, which move focus to the
  focusable element before and after the feed. These were not merely missing:
  the handler read `event.key` without `ctrlKey`, so `Ctrl+Home` was treated as
  a bare `Home` and moved focus to the first article, actively doing the wrong
  thing rather than declining to act. Bare `Home`/`End` keep their first/last
  article behaviour as a documented extension, and no longer swallow the Control
  variants. Combinations that belong to the browser or the OS — `Alt`, `Meta`,
  and `Ctrl+Shift` — are left alone.

  **Consumers who snapshot rendered DOM will see `tabindex` change on every
  article,** and a feed's articles now appear in the page tab order. That is the
  specified behaviour, and `Ctrl+End` is the documented shortcut past a feed a
  user would otherwise Tab through one article at a time.

- **`NonModalDialog` no longer swallows a child's Escape.** A nested widget that
  handles Escape itself — a combobox closing its listbox, say — had the key
  taken by the dialog first and closed the whole dialog instead.
- **Toolchain configs load again.** `commitlint.config.js` and
  `eslint.config.js` used `export default` in a package with no top-level
  `"type": "module"`. commitlint could not load its config at all: it fell back
  to an empty ruleset and then rejected **every** commit message, including
  valid conventional ones, so the `commit-msg` hook had to be bypassed with
  `--no-verify` on every commit. Both are now `.mjs` (#176).
- **`npm run check` survives a demo build.** `demos-dist/` — the `demos:build`
  output — was in neither `.gitignore` nor the ESLint `ignores`, so minified
  Vite bundles were linted as source and the gate went red with 857 errors as
  soon as anyone built the demos. It is now ignored by both (#177).
- **Workflow actions are pinned to commit SHAs**, with the version each SHA
  represents recorded alongside it. An unpinned branch or floating tag on a
  third-party action runs whatever that ref points at today with the
  repository's `GITHUB_TOKEN` — the shape of the `tj-actions/changed-files` and
  `trivy-action` compromises. `GITHUB_TOKEN` is also now scoped to
  `contents: read` by default.
- **Scheduled workflows removed.** The docs and security checks now run on pull
  requests, where a new finding blocks the change that introduced it, instead of
  on a timer where a failure is attributable to nobody (#127).
- **Demo server hardening.** It binds both IP stacks rather than IPv4 only, and
  `APG_DEMO_PORT` is validated as decimal digits instead of being passed through
  unchecked.
- **`.nvmrc` and `.node-version` agree with `engines`.** They pinned Node 20
  while `engines` required `>=22.13.0`, so `nvm use && npm ci` failed on a fresh
  checkout.

### Added

- **Demo server and 23 APG pattern demo pages** (#141). `npm run serve` starts a
  Vite server over `demos/`, one page per pattern, rendering each component the
  way a consumer would rather than through Storybook's harness — so a pattern
  can be exercised without a Storybook build. `npm run demos:build` produces a
  static bundle; `APG_DEMO_PORT` sets the port.
- **`NonModalDialog` component.** An accessible non-modal dialog:
  `role="dialog"` with `aria-modal="false"` set explicitly, no focus trap, and
  no blocking backdrop, so focus can leave the dialog without closing it and the
  rest of the page stays interactive. Escape closes it only while focus is
  inside, and focus returns to the invoking element on close.

  The APG publishes no non-modal dialog example — the normative statements live
  in the About section of the Dialog (Modal) pattern — so this fills a gap that
  had no reference implementation to test against. `AFixt/apg-usecases`
  previously pointed its whole `dialog-non-modal/` directory at the **modal**
  datepicker fixture, where 3 of its 8 use cases failed by construction
  (AFixt/apg-usecases#69). The `*Bare` stories here are the intended target.

## [2.0.0] — 2026-08-03

### Fixed

- **Package no longer requires `react-router-dom`.** `Link` and `Breadcrumb`
  imported it at the top level, so the built bundle did
  `require('react-router-dom')` unconditionally and importing `@afixt/apg-react`
  threw `Cannot find module 'react-router-dom'` for anyone who had not installed
  a router — despite the package declaring the dependency as optional. Both
  components now render a plain `<a href>` by default and the library has no
  router dependency at all. Affected 1.2.0 and 1.3.0.
- **`package.json` is now reachable via the `exports` map**
  (`"./package.json"`), which some tooling reads directly.
- **`Link` now invokes `onClick` for pointer activation.** The handler was only
  called from the keydown handler on Enter and was never attached to the
  rendered element, so keyboard users got the callback and mouse users did not.
  `onClick` is now attached to both the injected `linkComponent` and the
  plain-anchor fallback. The Enter special case was removed at the same time:
  native anchors already synthesise a click from Enter, so keeping both paths
  would have fired the callback twice in a real browser.
- **`Link` no longer intercepts Shift+F10.** The component cancelled the keydown
  without implementing anything, so the only possible effect was suppressing the
  browser's native context menu — the keyboard equivalent of right-click. `Link`
  now adds no keyboard handling at all; focus, Enter activation, and the context
  menu all come from the underlying anchor.
- **`Link` no longer discards a consumer's `onKeyDown`.** It was overwritten by
  the component's own handler, despite the documented contract that extra props
  are forwarded verbatim. With the internal handler gone, `onKeyDown` reaches
  the anchor like any other prop.
- **`linkComponent={null}` now forces a plain anchor.** The prop was typed to
  accept `null`, but the resolution used `??`, so an explicit `null` fell
  through to the provider and there was no way to opt a single link out of a
  router. Omitting the prop still defers to the provider.
- **`Link` and `Breadcrumb` no longer render `href=""`.** A `to` that flattens
  to an empty string now falls back to `'#'`; `href=""` resolves to the current
  page, which is a silently wrong link rather than an obviously inert one.
- **`Link`'s styles now actually apply.** Every rule in `Link.css` was scoped to
  `a[role='link']`, but the component renders a native `<a href>` whose `link`
  role is implicit, so the attribute selector never matched and the whole
  stylesheet was inert — in both the old react-router path and the current
  plain-anchor one. The component now adds a `link` class and the stylesheet
  targets that. There was no accessibility regression, because the unmatched
  `outline: none` left the browser's default focus ring standing, but the
  intended `--apg-focus-ring` never rendered. Restoring the match required a
  class rather than an explicit `role="link"`, which was removed as redundant
  ARIA in 1.2.0 and stays removed.
- **Focus indicators are visible again in forced-colors mode.** 25 of the 26
  component stylesheets removed the focus outline and drew a `box-shadow` ring
  instead. Forced colors (Windows High Contrast Mode) suppresses `box-shadow`
  outright, and the `outline: none` beside it had already removed the UA ring
  that would have covered for it — so focusing any of these components in WHCM
  showed no indicator at all. A WCAG 2.2 2.4.7 Focus Visible (A) failure.
  `MenuButton`'s menu items and `Menubar`'s were worse still: they carry no
  focus shadow at all and signalled focus purely by swapping background and text
  colour, which forced colors also overrides. Every one of the 33 outline
  removals now has a `@media (forced-colors: active)` rule restoring a real
  outline.
- **`Article`'s styles now actually apply.** Every rule in `Article.css` targets
  a `.article` class and the component rendered a bare `<article>` with no
  className, so the whole stylesheet was inert — as was the `.feed .article`
  half of `Feed.css`, meaning articles inside a `Feed` rendered with no border,
  padding, background or shadow. Same defect `Link` had, above. The component
  now renders the class.
- **Reduced-motion preferences are now honoured.** Every
  `@media (prefers-reduced-motion: reduce)` block in the library was written
  immediately above the rule it was meant to override. A media query adds no
  specificity, so at equal specificity the later rule won on source order and
  the opt-out did nothing: users who asked for reduced motion still got every
  transition, and the indeterminate `Progressbar` kept looping. All 33 blocks
  now follow the rules they override. Transitions on transforms that encode
  state — the `Carousel`'s slide position, the `Disclosure` chevron, the
  `ModalDialog` entry offset, the `RadioGroup` dot, the `Switch` knob — are
  suppressed without removing the transform itself, so those state changes
  become instant rather than breaking.

### Added

- **`LinkComponentProvider`** — supplies the component `Link` and `Breadcrumb`
  render links with, for client-side navigation. Both components also accept a
  `linkComponent` prop, which takes precedence over the provider. See the
  README's "Router integration" section.
- Regression test that packs the tarball and loads it in an isolated directory
  containing only `react` and `react-dom`, so the router dependency cannot creep
  back in unnoticed.

### Changed

- **`Link` renders with a `link` class.** This is a small public API addition:
  `.link` is the supported hook for overriding the component's styles. A
  `className` passed by a consumer is appended to it rather than replacing it,
  so passing one no longer needs to restate the component's own styles. Anyone
  whose stylesheet targets `a[role='link']` to override `Link` was overriding
  nothing — those rules never matched either — and should move to `.link`.
- **`Article` renders with an `article` class**, for the same reason and with
  the same consequence: `.article` is the supported hook for overriding its
  styles. Note that this makes `Article.css` and the `.feed .article` rules in
  `Feed.css` take effect for the first time, so articles will look different —
  they gain the border, padding, background and shadow those rules always
  intended. Anyone who styled `Article` by element selector to compensate for
  the missing styling should re-check their overrides.
- **Breaking for router users**: `Link` and `Breadcrumb` no longer use React
  Router automatically. Wrap your app in
  `<LinkComponentProvider value={RouterLink}>` (or pass `linkComponent`) to keep
  client-side navigation; otherwise these components now trigger full page
  loads.
- Removed the `peerDependenciesMeta` entry for `react-router-dom`. It is no
  longer a peer dependency in any form.
- `Link`'s `to` prop is typed as `string | { pathname?, search?, hash? }`
  instead of `string | object`. This matches React Router's `Partial<Path>`;
  arbitrary objects are now a type error.
- `Link`'s `onClick` is typed `(e: React.MouseEvent) => void` instead of
  `(e: React.MouseEvent | React.KeyboardEvent) => void`. It now always receives
  a click event, including when activation came from Enter.
- The shared link-resolution module moved from `components/internal/` to
  `components/_internal/`, matching the directory the project already used for
  internal helpers. Import paths in the public API are unchanged —
  `LinkComponentProvider` and its types are still exported from the package
  root.

## [1.3.0] — 2026-07-30

### Fixed

- **AlertDialog / ModalDialog**: Tab no longer escapes the dialog. The focus
  trap was driven by `focus` events, which never fire when Tab moves focus to
  `document.body` — the browser's fallback when there is nothing focusable after
  the dialog. Both dialogs now handle Tab in `keydown` and cycle focus through
  their focusable descendants via a shared `cycleFocusInDialog` helper
  (`components/_internal/dialog-focus.ts`).
- **AlertDialog / ModalDialog**: Closing now reliably returns focus to the
  invoking element. The focus trap was still active during close and pulled
  focus straight back into the dialog; it is now suppressed for the duration of
  the close.

### Added

- **Use-case suite**: 174 `.uc.yaml` files under `usecases/`, one discrete user
  interaction per file, written in the `@afixt/usecase-runner` DSL and targeting
  each component's Storybook story. Run via the runner (which generates
  Playwright specs) rather than Jest.
- **Lint, format, and typecheck infrastructure**: ESLint 9 flat config
  (`eslint.config.js`), Prettier, Stylelint, `markdownlint-cli2`, commitlint,
  Husky hooks, lint-staged, jscpd duplicate detection, size-limit budgets, and a
  production license allowlist. New scripts include `typecheck`, `lint`,
  `format`, `format:check`, `stylelint`, `dupes`, `size`, `license:check`,
  `check`, and `check:all`.
- **Security scanning**: TruffleHog (verified secrets only), OSV-Scanner,
  Semgrep, and `npm audit --omit=dev --audit-level=high`, wired into a new
  scheduled `security.yml` workflow and a TruffleHog job in CI. A scheduled
  `docs.yml` workflow runs a Lychee link check over the Markdown.
- **Architecture Decision Records**: `docs/adr/0001`–`0008` record the tooling
  decisions taken here (Jest over Vitest, Puppeteer over Playwright, Rollup for
  the library build, the accessibility assertion strategy, ESLint rule
  calibration, security scan placement, and the deferred release workflow),
  alongside `docs/templates/` and `scripts/bootstrap.sh`.
- **JSDoc on every component**, with `jsdoc/require-jsdoc` re-enabled to keep it
  that way.

### Changed

- **Node ≥ 22.13.0 is now required** (`engines.node`). The CI matrix moved from
  Node 18 + 20 to Node 22 + 24.
- **Stricter TypeScript**: `noUncheckedIndexedAccess`,
  `exactOptionalPropertyTypes`, `noImplicitOverride`,
  `noFallthroughCasesInSwitch`, `noImplicitReturns`, `noUnusedLocals`,
  `noUnusedParameters`, `isolatedModules`, `allowUnreachableCode: false`, and
  `allowUnusedLabels: false`. `components/**/*.ts` and `types/**/*.d.ts` are now
  included in the program.
- **axe-core removed and blocked.** `eslint-plugin-jsx-a11y` — the sole source
  of axe-core in the dependency tree — was removed and stripped from the ESLint
  config, and `package.json` now declares an override redirecting `axe-core` to
  an empty package so it cannot reappear transitively.
- Dependency upgrades (all dev-only): `react-router-dom` 6 → 7, Jest 29 → 30,
  `jest-environment-jsdom` 29 → 30, `@testing-library/react` 14 → 16, Puppeteer
  21 → 24, and `@rollup/plugin-commonjs` 26 → 29. Removed the unused
  `@rollup/plugin-babel` and `eslint-plugin-n`.
- The whole source tree was reformatted by Prettier (single quotes, 100-column
  wrap) and organised by `prettier-plugin-organize-imports`. Component behaviour
  is unchanged apart from the dialog fixes above; snapshots were updated to
  match.
- CI now runs typecheck, ESLint, Stylelint, Prettier, markdownlint, jscpd, the
  license allowlist, and `npm audit` before the test steps. Markdown linting is
  no longer `continue-on-error`. The obsolete `node.js.yml` workflow was
  removed.
- Dependabot version updates were disabled (`dependabot.yml` removed).

## [1.2.0] — 2026-04-16

### Fixed

- **AlertDialog**: Added focus trap, focus return to invoking element, initial
  focus on close button, unique IDs via `useId()`.
- **Button**: Removed redundant `role="button"` and `aria-disabled` on native
  `<button>`; replaced hardcoded `aria-haspopup` with configurable
  `ariaHaspopup` prop.
- **Carousel**: Added required `ariaLabel` prop; replaced `disabled` selector
  buttons with `aria-current="true"` (preserves focus); DOM order now matches
  visual order.
- **Disclosure**: Unique content IDs via `useId()` (was hardcoded, broke with
  multiple instances).
- **Feed**: Now passes `ariaPosinset`/`ariaSetsize` to Article children; added
  `ariaLabel` prop.
- **Link**: Removed redundant `role="link"` and `tabIndex={0}` on native `<a>`.

### Changed

- **ModalDialog**: Renamed `ariaLabel` prop to `ariaLabelledby` (it accepts an
  element ID, not a label string). **Breaking** for consumers who used
  `ariaLabel` — rename to `ariaLabelledby`.
- **Switch**: Replaced `<label>` wrapper with `<span id>` + `aria-labelledby` on
  the switch.
- **CheckboxGroup**: Unique group label IDs via `useId()`.
- **MenuButton**: Menu popup uses `aria-labelledby` referencing the trigger
  button.
- **Menubar**: Submenus use `aria-labelledby` referencing their parent bar item.
- **Combobox**: Popup listbox gets `aria-labelledby` referencing the input.
- **Tabs**: Bootstrap 5 nav-tabs styling.
- **TreeView / TreeGrid**: Larger chevron carets.

## [1.1.0] — 2026-04-16

### Changed

- **TypeScript conversion**: All 31 components rewritten from `.jsx` + PropTypes
  to `.tsx` with native TypeScript interfaces. Barrel file renamed `index.js` →
  `index.ts`. Rollup now generates `.d.ts` declarations from source via
  `@rollup/plugin-typescript` (replaces the hand-written `index.d.ts`).
  `prop-types` is no longer a runtime dependency.

### Added

- **i18n support**: Components with hardcoded user-facing strings now accept an
  optional `labels` prop to override any string for translation. Affected: Alert
  (`dismiss`), Breadcrumb (`nav` + standalone `navLabel` prop), Carousel
  (`previousSlide`, `nextSlide`, `pauseRotation`, `startRotation`,
  `selectSlide`), ModalDialog (`closeDialog`), Spinbutton (`increaseValue`,
  `decreaseValue`). English defaults preserved when `labels` is omitted.

## [1.0.0] — 2026-04-15

### Added

- **31 components** covering the full WAI-ARIA Authoring Practices Guide pattern
  catalog: Accordion, Alert, AlertDialog, Article, Breadcrumb, Button, Carousel,
  Checkbox, CheckboxGroup, Combobox (`none` / `list` / `both` variants),
  Disclosure, Feed, Grid, Link, Listbox (single + multi-select), MenuButton,
  Menubar, Meter, ModalDialog, Progressbar, RadioGroup, Slider,
  SliderMultiThumb, Spinbutton, Switch, Tabs (automatic + manual activation,
  horizontal + vertical), Textbox, Toolbar, Tooltip, TreeGrid, TreeView.
- **Bootstrap-inspired design tokens** in `variables.css` — colors, spacing,
  radii, typography, focus ring, shadows, z-index layers. Every visual choice is
  token-driven and overridable.
- **TypeScript declarations** (hand-written `index.d.ts`, later replaced by
  auto-generated declarations in v1.1.0).
- **295 unit tests** across 32 suites (~92% statement coverage).
- **37 accessibility-contract tests** built on a hand-rolled, zero-dependency
  ARIA DOM assertion helper.
- **End-to-end tests** driving real Chromium via Puppeteer against a built
  Storybook, covering accessible-name resolution, `aria-*` id resolution,
  boolean-attribute grammar, and Tab reachability.
- **Storybook** with `play` functions on every story (populates the Interactions
  panel).

### Notes

- No external accessibility libraries are used (no `axe-core`, no `jest-axe`, no
  `addon-a11y`). Every accessibility assertion in this codebase is implemented
  from first principles against the DOM.
- Peer dependency on `react-router-dom` is optional and only required for `Link`
  and `Breadcrumb`.
