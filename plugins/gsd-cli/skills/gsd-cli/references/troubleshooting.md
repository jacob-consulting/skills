# Troubleshooting

Read when a probe, check, preview or launch fails. Find the signal, tell the user the cause, and do what the last
column says. Branch on `kind`, `reason` and `code`, never on `message` wording (messages are quoted only so you can
recognise them). None of the fixes below is run by this skill unless it is a read-only `--json` call.

## Before any command

| Signal | Cause | Do |
|---|---|---|
| `gsd-cli` not found on PATH (the `gsd-cli --version` probe fails because the command is missing) | gsd-cli is not installed | Tell the user to install gsd-cli 2.1.5 or later, then stop |
| The probe fails with a usage error (`No such option '--version'`) or reports a version below 2.1.5 | Installed gsd-cli is older than the skill requires | Tell the user to upgrade gsd-cli to 2.1.5 or later, then stop. Do not parse text output instead |
| The probe prints `gsd-cli unknown` | gsd-cli runs from a source tree without an installed package, so its version cannot be checked | Tell the user to install gsd-cli 2.1.5 or later as a package, then stop |

## By error.kind

| `error.kind` | Typical cause | Do |
|---|---|---|
| `usage` | Bad arguments. Common: `--json` on a workflow without `--config` (`--json requires --config`); `--json` with `--details`; `--pick N` for a session that does not exist; unknown `schema` name | Fix the invocation and rerun. For `--pick N`, list candidates with `sessions --pick --json` |
| `config`: outside a project | `No GSD project found`: no `.planning/config.json` or `config.default.json` here | If the project has a `.planning/` directory without config (for example only `.planning/codebase/` from `gsd-map-codebase`), offer `gsd-cli init`, which accepts it, and run it only if the user says yes. Otherwise ask the user for the project directory; do not run `init` to "fix" this |
| `init` finds no project | `No GSD project found: run a GSD command such as gsd-map-codebase or gsd-new-project first to create .planning/` | There is no `.planning/` in the project (up to the Git root, never the home directory). Tell the user to start GSD there first; do not create `.planning/` |
| `config`: policy missing | `Missing project policy; run 'gsd-cli init'` | Offer `gsd-cli init`; run it only if the user says yes (it writes files and removes a tracked `.planning/config.json` from the git index; it never commits) |
| `config`: file unreadable | `Cannot read <path>: ...` for `gsd-cli.config.json`, `.planning/config.json` or `.planning/config.default.json`: invalid JSON, including a `NaN`, `Infinity` or `-Infinity` constant (`NaN is not valid JSON`) | Show the message, which names the file (and position for syntax errors); offer to fix it, for example by replacing the constant with a real value. GSD cannot read such a file either |
| `config`: pending recovery | `Pending configuration recovery`; `status` shows `pending_recovery: true` | See "Other signals" |
| `config`: held lock or conflict | `Another gsd-cli process is preparing configuration`; or `Configuration conflict at <path>` between `config.json` and `config.default.json` | Lock: retry shortly. Conflict: tell the user to reconcile the named path by hand; do not choose a side |
| `config`: unsafe path | `Refusing symlink: <path>` for a config file that is a symlink | Tell the user; do not follow or replace it |
| `config`: value not representable | `Cannot represent the result as JSON`: a working-config or session-log value the schema cannot hold | Report it; the text command may still show it |
| `policy` | `gsd-cli.config.json` is invalid; the message starts with the offending path | Show the message, fix that path (see policy-editing.md), rerun `gsd-cli policy --json`; or offer to revert the edit |
| `version` | A GSD version or `gsd.min_version` could not be parsed (partial version, `v` prefix) | Fix `gsd.min_version` to a full SemVer such as `1.21.0`; for an installed version, the GSD installation is malformed: see `unverifiable` |
| `os` | A file or process error (permissions, unreadable file) | Show the message; the user must fix access |
| `requirements` | A `check` failed. `data.results` still lists every runtime | Branch on each result's `reason` below |
| `incomplete` | A preview could not collect all resolver evidence. `data` is still usable except `resolved` | Read `data.diagnostics`; see "Other signals" for Node. A `below_minimum` diagnostic (`required >= X`) means the installation is older than `gsd.min_version` |

## By check reason

