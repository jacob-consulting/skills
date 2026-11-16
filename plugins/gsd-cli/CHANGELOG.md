# Changelog

All notable changes to the `gsd-cli` plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The plugin version is independent of the `gsd-cli` tool it works with.

## [Unreleased]

## [0.2.0] — 2026-11-16

### Changed
- Require gsd-cli 2.1.1 or later. The skill now probes with `gsd-cli --version` and stops when the
  installed release is older, instead of probing with `gsd-cli schema`.

## [0.1.0] — 2026-11-16

### Added
- Initial release.

[0.1.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.1.0
[0.2.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.2.0
