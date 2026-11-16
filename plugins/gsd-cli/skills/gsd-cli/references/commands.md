# gsd-cli JSON commands

Reference for the five JSON commands plus `schema`. Every command prints the envelope described in SKILL.md
(`schema_version`, `command`, `ok`, `data`, `error`); the tables below cover only `data`. Fields may be added within
`schema_version` 1, so ignore keys you do not know. Run `gsd-cli schema NAME` when a field is unclear.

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
| `source` | The working config file that was read (`.planning/config.json`) |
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

Answers: is `gsd-cli.config.json` valid, what does it say, and how does it differ from the shipped starter. This is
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

## Preview: WORKFLOW RUNTIME [LEVEL] --config --json

```
gsd-cli plan claude --config --json
gsd-cli exec codex high --config --json
gsd-cli exec codex --secure --config --json      # --secure is applied to session.permissions
```

`--json` on a workflow requires `--config`; without it the call is a usage error and nothing launches. It is exclusive
with `--details` (JSON is always complete). Level defaults to `medium`. The preview never launches, recovers, captures
or writes anything. It needs Node and a compatible installed GSD, but no AI CLI and no credentials. `WORKFLOW` is a
name from the policy's `workflows`; `RUNTIME` is `claude` or `codex`.

| Field | Meaning |
|---|---|
| `workflow`, `runtime`, `level`, `project` | What was previewed |
| `complete` | `false` when the resolver evidence could not be fully collected; read `diagnostics` |
| `session` | What the launcher would **request**: `model`, `effort`, `permissions` (`bypass` or `normal`, after `--secure`), `argv`, `forwarded` |
| `reviewers[]` | The selected reviewer group: `name`, `cli`, `model`, `effort` |
| `installation` | The selected GSD installation, shaped like a `check` entry |
| `agents[]` | Every registered or configured agent, see below |
| `gsd_context` | GSD loader context, see below; `null` when inspection did not get that far |
| `pending_capture` | Persistent edits that the next launch would capture |
| `diagnostics` | Resolver messages; first place to look when `complete` is `false` |
| `config` | The prospective effective working configuration |

`session` is the request, not a record of what ran. A forwarded model or effort argument can still override it at the
child CLI's discretion, and the preview says nothing about whether the model is available. For what actually ran, use
`sessions`.

### agents

| Field | Meaning |
|---|---|
| `agent`, `phase` | Agent name; its phase, or `"unknown"` without catalog metadata |
| `in_workflow` | `true` for agents in the workflow's task phases (what the compact text report shows); others are registered or configured but not part of this workflow |
| `expected` | What the policy configures: `model`, `effort`, and where each came from (`model_source`, `effort_source`) |
| `resolved` | The installed GSD resolver's own row, passed through unchanged, or `null`. Required keys include `effort_effective`, `effort_rendered` and `effort_clamped`; GSD may add others |
| `check` | `ok`, `mismatch` or `unknown` |
| `findings[]` | `{code, severity, message}`; the reasons behind `check` |

`check` is `mismatch` if any finding is a mismatch, otherwise `unknown` if any is unknown, otherwise `ok`. Findings
are ordered mismatches, unknowns, notes. Compare `expected` with `resolved` to explain a model or effort.

### Finding codes

| Code | Severity | Meaning |
|---|---|---|
| `model_mismatch` | `mismatch` | Resolved model differs from the configured one |
| `effort_mismatch` | `mismatch` | Resolved effort differs from the configured one |
| `effort_clamped` | `mismatch` | The runtime clamped the requested effort |
| `installed_effort_mismatch` | `mismatch` | Effort drift: Claude's installed agent frontmatter effort differs from the configured effort |
| `model_unknown` | `unknown` | Model expectation or resolution is missing |
| `effort_unknown` | `unknown` | Effort expectation or resolution is missing |
| `forwarded_may_override` | `unknown` | Forwarded child arguments may override inherited session effort |
| `installed_effort_unknown` | `unknown` | Resolver gave no installed-file evidence for Claude effort |
| `inherit_depends_on_forwarded` | `unknown` | An inherited effort depends on forwarded session options |
| `propagation_unknown` | `unknown` | Codex effort propagation is unsupported or unknown |
| `unregistered_agent` | `unknown` | Agent is not in the installed GSD catalog |
| `alias_equivalent` | `note` | A Claude model alias was confirmed equivalent by the installed catalog |
| `inherits_session_effort` | `note` | The installed agent inherits the session effort |

