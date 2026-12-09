# Changelog

Based on [Keep a Changelog](https://keepachangelog.com).

<!--
Templates:

    ## [Unreleased]

    ### Added

    ### Changed

    ### Fixed

    ### Removed

    ## [X.Y.Z] - 1970-01-01

    ### Added

    ### Changed

    ### Fixed

    ### Removed
-->

## [Unreleased]

## [0.2.0] - 2026-12-08

### Added

- New `apiKey` option for `createExplabsExtension()` — a literal, `$ENV_VAR` reference or `!command` secret lookup, used when `auth.json` has no `explabs` entry
- Read the API key from pi's `auth.json` (`explabs` entry), supporting literals, `$ENV_VAR` references and `!command` secret lookups, with `EXPLABS_API_KEY` as a fallback

### Changed

- The npm package is now `pi-explabs` instead of `@joeljuca/pi-explabs` — install it with `pi install npm:pi-explabs`
- `/login explabs` now points at `auth.json` and `EXPLABS_API_KEY`
- The `/models` fetch now uses the credential pi resolved, runs once per refresh (it used to run twice), and only runs on pi's network pass — it's skipped when no API key is configured

### Fixed

- The model catalog is no longer cleared when pi runs its offline refresh pass, which broke restoring `explabs` models at startup; the fetched catalog is now persisted and restored from it

### Removed

## [0.1.0] - 2026-09-09

### Added

- First release

[Unreleased]: https://github.com/joeljuca/pi-explabs/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/joeljuca/pi-explabs/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/joeljuca/pi-explabs/releases/tag/v0.1.0
