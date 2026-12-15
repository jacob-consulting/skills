# gsd-cli (Claude Code plugin)

A Claude Code skill for [gsd-cli](https://github.com/alexander-jacob/gsd-cli-repo-bootstrap), the launcher that opens Claude or
Codex with project-owned runtime blueprints. The skill works through gsd-cli's `--json` output, so it never
parses text meant for a terminal. It lets Claude:

- show and explain a project's settings and `.gsd-cli/policy.json`;
- run the GSD version checks and triage a failure;
- explain why an agent resolves to a given model and effort for a named blueprint;
- preview project-local Claude agent definitions and explain their effort evidence;
- answer questions about recent sessions, such as which model a session or subagent actually ran;
- make guided, confirmed edits to `.gsd-cli/policy.json`, validated by gsd-cli itself.

## Requirement

gsd-cli 4.0.0 or later. Each release of this plugin requires the gsd-cli release it was published with, so the
skill always works against the current gsd-cli. The skill probes with
`gsd-cli --version` and stops if the command fails or reports an older version, rather than parsing text from an
older release.

## Install

```
/plugin marketplace add jacob-consulting/skills
/plugin install gsd-cli@jacob-consulting
```

Start a new Claude Code session afterwards. The skill loads automatically when you ask about gsd-cli (see the
skill's `description` for the full trigger list).

## Example prompts

- "Which model will the planner use in `claude high`, and why?"
- "Is my GSD install new enough for this project?"
- "Give gsd-code-fixer low effort only in my high Codex blueprint."

## What it will not do

- Launch a session. It gives you the `gsd-cli <runtime> <blueprint>` command to run yourself.
- Modify global agent files, including GSD's effort sync. It shows the project-local file action for each covered Claude role.
- Commit. Policy edits are shown as a diff and left in your working tree.

## What's inside

| Component | Count |
|---|---|
| Skills | 1 — `gsd-cli` |
| Agents / Hooks / MCP servers | 0 |

The skill lives at [`skills/gsd-cli/SKILL.md`](skills/gsd-cli/SKILL.md) with references under
`skills/gsd-cli/references/`.

## Author

Alexander Jacob — <alexander.jacob@jacob-consulting.de>
