# Changelog

All notable changes to the `django-crud-views-extensions` plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The plugin version is independent of the `django-crud-views-extensions` package it documents; per-feature
`Available since X.Y.Z` markers in the skill track the package's release history.

## [Unreleased]

## [0.2.0] — 2026-12-09

### Changed
- Package 0.5.0: requires django-crud-views ≥ 1.0.0rc1 (was ≥ 0.29); the requirements line says which package
  version needs which floor, and the 0.29.4 formset-row qualifiers are gone. The install section notes that the
  pre-release pin needs no `--pre` and that the widget API is unchanged.
- New Common Mistakes row for upgrading to 0.5.0: what rc1 breaks in the project (ancestor policy for custom
  nested actions, modal-size tokens, `django-bootstrap5` no longer pulled in), routed to the django-crud-views skill.
  The description mentions the upgrade.

### Added
- Package 0.4.0: typeahead skins read `--cv-*` CSS tokens with hard fallbacks; the Skins reference lists them.

## [0.1.1] — 2026-10-18

### Added
- Package 0.3.3: pickers and typeaheads initialise in formset rows added after page load (django-crud-views
  ≥ 0.29.4 `cv:formset:row-added`). The Common Mistakes row about "new formset rows stay inert" now applies only
  to content added by your own JavaScript, plus a new row for older versions.

## [0.1.0] — 2026-10-16

### Added
- Initial release, covering package 0.3.2: `crud_views_widget_datetimepicker` (widgets, locale-following
  formats, settings, vendored mode, django-pipeline, system checks) and `crud_views_widget_typeahead` (lookups,
  `bind()`, fields and filters, text and select-popup widgets, endpoint, security model, skins, django-pipeline).

[0.1.0]: https://github.com/jacob-consulting/skills/releases/tag/django-crud-views-extensions--v0.1.0
[0.1.1]: https://github.com/jacob-consulting/skills/releases/tag/django-crud-views-extensions--v0.1.1
[0.2.0]: https://github.com/jacob-consulting/skills/releases/tag/django-crud-views-extensions--v0.2.0
