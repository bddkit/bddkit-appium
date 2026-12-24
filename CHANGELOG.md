# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.2](https://github.com/bddkit/bddkit-appium/compare/v0.4.1...v0.4.2) - 2026-12-20

### Fixed

- *(deps)* update crates with RustSec advisories or yanked versions

### Other

- fill the README gaps from the bddkit.dev rewrite ([#26](https://github.com/bddkit/bddkit-appium/pull/26))
- check dependencies with cargo deny

## [0.4.1](https://github.com/bddkit/bddkit-appium/compare/v0.4.0...v0.4.1) - 2026-11-29

### Added

- mark the negative assertion step

### Other

- test against the released bddkit 0.6.1
- add a docker-compose.yml with an Android emulator and Appium for the examples ([#22](https://github.com/bddkit/bddkit-appium/pull/22))
- describe the plugin as of bddkit 0.5.0

## [0.4.0](https://github.com/bddkit/bddkit-appium/compare/v0.3.0...v0.4.0) - 2026-11-09

### Added

- [**breaking**] move to plugin ABI 4

### Other

- cite only what the plugin contract says in a SAFETY comment
- enforce the code health limits in Clippy and CI
- add CLAUDE.md for coding agents

## [0.3.0](https://github.com/bddkit/bddkit-appium/compare/v0.2.1...v0.3.0) - 2026-10-30

### Added

- [**breaking**] plugin ABI 3 (bddkit/bddkit#173)

## [0.2.1](https://github.com/bddkit/bddkit-appium/compare/v0.2.0...v0.2.1) - 2026-10-16

### Added

- publish bddkit-plugin.json with every release (bddkit/bddkit-appium#5)

## [0.2.0](https://github.com/bddkit/bddkit-appium/compare/v0.1.0...v0.2.0) - 2026-10-13

### Added

- [**breaking**] speak plugin ABI 2 (bddkit/bddkit#90)
