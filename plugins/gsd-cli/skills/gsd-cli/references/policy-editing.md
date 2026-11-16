# Editing gsd-cli.config.json

Read this before any policy edit. The edit loop (confirm, edit, `gsd-cli policy --json`, diff, preview) is in
SKILL.md; this file holds the structure, the invariants and the recipes. Edit only `gsd-cli.config.json`: never the
generated `.planning/config.json`, which the launcher overwrites, and never `.planning/config.default.json`. Other GSD
settings are changed by the user through GSD.

## Top-level keys

All of these are required. Unknown top-level keys are rejected (so no `$schema`).

| Key | Controls |
|---|---|
| `schema_version` | Must be `1` |
| `gsd` | `min_version`: the lowest GSD release a launch accepts |
| `runtimes` | For `claude` and `codex`, each of `low`, `medium`, `high`: `session_model`, `agent_model`, `session_effort` |
| `phase_defaults` | Level for each phase: `planning`, `discuss`, `research`, `execution`, `verification` |
| `agent_levels` | Pins an individual agent (`gsd-...`) to a runtime-independent level |
| `agent_efforts` | Per-agent reasoning effort, independent of its model |
| `reviewers` | Named reviewer instances, each with `cli` (`claude`, `codex`, `opencode`) and `model` |
| `reviewer_efforts` | One effort per adapter (`claude`, `codex`, `opencode`), shared by every reviewer using it |
| `reviewer_groups` | Named lists of declared reviewer names; an empty list is allowed |
| `workflows` | Presets: `tasks`, `task_levels`, `reviewer_groups` (per runtime), `parallel_reviews`, `permissions` (per runtime), optional `session_efforts` |
| `gsd_defaults` | Seed for persistent GSD settings at `init` only; changing it later has no effect |

How a launch resolves models: start from every `phase_defaults` entry, apply the requested level to the workflow's
`tasks`, apply the workflow's fixed `task_levels`, then apply `agent_levels` pins. Session effort, agent effort and
reviewer effort are separate controls; raising one does not raise the others.

## Invariants

`gsd-cli policy --json` enforces these. Where it does not, the row says so; say the same to the user.

| Invariant | What happens when violated |
|---|---|
| Claude `agent_model` is an alias: `fable`, `opus`, `sonnet` or `haiku`. Codex `agent_model` is a full ID. Session models are full IDs on both runtimes | A Claude `agent_model` outside the aliases fails: `runtimes.claude.medium.agent_model: expected one of fable, opus, sonnet, haiku`. Codex agent models and all `session_model` values are only checked to be nonempty strings, so a wrong form there passes validation; follow the convention anyway |
| `agent_levels` values are levels (`low`, `medium`, `high`), not model names | `agent_levels.gsd-planner: expected one of low, medium, high` |
| Efforts per runtime: Claude session and reviewer effort allow `low`, `medium`, `high`; Codex session effort and opencode/codex reviewer effort also allow `xhigh`; `agent_efforts` allow all four | `runtimes.claude.medium.session_effort: expected one of low, medium, high` |
| Every workflow names a reviewer group for both `claude` and `codex`, and the group exists in `reviewer_groups` | `workflows.plan.reviewer_groups: missing ['codex'], unknown []`, or `...reviewer_groups.claude: expected one of <declared groups>` |
| Every reviewer in a group is declared in `reviewers`; no duplicates in a group | `reviewer_groups.review-claude-plan: expected a list of declared reviewer names`; `reviewer_groups.review-codex-plan: duplicate reviewers` |
| A phase is in a workflow's `tasks` or its `task_levels`, never both | `workflows.plan: overlapping task planning` |
| `permissions` are explicit for both runtimes: `normal` or `bypass` | `workflows.ship.permissions: missing ['codex'], unknown []` |
| Claude planning must never get `bypass` | **Not enforced by validation**: the policy passes. It is a project rule (the starter uses `normal`); refuse to set it, and tell the user the CLI would not catch it |
| Workflow names match `[a-z][a-z0-9-]*` and are not reserved: `init`, `status`, `sessions`, `check`, `policy`, `schema`, `help`, `claude`, `codex` | `workflows.policy: reserved or invalid workflow name` |
| No unknown keys; agent names look like `gsd-...` | `policy: missing [], unknown ['$schema']`; `agent_efforts.planner: expected a GSD agent name` |
| `gsd.min_version` is a complete SemVer with no `v` prefix | `gsd.min_version: expected a complete SemVer such as 1.20.1 (no v prefix)` |