Effort drift is `installed_effort_mismatch`, nothing else. To list drifted agents, filter `agents` for a finding with
that `code`. Fix guidance is in troubleshooting.md.

### gsd_context

| Field | Meaning |
|---|---|
| `source` | Where GSD's loader read its config from |
| `workstream` | Active workstream (empty string when none) |
| `loader_differences` | Config paths where GSD's loaded config differs from the launcher's prospective one |

A long `loader_differences` list is normal when GSD loads defaults or a workstream the launcher does not manage; it
is context, not an error. Report it only when the user asks why GSD would load different settings.

### Completeness

`complete: false` comes with `ok: false` and `error.kind` `incomplete`. `data` is still the full picture of what was
found: use `session`, `reviewers` and `expected` as usual, but treat every `resolved` as missing and read `diagnostics`
for the cause (often Node or the installed resolver). Pending recovery or a held lock is not `incomplete`; those
produce `error.kind` `config` and no data.

Example. "Why does gsd-planner get fable?" Find the agent with `agent` `gsd-planner`. `expected.model` is `fable` and
`expected.model_source` names the GSD key behind it, for example `models.planning=opus` (a `models.<phase>` entry from
`phase_defaults`/`tasks`, or a `model_overrides` pin from `agent_levels`). The value after `=` is GSD's tier label
(haiku, sonnet, opus stand for low, medium, high), not a model name: map it back to the level, then to
`runtimes.<rt>.<level>.agent_model`. With `plan claude high`, `expected.model` is `fable` while `model_source` is
`models.planning=opus`; that is consistent, not a mismatch. If `resolved.model` differs from `expected.model`, a
`model_mismatch` finding says so. Then say that the session itself is requested as `session.model` and is a separate
setting.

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
| `resolver_available` | `false` means no checked runtime had a usable resolver (Node plus the installation's `bin/lib/commands.cjs`): expectations were **not compared**, so empty `marks` mean "not checked", not "fine" |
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
| `launch` | Summary of the matching launch record (`time`, `profile`, `workflow`, `level`, `session_model`, `session_effort`, `forwarded_args`); `null` when no launch record matched (for example a session not started by gsd-cli) |
| `children` | Nested runs |

Report mismatches from `marks` verbatim; do not paraphrase the expectation. A mismatch is a difference from what the
installed GSD would resolve, not proof that something is broken: log evidence can be incomplete.

"Which preset is this session from?" Take the newest session for the current runtime and read its `launch`
(`workflow`, `level`, or `profile`). State that this is an inference by recency, not a recorded link; if `launch` is
`null`, say the session has no launch record and the preset cannot be named.

## schema

```
gsd-cli schema            # names, one per line
gsd-cli schema NAME       # one JSON Schema, not enveloped
```

Works outside a project. Names: `status`, `check`, `policy`, `preview`, `sessions`, `error` (the envelope when
`command` is `null`) and `policy-file`. Each output schema describes the whole envelope for that command.
`policy-file` describes `gsd-cli.config.json` itself: structure and allowed values only. `gsd-cli policy` stays the
validator and also checks cross-references (reviewer groups, workflow names, task overlap). An unknown name is a
usage error.

Fetch schemas from the installed tool rather than remembering them; they set `additionalProperties: false`.

## Error kinds

`usage`, `config`, `policy`, `version`, `os`, `requirements`, `incomplete`. What each means and what to do is in
troubleshooting.md.
