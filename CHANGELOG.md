# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-27

### Changed

- Removed the `engines.node` constraint from `package.json` so downstream consumers do not receive Node.js version warnings for a browser-only library.
- Widened the `animejs` dependency range from `^4.5.0` to `^4.0.0 || ^5.0.0` to support both Anime.js v4 and v5 without forcing duplicate installs.
- Updated `packageManager` to `pnpm@12.31.0` and upgraded root and `docs` workspace dependencies (`@biomejs/biome`, `typescript`, `astro`, `@astrojs/check`, `@playwright/test`, `@types/node`, and `shiki`).
- Updated local development requirements in `README.md` and `AGENTS.md` to Node.js `>=26.13.0` and `pnpm@12.31.0`.

## [1.0.0] - 2026-10-12

### Added

- Added the initial release of `shoka-fireworks` for click-triggered canvas firework effects in browser pages.
- Added validation that throws a `RangeError` when `colors` is empty.
- Added the Astro documentation site with an interactive playground, Playwright browser tests, and five locales (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`).
