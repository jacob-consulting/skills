# Changelog

All notable changes to the `gsd-cli` plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The plugin version is independent of the `gsd-cli` tool it works with.

## [Unreleased]

### Changed
- Link to gsd-cli at its new address, `jacob-consulting/gsd-cli`, including the release wheel for the `tui` extra.

## [0.12.0] — 2026-12-15

### Changed
- Require gsd-cli 4.0.0 or later, which keeps all its project files in `.gsd-cli/`: the policy is `.gsd-cli/policy.json`, the tracked defaults `.gsd-cli/config.default.json`, the blueprint pages `.gsd-cli/docs/`, and the sync state, journal and lock `.gsd-cli/local/`. The skill now edits and names these paths.

### Added
- Explain the 3.x-layout error and offer `gsd-cli init`, which migrates the project, only with the user's consent.

## [0.11.0] — 2026-12-15

### Changed
- Require gsd-cli 3.2.1 or later, whose `gsd-cli tui` gives working install advice when the `tui` extra is missing.

### Fixed
- Tell users to add the `tui` extra from the gsd-cli release wheel; gsd-cli is not on PyPI, so `pipx install 'gsd-workflow-cli[tui]'` failed.

## [0.10.0] — 2026-12-15

### Changed
- Require gsd-cli 3.2.0 or later.

### Added
- Check whether the committed blueprint pages in `.gsd-cli/` are current with `gsd-cli docs --check --json`; writing them stays with the user.

## [0.9.0] — 2026-12-14

### Changed
- Require gsd-cli 3.1.2 or later, whose `gsd-cli tui` also follows OpenCode 2.x reviewers.

## [0.8.0] — 2026-12-14

### Changed
- Require gsd-cli 3.1.1 or later, whose starter policy requires GSD 1.25.0 or later.

## [0.7.0] — 2026-12-02

### Changed
- Require gsd-cli 3.1.0 or later. Point users who want to follow `/gsd-review` reviewers live, or reread past
  review runs and reviewers' session logs, to `gsd-cli tui`, which the skill never runs itself.

## [0.6.0] — 2026-11-24

### Changed
- Require gsd-cli 3.0.0 or later. Preview named runtime blueprints, explain model and effort sources,
  edit individual roles within a blueprint, and inspect project-local Claude agent definitions.
- Read version-two JSON and retain the original workflow and level details when explaining historical sessions.

## [0.5.0] — 2026-11-16

### Changed
- Require gsd-cli 2.1.5 or later, whose `init` accepts a `.planning/` directory without config, such as one
  created only by `gsd-map-codebase`. Troubleshooting covers the new `init` error.

## [0.4.0] — 2026-11-16

### Changed
- Require gsd-cli 2.1.4 or later. From now on every gsd-cli release is followed by a plugin release
  that requires it.

## [0.3.0] — 2026-11-16

### Changed
- Require gsd-cli 2.1.2 or later, which reports `NaN` and `Infinity` in configuration files as a
  `config` error instead of crashing. The troubleshooting table covers that error for every
  configuration file, not only the policy.

## [0.2.0] — 2026-11-16

### Changed
- Require gsd-cli 2.1.1 or later. The skill now probes with `gsd-cli --version` and stops when the
  installed release is older, instead of probing with `gsd-cli schema`.

## [0.1.0] — 2026-11-16

### Added
- Initial release.

[0.1.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.1.0
[0.2.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.2.0
[0.3.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.3.0
[0.4.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.4.0
[0.5.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.5.0
[0.6.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.6.0
[0.7.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.7.0
[0.8.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.8.0
[0.9.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.9.0
[0.10.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.10.0
[0.11.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.11.0
[0.12.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.12.0