| `reason` | Cause | Do |
|---|---|---|
| `ok` | Installation meets `gsd.min_version` | Nothing |
| `below_minimum` | Installed GSD is older than `gsd.min_version` | Tell the user to update GSD for that runtime through GSD's update workflow, naming `directory` and `installed` from the entry, then rerun `check`. Lowering `gsd.min_version` is a separate decision the user makes. `--secure` does not bypass it |
| `unverifiable` | `VERSION` unreadable or malformed, or the bundle is incomplete | The installation is missing or broken: repair or reinstall GSD at `directory`. A broken project-local (`.claude/gsd-core`, `.codex/gsd-core`) or overridden (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`) installation blocks and is never bypassed: gsd-cli does not fall back to the global one. If the user did not intend a local or overridden install, they should remove or fix it |

Each runtime is checked on its own; one runtime failing does not mean the other is unusable.

## By finding code

From `agents[].findings[]` in a preview. `check` on the agent is the worst severity among its findings.

| `code` | Severity | Meaning, and what to tell the user |
|---|---|---|
| `installed_effort_mismatch` | `mismatch` | Effort drift. Installed Claude agent files hold a different effort than the policy's `agent_efforts`. Report the agents and both values (`expected.effort` against `resolved.effort_effective` when `resolved.effort_effective_source` is `frontmatter`). The fix modifies global agent files shared by other projects, so the user runs it, after a dry run (see below). Never run it yourself |
| `model_mismatch` | `mismatch` | Installed GSD resolves another model than the policy expects. Read `expected.model_source` for the owning policy key; a policy edit may be needed, or the project has a GSD setting overriding it (the user's call) |
| `effort_mismatch` | `mismatch` | Resolved effort differs from the policy's. Same approach; check `expected.effort_source` |
| `effort_clamped` | `mismatch` | The runtime reduced the requested effort (the level is not supported there). Suggest a supported effort for that runtime |
| `model_unknown` | `unknown` | No model expectation or no resolver row. Usually the agent has no policy entry; informational |
| `effort_unknown` | `unknown` | No effort expectation or resolution. Agents without an `agent_efforts` entry have none; informational |
| `forwarded_may_override` | `unknown` | `--` child arguments may override the session effort. Check `session.forwarded` |
| `installed_effort_unknown` | `unknown` | The resolver gave no file evidence for Claude's installed effort. Drift cannot be ruled out; not a failure |
| `inherit_depends_on_forwarded` | `unknown` | The agent inherits session effort, which forwarded options may change |
| `propagation_unknown` | `unknown` | Codex effort propagation is unsupported or unknown for this agent |
| `unregistered_agent` | `unknown` | The agent is in the policy but not in the installed GSD catalog: a typo, or a GSD version without it. Ask the user which |
| `alias_equivalent` | `note` | A Claude alias matched the installed model. Informational |
| `inherits_session_effort` | `note` | The agent inherits the session effort. Informational |

`unknown` is absence of evidence, not a problem to fix. A completed preview exits 0 even with mismatches.

### GSD's effort sync (for the user to run)

For `installed_effort_mismatch` on Claude. From the project, after the intended policy has been launched once, the user
previews the change:

```
GSD_RUNTIME=claude node ~/.claude/gsd-core/bin/gsd-tools.cjs effort sync --dry-run
```

If the preview looks right, the same command with `--apply` writes the installed agent files. They may be global and
shared by other projects. Use the installation path that `check` reports if it is not the default `~/.claude`. The
skill runs neither form. gsd-cli never does it either. Codex agent files carry no static effort pins, so this
applies to Claude only.

## Other signals

| Signal | Cause | Do |
|---|---|---|
| `resolver_available: false` in `sessions` | No checked runtime had Node plus a usable `bin/lib/commands.cjs` in its installation | Say expectations were not compared and `marks` do not show mismatches. Ask the user to install Node (and repair the GSD installation if Node is present) |
| `diagnostics` in a preview that mention Node or the resolver, with `complete: false` | Node is missing, or the installed GSD resolver is old or malformed | Tell the user to install Node; if it exists, update or repair GSD. Use the rest of the preview, treating `resolved` as missing |
| `status.pending_recovery: true`, or `Pending configuration recovery` | An earlier write was interrupted; a journal (`.planning/.gsd-cli-journal.json`) records it | The next launch or `init` completes the recovery. Do not delete the journal, and do not edit the files it covers; if an external edit blocks replay, the user preserves copies and reconciles by hand. Previews are refused until then (`status` still works) |
| A launch is blocked by `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `CODEX_API_KEY` | A billing guard: the session or a selected reviewer would use that runtime with an API key set instead of subscription login | Tell the user to unset that variable in their shell for subscription login. Do not unset or read its value yourself. The guard applies to launches, not to read-only commands |
| `launch` is `null` for a session | No launch record matched (the session was not started by gsd-cli, or the record is missing) | Say the preset cannot be named; do not guess |
| `differs_from_shipped` lists paths you did not edit | The starter moved on since `init` | Report; do not "sync" the policy to the starter without the user asking |
