# gsd-cli JSON commands

Reference for the six JSON commands plus `schema`. Every command prints the envelope described in SKILL.md
(`schema_version`, `command`, `ok`, `data`, `error`); the tables below cover only `data`. Fields may be added within
`schema_version` 2, so ignore keys you do not know. Run `gsd-cli schema NAME` when a field is unclear.

Put `--json` before the first `--`. Run from inside the project (a descendant directory works); outside a project the
result is `ok: false` with `error.kind` `config`.

## status

```
gsd-cli status --json
```

Answers: what working configuration is saved, and is an interrupted write waiting to be recovered. It does not
calculate what a future launch would write.

| Field | Meaning |
|---|---|
| `project` | Absolute project root |
| `source` | The config that was read, ordinarily `.planning/config.json`, with `.gsd-cli/config.default.json` as fallback |
| `pending_recovery` | `true` when an interrupted write is waiting; the next launch or `init` completes it |
| `config` | The saved working configuration, as GSD sees it |

Example. "Is anything stuck?" Read `pending_recovery`. If `true`, tell the user the next launch or `init` will finish
the recovery and that the journal must be kept (see troubleshooting.md).

## check

```
gsd-cli check --json              # both runtimes
gsd-cli check claude --json       # one runtime (claude or codex)
```

Answers: does the selected GSD installation meet `gsd.min_version`. Read-only, offline, needs no Node.

| Field | Meaning |
|---|---|
| `minimum` | The policy's `gsd.min_version` |
| `results[]` | One entry per runtime checked |
| `results[].runtime`, `directory` | Which runtime, and the installation directory that was selected |
| `results[].installed` | Installed GSD version; `null` when unreadable |
| `results[].ok`, `reason` | Verdict, and why: `ok`, `below_minimum` or `unverifiable` |
| `results[].message` | Human text; do not branch on it |

Any failing entry gives exit 1, `ok: false` and `error.kind` `requirements`, but `data.results` still lists every
runtime. The installation is chosen per runtime: `CLAUDE_CONFIG_DIR` / `CODEX_HOME`, else a project-local
`.claude/gsd-core` / `.codex/gsd-core`, else the home one. A broken selected installation is never replaced by another.

Example. "Can I launch codex?" Find the entry whose `runtime` is `codex`; if `ok` is false, `reason` tells you whether
to update GSD (`below_minimum`) or repair it (`unverifiable`), and `directory` names the installation to fix.

## policy

```
gsd-cli policy --json
```

Answers: is `.gsd-cli/policy.json` valid, what does it say, and how does it differ from the shipped starter. This is
also the validator you run after every edit.

| Field | Meaning |
|---|---|
| `project`, `path` | Project root and the policy file that was validated |
| `policy` | The complete validated policy (structure in policy-editing.md) |
| `differs_from_shipped` | Dotted paths where the project policy differs from the starter shipped with the installed gsd-cli |

An invalid policy gives `ok: false`, `data: null` and `error.kind` `policy`; the message starts with the offending
path.

Reading `differs_from_shipped`: a listed path is either a deliberate local customization, or a place where the
starter has moved on since the project was initialized (for example a raised `gsd.min_version`). The list cannot tell
you which; say so, and compare the project's value with the starter's intent before suggesting a change. An empty
list means the project policy equals the starter.

Example. "What did we customize?" Report `differs_from_shipped`, then read those paths from `policy`.

## Preview

```sh
gsd-cli codex high --config --json
gsd-cli claude medium --secure --config --json
```

Choose an existing name under `data.policy.runtimes.<runtime>.blueprints`. Both arguments are required.
Preview shows `session`, `reviewers`, the selected `installation`, `agents`, prospective `config`,
`pending_capture` and `diagnostics`. The `session` object includes model, effort, permissions and argv.
For each role, read `covered`, `phase`, `expected.model_source` and `expected.effort_source` to explain
which blueprint fields provided the requested values. Compare those with `resolved` and the coded `findings`.
Claude rows can include a `project_definition` with source, destination, model, effort and an action
(`create`, `update`, `unchanged`, `remove`, or `forget`). Codex rows have a null project definition.

A complete preview exits zero even if some rows show mismatches or unknowns. An incomplete preview can still
contain useful evidence. Inspect `diagnostics` and the individual fields that are present. A missing installation
or catalog can leave `agents` empty and `config` null. See troubleshooting.md for the finding codes.

## sessions

```
gsd-cli sessions --json                  # newest three sessions, all runtimes
gsd-cli sessions claude --json           # one runtime
gsd-cli sessions claude --pick --json    # list older sessions (data.older), no children
gsd-cli sessions claude --pick 2 --json  # load one older session (pick numbers as in the text listing)
```

