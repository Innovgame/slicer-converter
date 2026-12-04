# Changelog

This changelog records changes that matter to users and maintainers. Versions correspond to repository tags such as `v0.2.0`.
The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and releases follow [Semantic Versioning 2.0.0](https://semver.org/).

<a id="unreleased"></a>

## [Unreleased]

<a id="version-020"></a>

## [0.2.0] - 2026-12-04

### Added

- Click the empty slice preview or press `Enter` or `Space` while it has focus to open the shared file picker. The preview has its own accessible label and hover and focus styles. A tap opens the picker once on mobile.
- Click the version badge in the desktop header or mobile settings to show or hide the first eight characters of the build commit. Vite receives the checked-out commit or an explicit CI value through `VITE_BUILD_COMMIT`.
- The bundled Michroma display font is available offline for layer counts, zoom percentages, and conversion progress, with a CJK fallback. Its OFL license is included in `apps/slicer-app/public/licenses/Michroma-OFL.txt`.
- The layer viewport draws a 1 px build-plate outline that repaints when the theme changes while preserving edge pixels and the current zoom.

### Changed

- Redesigned the desktop, tablet, and mobile workbench with a dotted tray, frosted controls, and tiles around an optical darkroom preview. The workbench uses Signal Orange (`#F26A2E`) throughout, with circular and capsule controls and a compact export panel. In light mode, the slice viewport and thumbnail bay retain dark surfaces.
- Moved the viewport zoom controls into a floating capsule so the resolution, physical plate dimensions, and cursor pixel coordinates and grayscale value fit across the telemetry row at a 1280 px viewport width.
- Refined Z-axis rail spacing, status indicators with a semantic LED dot and neutral text, onboarding popovers, mobile navigation and drawers, and reduced-motion behavior in portrait and compact landscape (`667 × 375`) layouts.

### Fixed

- Importing a file on iOS, iPadOS, or macOS no longer greys out `.goo`, `.ctb`, and other slicer formats in the system file dialog.
- Layer preview wheel zoom combines consecutive redraws and reads cached grayscale values without synchronous Canvas readback.
- Opening large 8K files no longer freezes desktop or mobile layouts in React development builds while expanding preview grayscale data.
- Mobile settings no longer show file status at the top of the page. Returning to preview restores the status beside the file summary.
- Packed-package verification launches npm on Windows and validates the installed tarball in an isolated consumer.
- Aligned Rust dependencies on `zip` 9.7.0, `flate2` 1.1.11, `crc32fast` 1.5.5, `serde_json` 1.0.154, and `sha2` 0.11.1.
- Aligned React and React DOM at 19.3.1, Vitest and its V8 coverage provider at 5.0.5, and `@types/node` with Node 22. Updated Vite to 8.3.4, Playwright to 1.64.0, the Tailwind Vite plugin to 4.3.3, jsdom to 30.1.2, `@testing-library/jest-dom` to 7.0.1, and `typescript-eslint` to 8.72.0.

<a id="version-0115"></a>

## [0.1.15] - 2026-10-12

### Added

- The test page header shows the published version beside the product name. On a phone, the links and toggles move below the name so both stay readable.
- A long source file name shows the full name on hover.

### Changed

- Mobile navigation, file and export drawers, layer controls, and preview tools share a floating frosted-glass style with light and dark themes.
- Mobile settings use iOS-style grouped lists and labeled segments for theme and language. Switching language keeps the settings page open.
- Mobile status appears beside the file summary on the header's second line and stays visible instead of fading out. Full status details remain available on tap.
- Preview zoom sits in one field with its percent unit. The layer rail and the layer number beside it are narrower.
- Mobile preference and onboarding tests follow the current navigation and segmented controls. Local temporary diagnostic scripts are excluded from lint checks.
- CLI tests use isolated temporary output directories. CI now requires the real benchmark fixture and includes a browser roundtrip smoke check.

### Fixed

- The layer slider stays centered in its rail on iPad and other touch-enabled tablets.
- Pixel grids stay aligned while zooming and dragging in mobile device emulation. Preview zoom now reaches 128×, and dragging presents complete frames without flicker.
- Anycubic Zip keeps bottom exposure and layer count in its active resin settings on export and import.
- Creality files are read in full before checksum validation, so large CXDLPv4 files open through the browser document API.
- Truncated CTB files and invalid layer ranges are rejected before conversion.
- Cancelling conversion stops pending dispatch and discards in-flight conversion workers before pool reuse.
- Opening files quickly keeps the latest selection and closes obsolete documents.
- Package initialization also prepares the Rust format catalog for file opening and target selection.

<a id="version-014"></a>

## [0.1.4] - 2026-10-10

### Added

- The test page header links to the repository, a bug report, and a feature request.
- The test page can switch between English and Chinese. The choice is saved in the browser.
- A first visit offers a tour of opening a file, inspecting layers, exporting, and sending feedback. The tour follows the selected language, can be dismissed, and can be replayed from the help button.

### Changed

- The test page uses a warm resin workbench. Source and export panels are marked, and export fields are grouped into output and target.
- The layer rail stays with the thumb while dragging, and the layer number can be typed.
- The README opens with install steps and the Release binary names.

<a id="version-013"></a>

## [0.1.3] - 2026-10-10

### Added

- Node can initialise the published package by reading the bundled wasm file. Browser loading still uses `fetch`.
- The package publishes to GitHub Packages as `@innovgame/slicer-converter`, and to npm as `slicer-converter` when `NPM_TOKEN` is set.

<a id="version-012"></a>

## [0.1.2] - 2026-10-10

### Added

- GitHub Discussions are enabled.
- Dependabot checks npm, Cargo, and GitHub Actions weekly.
- crates.io publishing is wired for tagged releases and waits for `CARGO_REGISTRY_TOKEN`.
- `@innovgame/slicer-converter` publishes built `dist` and `lib` artifacts to GitHub Packages.

<a id="version-011"></a>

## [0.1.1] - 2026-10-10

### Added

- Release assets add macOS Apple Silicon and `SHA256SUMS`. Intel macOS builds from source.
- `examples/sample.ctb` is a tiny file for a first CLI conversion.

### Changed

- Maintainer notes moved under `docs/internal/`.

<a id="version-010"></a>

## [0.1.0] - 2026-10-10

First public snapshot.

### Added

- The CLI, browser WebAssembly build, and test page share one Rust format registry.
- Import and export cover Chitubox CTB, CBDDLP, Photon, PHZ, FDG, PhotonS, and Zip; Elegoo GOO; Phrozen PRZ; Prusa SL1 and SL1S; Anycubic Photon Workshop and Anycubic Zip; Voxeldance VDT; and Creality CXDLPv4.
- Creality CXDLP v1, v2, and v3 are import-only.
- Browser conversion runs locally and does not need a backend.
- npm and crates.io packages are not published. Download the CLI from GitHub Releases and build the browser package from source.

[Unreleased]: https://github.com/Innovgame/slicer-converter/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/Innovgame/slicer-converter/compare/v0.1.15...v0.2.0
[0.1.15]: https://github.com/Innovgame/slicer-converter/compare/v0.1.4...v0.1.15
[0.1.4]: https://github.com/Innovgame/slicer-converter/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/Innovgame/slicer-converter/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/Innovgame/slicer-converter/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/Innovgame/slicer-converter/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Innovgame/slicer-converter/releases/tag/v0.1.0
