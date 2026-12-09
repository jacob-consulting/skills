# Releasing

Two things in this repo are versioned, on their own schedules.

| Thing | Version lives in | Changelog | Tag |
|---|---|---|---|
| A plugin | `plugins/<name>/.claude-plugin/plugin.json` → `version` | `plugins/<name>/CHANGELOG.md` | `<name>--vX.Y.Z` |
| The marketplace | `.claude-plugin/marketplace.json` → `metadata.version` | `CHANGELOG.md` | `marketplace--vX.Y.Z` |

A plugin release does not bump the marketplace version, and vice versa.

**Versions are semver**: `X.Y.Z`, or a pre-release `X.Y.Z-<id>` such as `1.0.0-rc.1` (no build metadata).
A pre-release sorts below its release (`0.18.1` < `1.0.0-rc.1` < `1.0.0-rc.2` < `1.0.0`), and `release.sh`
compares by semver precedence, so it accepts each of these steps in order and refuses to go back.

**Most plugin versions are independent of what they document.** One exception: from 1.0 on, the
`django-crud-views` plugin's version **matches the django-crud-views package version**, written the semver
way. Package `1.0.0rc1` (PEP 440) is plugin `1.0.0-rc.1`, `1.0.0rc2` is `1.0.0-rc.2`, `1.0.0` is `1.0.0`.
A skill-only fix between package releases bumps the patch digit after the final release (`1.0.1` documents
package `1.0.x`); during the rc period it waits for the next rc unless it can't, in which case append a
further identifier (`1.0.0-rc.1.1`). See jacob-consulting/skills#3.

**A plugin's version appears in exactly one file.** Plugin entries in `marketplace.json` carry no
`version` key — `scripts/validate.py` fails if one appears. This mirrors Anthropic's
`claude-plugins-official` marketplace, whose plugin entries are versionless.

## First release of a new plugin

`scripts/release.sh` cannot cut a new plugin's `0.1.0`: its preflight runs `validate.py`, which
requires the changelog to already document the version currently in `plugin.json` — true only
once a version has already shipped. So the first release of a new plugin is hand-built, then
`release.sh` takes over from the **second** release onward.

1. Write the starting version (e.g. `0.1.0`) into `plugins/<name>/.claude-plugin/plugin.json`.
2. Write the matching section into `plugins/<name>/CHANGELOG.md` by hand — the em dash + date
   heading, plus the `[X.Y.Z]:` link reference at the bottom:

   ```
   ## [0.1.0] — 2026-08-04

   ### Added
   - Initial release.

   [0.1.0]: https://github.com/jacob-consulting/skills/releases/tag/<name>--v0.1.0
   ```

3. Run `python3 scripts/validate.py` and fix anything it flags.
4. Commit: `git commit -m "release(<name>): v0.1.0"`.
5. Tag by hand — `release.sh` isn't involved yet, so nothing creates the tag for you:

   ```bash
   git tag -a <name>--v0.1.0 -m "<name> v0.1.0"
   ```

6. Publish: `git push origin <branch> --follow-tags`.

## Cutting a release

Write what changed into the `## [Unreleased]` section of the relevant changelog as you work, then:

```bash
scripts/release.sh <target> <version> --dry-run   # inspect the diff
scripts/release.sh <target> <version>             # commit and tag
git push origin <branch> --follow-tags            # publish
```

`<target>` is a plugin name or the literal `marketplace`. For example:

```bash
scripts/release.sh django-crud-views 0.3.0 --dry-run
scripts/release.sh marketplace 1.1.0 --dry-run
```

**Always dry-run first.** There is no test suite for the release script; the dry run is the
verification step. It applies every change, prints the exact diff, then reverts — so what you
review is what you would have committed.

The script refuses to run unless the working tree is clean, `validate.py` passes, the new version
is greater than the current one, the tag is free, and the changelog has unreleased content. It
does not care which branch you are on. It never pushes.

## What the release script does

1. Rewrites the version in the manifest.
2. Turns `## [Unreleased]` into `## [X.Y.Z] — <today>` and opens a fresh empty `## [Unreleased]`.
3. Appends the `[X.Y.Z]:` link reference pointing at the release tag.
4. Re-runs `python3 scripts/validate.py` to confirm the mutation left the repo valid.
5. Prints the diff of the manifest and changelog.
6. Commits as `release(<target>): v<version>` and creates an annotated tag.
7. Prints the push command and stops.

## What CI checks

`.github/workflows/validate.yml` runs `scripts/validate.py` on every pull request and every push
to `main`. It verifies that:

- every `plugin.json` parses and has a `name`, `description`, and semver `version` (pre-releases allowed)
- every marketplace entry resolves to a real plugin directory, its name matches that plugin's
  manifest, and it carries no `version` key
- every plugin on disk is listed in the marketplace
- each changelog has a section for the version currently shipping
- `metadata.version` is semver (pre-releases allowed) and the root changelog documents it
- every `SKILL.md` has valid YAML frontmatter with a `name` and a `description` of at most 1024
  characters

Run it locally the same way CI does:

```bash
pip install pyyaml      # once
python3 scripts/validate.py
```

## Recovering from drift

`validate.py` names the file and the problem for anything it can detect. Two things it cannot see,
because they live in git rather than in a file:

- **A release that was never tagged.** Compare `git tag --list` against the changelog headings.
  Tag the commit where the version actually landed: `git tag -a <name>--vX.Y.Z <sha> -m "..."`.
- **A tag that was never pushed.** `git push origin --follow-tags` pushes tags reachable from the
  branch you are pushing; a tag on an older commit needs `git push origin <tag>` explicitly.