Answers: what recent sessions, agents and reviewers actually ran, and whether that matches what the installed GSD
would resolve. It never prompts. A missing session number is `error.kind` `usage`. No sessions is success with empty
lists, so an empty `sessions` after `--pick N` can mean no such session.

| Field | Meaning |
|---|---|
| `resolver_available` | `false` means no checked runtime had a usable resolver (Node plus the installation's `bin/lib/commands.cjs`): resolver comparisons were skipped. Launch records, reviewer settings and parent requests can still supply comparison evidence |
| `sessions[]` | Runs with their `children`; default is the newest three |
| `older` | Only with `--pick` and no number: older top-level sessions, without children, `marks` limited to what the text listing shows, `mismatch` false |

Each run (`sessions[]` and every `children[]`):

| Field | Meaning |
|---|---|
| `kind` | `session`, `agent` or `reviewer` |
| `runtime`, `run_id`, `cwd`, `start`, `end` | Identity and timing |
| `model`, `effort` | What actually ran; `effort_varied` is true when effort changed during the run |
| `requested_model`, `requested_effort` | What a spawning parent asked for, when logged (agents) |
| `agent_type`, `advisor` | Agent name for agent runs; advisor model if one was used |
| `resumed`, `cleared` | The session was resumed, or its context cleared |
| `marks` | Human notes; a mark starting with `!` is a mismatch against the expectation |
| `mismatch` | `true` when any mark starts with `!` |
| `launch` | Summary of the matching launch record (`time`, `blueprint`, historical `profile`, `workflow`, `level`, `session_model`, `session_effort`, `forwarded_args`); `null` when no launch record matched (for example a session not started by gsd-cli) |
| `children` | Nested runs |

Report mismatches from `marks` verbatim; do not paraphrase the expectation. A mismatch is a difference from what the
installed GSD would resolve, not proof that something is broken: log evidence can be incomplete.

For a matched launch, read `launch.blueprint`. Older launch records may identify the original
selection with `workflow`, `level` or `profile`. If `launch` is null, report that the selection is unknown.

## docs

```
gsd-cli docs --check --json
```

Answers: are the committed blueprint pages in `.gsd-cli/docs/` (an index plus one page per blueprint, with a Mermaid
diagram of the GSD workflow) current. Read-only. `--json` is accepted only with `--check`; `gsd-cli docs` without
`--check` writes the pages, so give it to the user to run. Needs GSD 1.25.0 or later and Node for each runtime.

| Field | Meaning |
|---|---|
| `project` | Absolute project root |
| `files[]` | Every generated path under `.gsd-cli/docs/`, in path order, with `path` and `action`: `create`, `update`, `remove` (a marked page whose blueprint left the policy) or `unchanged` |
| `gsd_versions` | Installed GSD version per runtime that the pages would be generated from |
| `recorded_gsd_versions` | GSD versions recorded in an existing page's marker; empty when no page exists yet |
| `reason` | `ok`, `drift` (a page would be created, updated or removed) or `gsd_version_mismatch` (pages were generated with a different GSD version; wins over `drift`) |

`drift` and `gsd_version_mismatch` give exit 1, `ok: false` and `error.kind` `requirements`, with `data` present. The
pages are built from `.gsd-cli/policy.json`, `.gsd-cli/config.default.json` and the installed GSD, never from
`.planning/config.json`, so editing the working config does not make them stale.

Example. "Are our blueprint docs up to date?" If `reason` is `drift`, list the `files` whose `action` is not
`unchanged` and give the user `gsd-cli docs` to run, then commit `.gsd-cli/docs/`. If it is `gsd_version_mismatch`,
compare `recorded_gsd_versions` with `gsd_versions`: someone generated the pages with another GSD release.

## schema

```
gsd-cli schema            # names, one per line
gsd-cli schema NAME       # one JSON Schema, not enveloped
```

Works outside a project. Names: `status`, `check`, `policy`, `preview`, `sessions`, `docs`, `error` (the envelope when
`command` is `null`) and `policy-file`. Each output schema describes the whole envelope for that command.
`policy-file` describes `.gsd-cli/policy.json` itself: structure and allowed values only. `gsd-cli policy` stays the
validator and also checks cross-references (reviewer names in each runtime roster). An unknown name is a
usage error.

Fetch schemas from the installed tool rather than remembering them; they set `additionalProperties: false`.

## Error kinds

`usage`, `config`, `policy`, `version`, `os`, `requirements`, `incomplete`. What each means and what to do is in
troubleshooting.md.
