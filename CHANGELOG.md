# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Native theme support via `color-scheme` so form controls, scrollbars, and
  browser UI follow the active light/dark theme.
- `accent-color` for checkboxes, radios, ranges, progress, and meter elements.
- `:focus-visible` styles for form controls and links.
- `prefers-reduced-motion` support to disable transitions when requested.
- `text-wrap: balance` for headings.
- Styling for `abbr[title]`, `figure`, and `figcaption`.
- `data-theme="light"` and `data-theme="dark"` support in the automatic build,
  including scoped themes on any container. `data-theme="auto"` (or removing the
  attribute) follows the system preference again.
- Light and dark `theme-color` metadata for the demo page.
- Proper `name`, `short_name`, and colors in `site.webmanifest`.
- `CHANGELOG.md` and a link to it from the README.
- Missing `rimraf` dev dependency so `yarn build` works on a fresh clone.
- GitHub Actions CI workflow that installs, checks formatting, builds the
  distribution and demo CSS, and verifies generated files are committed.
- `format:check` script for CI-friendly Prettier validation.
- Stylelint with `stylelint-config-recommended` for static CSS validation.
- Package metadata for publishers and CDNs: `style`, `unpkg`, `jsdelivr`,
  `exports`, `sideEffects`, `homepage`, and a corrected repository URL.

### Changed

- Reduced gzip size by ~30% while adding features:
  - `simpleaura.min.css`: 10.8 KB → 9.9 KB raw (gzip 3.7 KB → 2.6 KB)
  - `light.min.css`: 10.0 KB → 7.7 KB raw (gzip 3.6 KB → 2.4 KB)
  - `dark.min.css`: 10.2 KB → 7.7 KB raw (gzip 3.5 KB → 2.4 KB)
- Consolidated duplicate form-control, button, heading, and code rules.
- Replaced the large select-arrow SVG with a compact equivalent.
- Shortened the system font stack and removed `text-rendering`.
- Improved light-theme placeholder contrast to meet WCAG AA.
- Updated demo file-size labels to report gzip sizes.
- Updated `prettier-plugin-css-order` to a Prettier 3 compatible release.
- Disabled sourcemap generation in the build scripts.
- Updated the README demo link and documented `--button-base`.
- Excluded generated `docs/css` from Prettier so `yarn build` no longer
  reformats committed minified files.
- Bumped PostCSS to 8.5.x to satisfy the `postcss-scss` peer dependency.

### Removed

- Legacy Internet Explorer/Edge `-ms-*` rules and prefixes.
- `postcss-custom-properties` static fallbacks, which accounted for roughly
  1.4 KB per minified file. The default build now targets modern browsers with
  native CSS Custom Properties support. Users who need legacy output can replace
  `var()` references in the source before compiling.

### Fixed

- Build failing with `rimraf: command not found` on a clean checkout.
- `.map` files being emitted despite sourcemaps being disabled.
- Demo page linking to the old Water.css domain.

[Unreleased]: https://github.com/cedriking/simpleaura.css/compare/1.0.2...HEAD
