# jacob-consulting — Claude Code plugin marketplace

A [Claude Code](https://github.com/anthropics/claude-code) plugin marketplace of skills that
extend Claude with domain-specific knowledge and workflows.

## Install

Add this marketplace, then install the plugin:

```
/plugin marketplace add jacob-consulting/skills
/plugin install django-crud-views@jacob-consulting
/plugin install django-crud-views-extensions@jacob-consulting   # optional: the widget apps
/plugin install gsd-cli@jacob-consulting                         # optional: inspect and adjust gsd-cli blueprints
```

Then start a new Claude Code session. Update later with `/plugin update django-crud-views@jacob-consulting`.

> **Official directory** (pending review): once accepted into Anthropic's
> [`claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) marketplace,
> the plugin can also be installed without adding this marketplace first:
> ```
> /plugin install django-crud-views@claude-plugins-official
> ```
> Same plugin — pick whichever marketplace you already have added.

### Available plugins

| Plugin | Description |
|---|---|
| `django-crud-views` | Build Django CRUD interfaces with the django-crud-views package — ViewSets, tables, filters, forms, workflows, per-object permissions, and non-ORM resources. |
| `django-crud-views-extensions` | Form widgets for django-crud-views — a jQuery date/time picker and a server-backed, permission-aware type-ahead select for large model choice sets. |
| `gsd-cli` | Inspect, explain and adjust gsd-cli runtime blueprints — session and agent effort, shared reviewers, GSD version checks and session history — through gsd-cli's JSON output. |

## Repository structure

This repo *is* the marketplace. Its root `.claude-plugin/marketplace.json` lists the plugins;
each plugin lives under `plugins/` and bundles its skill(s) under its own `skills/` directory:

```
.claude-plugin/
  marketplace.json                     # lists all plugins
plugins/
  django-crud-views/                   # a plugin
    .claude-plugin/
      plugin.json                      # name, version, description, author
    skills/
      django-crud-views/               # the skill Claude loads
        SKILL.md                       # main skill file (required)
        references/                    # supporting reference files
```

## Adding a new plugin

1. Create `plugins/<name>/` with a `.claude-plugin/plugin.json`
   (`name`, `description`, `version`, `author`).
2. Put the skill under `plugins/<name>/skills/<skill-name>/SKILL.md` (plus any `references/`).
3. Add an entry to `plugins` in `.claude-plugin/marketplace.json` with a
   `source: "./plugins/<name>"` (a plugin in another repo can instead use a `git-subdir` source).
   Do **not** put a `version` in the entry — it belongs only in the plugin's own `plugin.json`.
4. Add a `plugins/<name>/CHANGELOG.md` with a section for the plugin's current version.
5. Run `python3 scripts/validate.py` to check all of the above, and see
   [RELEASING.md](RELEASING.md) for how to cut releases.

## Local development

To edit the skills and see changes live without reinstalling, symlink them from your checkout
into the user-level skill directories. Run this from the repo root:

```bash
for s in django-crud-views django-crud-views-extensions gsd-cli; do
  ln -sfn "$(pwd)/plugins/$s/skills/$s" ~/.claude/skills/$s   # Claude Code
  ln -sfn "$(pwd)/plugins/$s/skills/$s" ~/.agents/skills/$s   # Codex and OpenCode
done
```

| Tool | Reads skills from |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| OpenCode | `~/.claude/skills/` and `~/.agents/skills/` (no extra link needed) |

The links follow whatever is checked out, so switching branches changes what every tool loads.

**Avoid duplicates.** If a plugin from this marketplace is also installed, the skill shows up twice.
Remove or disable the plugin while you work from the links:

- Claude Code: `claude plugin uninstall <plugin>@jacob-consulting`
- Codex: set `enabled = false` under `[plugins."<plugin>@jacob-consulting"]` in `~/.codex/config.toml`

**Check what is loaded.** Restart the tool or start a new session to pick up changes, then:

- OpenCode: `opencode debug skill` lists every skill with the path it was loaded from.
- Codex: ask a new session to list its skills, e.g.
  `codex exec "List the names of every skill available to you, one per line."`