Other policy errors can only be fixed in the file: an unreadable or non-JSON file gives `error.kind` `config`, not
`policy`, and a missing file gives `config` with a pointer to `init`.

## Recipes

Each recipe shows the change, then the command that confirms it. Run `gsd-cli policy --json` first every time; the
previews below need Node and a GSD installation that meets `gsd.min_version`. All snippets are edits inside the
existing policy, not complete files.

### Pin an agent to a level

Run it at that level's agent model on every runtime. Add or change an entry in `agent_levels`:

```json
"agent_levels": { "gsd-planner": "high" }
```

Confirm: `gsd-cli plan claude --config --json`, then in `agents` the entry with `agent` `gsd-planner`: `expected.model`
should be the Claude `agent_model` of the `high` level (`fable` in the starter) and `expected.model_source` should
name `model_overrides`. Run the Codex preview too if Codex matters.

### Set an agent's effort

Effort is separate from the pin. Add or change an entry in `agent_efforts` (`low`, `medium`, `high`, `xhigh`;
the value must be exactly one of these, so ask rather than guess when the user names another):

```json
"agent_efforts": { "gsd-planner": "medium" }
```

Whether a runtime honours `xhigh` is decided by the installed resolver: read the preview's `resolved` effort fields
(`effort_effective`, `effort_clamped`) to confirm.

Confirm: the same preview; `expected.effort` is `medium` with `effort_source` ending in `gsd-planner`. On Claude,
`installed_effort_mismatch` may appear because installed agent frontmatter still holds the old effort; that is drift
the user fixes, see troubleshooting.md.

### Add a reviewer and put it in a group

Two edits: declare the reviewer, then list it in a group.

```json
"reviewers": { "qwen-review": { "cli": "opencode", "model": "<provider/model the user names>" } },
"reviewer_groups": { "review-claude-plan": ["astra-review", "grok-review", "gemini-review", "qwen-review"] }
```

Confirm: `gsd-cli plan claude --config --json`; `reviewers` lists `qwen-review` with the adapter's effort from
`reviewer_efforts`. Opencode reviewers are metered, not subscription; mention that. Use the model string the user
gives; do not invent one.

### Point a workflow at another reviewer group

```json
"workflows": { "plan": { "reviewer_groups": { "claude": "review-codex-plan", "codex": "review-codex-plan" } } }
```

Merge into the existing `plan` entry; do not replace its other keys. Confirm: preview `plan` for the runtime changed;
`reviewers` is the new group.

### Add a custom workflow

All five fields are required, and permissions must name both runtimes:

```json
"workflows": {
  "ship": {
    "tasks": [],
    "task_levels": { "verification": "high" },
    "reviewer_groups": { "claude": "review-claude-plan", "codex": "review-codex-plan" },
    "parallel_reviews": false,
    "permissions": { "claude": "normal", "codex": "normal" }
  }
}
```

Confirm: `gsd-cli ship codex --config --json`. A workflow only opens a session with these settings; it does not run a
GSD skill. Give the user `gsd-cli ship codex` to run; never run it.

### Raise gsd.min_version

```json
"gsd": { "min_version": "1.22.0" }
```

Confirm with `gsd-cli check --json` first. If an installed GSD is older, `check` fails with `below_minimum`, every
launch of that runtime is blocked, and the preview is `incomplete` with a diagnostic naming both versions. So warn
before the edit if the installed version is below the new floor, and let the user decide. `--secure` does not bypass
this. Lowering it is also a deliberate decision: it admits GSD versions the project has not required before.

### Change the session model for a level

Session models are full IDs. Change `session_model` under the runtime and level; leave `agent_model` alone unless the
user wants agents moved too (agent model is a separate key, and for Claude it is an alias):

```json
"runtimes": { "claude": { "medium": { "session_model": "<full model ID the user names>" } } }
```

Confirm: `gsd-cli plan claude medium --config --json`; `session.model` is the new ID and `session.argv` carries it.
The preview shows the request only; the model's availability is not probed.

## When a change takes effect

- Policy is read at the next launch. A session that is already running keeps what it started with.
- Claude agent effort also depends on the installed agent frontmatter in GSD's agent files. A policy edit does not
  change those files, and the skill does not either; after an `agent_efforts` change, expect
  `installed_effort_mismatch` until the user runs GSD's effort sync (troubleshooting.md).
- `gsd_defaults` only seeds persistent GSD settings at `init`.
- Model policy lives only in this file; `.planning/config.json` is regenerated from it at launch.
