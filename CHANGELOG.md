# Changelog

All notable changes to the `jacob-consulting` marketplace are documented here — plugins added or
removed, and marketplace-level metadata. Each plugin keeps its own changelog under
`plugins/<name>/CHANGELOG.md`, versioned independently of this one.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.19.0] — 2026-12-15

### Changed
- The `gsd-cli` plugin is now at 0.12.0, which requires gsd-cli 4.0.0 or later.

## [1.18.0] — 2026-12-15

### Changed
- The `gsd-cli` plugin is now at 0.11.0, which requires gsd-cli 3.2.1 or later.

## [1.17.0] — 2026-12-15

### Changed
- The `gsd-cli` plugin is now at 0.10.0, which requires gsd-cli 3.2.0 or later.

## [1.16.0] — 2026-12-14

### Changed
- The `gsd-cli` plugin is now at 0.9.0, which requires gsd-cli 3.1.2 or later.

## [1.15.0] — 2026-12-14

### Changed
- The `gsd-cli` plugin is now at 0.8.0, which requires gsd-cli 3.1.1 or later.

## [1.14.0] — 2026-12-09

### Changed
- The `django-crud-views` plugin is now at `1.0.0-rc.1`: its version matches the django-crud-views package
  from 1.0 on (package `1.0.0rc1`). Same content as 0.18.1.
- Plugin and marketplace versions may carry a semver pre-release suffix (`X.Y.Z-rc.N`); `validate.py` accepts it
  and `release.sh` orders versions by semver precedence. See `RELEASING.md`.

## [1.13.0] — 2026-12-09

### Changed
- The `django-crud-views-extensions` plugin is now at 0.2.0 and covers package 0.5.0, which requires
  django-crud-views 1.0.0rc1.
- The `django-crud-views` plugin is now at 0.18.1 and points to the extensions skill for date/time pickers and
  type-ahead selects.

## [1.12.0] — 2026-12-09

### Changed
- The `django-crud-views` plugin is now at 0.18.0, which also covers the Tabler and CoreUI themes
  (`django-crud-views-tabler`, `django-crud-views-coreui`): using them, and the patterns for building a theme.

## [1.11.0] — 2026-12-09

### Changed
- The `django-crud-views` plugin is now at 0.17.0 and describes package 1.0.0rc1, with new references for
  buttons, bulk actions, manage pages and theming.

## [1.10.0] — 2026-12-02

### Changed
- The `gsd-cli` plugin is now at 0.7.0, which requires gsd-cli 3.1.0 or later and points to `gsd-cli tui`.

## [1.9.0] — 2026-11-24

### Changed
- The `gsd-cli` plugin is now at 0.6.0. It requires gsd-cli 3.0.0 or later and supports runtime blueprints.

## [1.8.0] — 2026-11-16

### Changed
- The `gsd-cli` plugin is now at 0.5.0, which requires gsd-cli 2.1.5 or later.

## [1.7.0] — 2026-11-16

### Changed
- The `gsd-cli` plugin is now at 0.4.0, which requires gsd-cli 2.1.4 or later.

## [1.6.0] — 2026-11-16

### Changed
- The `gsd-cli` plugin is now at 0.3.0, which requires gsd-cli 2.1.2 or later.

## [1.5.0] — 2026-11-16

### Changed
- The `gsd-cli` plugin is now at 0.2.0, which requires gsd-cli 2.1.1 or later and checks it with
  `gsd-cli --version`.

## [1.4.0] — 2026-11-16

### Added
- The `gsd-cli` plugin: inspect, explain and adjust gsd-cli workflow presets through its JSON output.

## [1.3.0] — 2026-10-19

### Added
- The `django-crud-views-extensions` plugin: date/time picker and type-ahead select widgets for
  django-crud-views.

## [1.2.0] — 2026-08-04

### Changed
- The `validate` workflow now uses `actions/checkout@v5` and `actions/setup-python@v6`. The
  previous pins were forced onto Node 24 with a deprecation warning, since Node 20 is no longer
  supported on GitHub Actions runners.

### Fixed
- `scripts/release.sh` no longer corrupts the changelog when it lacks a trailing newline; it now
  ensures a trailing newline before appending the `[X.Y.Z]:` link reference.
- `scripts/validate.py` now accepts a marketplace entry whose `source` is a `git-subdir` object
  (as documented in `README.md`) instead of hard-erroring on it. Local-directory checks are
  skipped for such entries, but the "no `version` key" check still applies to them; non-string,
  non-object sources are still a clean error.
- `RELEASING.md` documents the bootstrap flow for a new plugin's first release (0.1.0), which
  `scripts/release.sh` cannot cut, and lists the two steps its "What the release script does"
  section had omitted (re-running `validate.py` before committing, and printing the diff).

## [1.1.0] — 2026-08-04

### Added
- `scripts/validate.py` — checks manifests, changelogs, and skill frontmatter. Read-only.
- `scripts/release.sh` — bumps a version, rolls the changelog, commits, and tags. Never pushes.
- `RELEASING.md` documenting the version topology and the release procedure.
- A `validate` GitHub Actions workflow running the checker on pull requests and pushes to `main`.

### Changed
- `README.md` no longer instructs bumping the version in two files.

## [1.0.0] — 2026-08-04

First versioned release of the marketplace itself.

### Added
- `metadata.version` and this changelog, so the marketplace is versioned independently of the
  plugins it lists.

### Changed
- Plugin entries no longer carry a `version` field. A plugin's version lives solely in its own
  `.claude-plugin/plugin.json`. The previous arrangement required bumping two files in lockstep
  and had already drifted once.

[1.0.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.0.0
[1.1.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.1.0
[1.2.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.2.0
[1.3.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.3.0
[1.4.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.4.0
[1.5.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.5.0
[1.6.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.6.0
[1.7.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.7.0
[1.8.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.8.0
[1.9.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.9.0
[1.10.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.10.0
[1.11.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.11.0
[1.12.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.12.0
[1.13.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.13.0
[1.14.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.14.0
[1.15.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.15.0
[1.16.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.16.0
[1.17.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.17.0
[1.18.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.18.0
[1.19.0]: https://github.com/jacob-consulting/skills/releases/tag/marketplace--v1.19.0
