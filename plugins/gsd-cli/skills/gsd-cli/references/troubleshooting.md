# Troubleshooting

Read when a probe, check, preview or launch fails. Find the signal, tell the user the cause, and do what the last
column says. Branch on `kind`, `reason` and `code`, never on `message` wording (messages are quoted only so you can
recognise them). None of the fixes below is run by this skill unless it is a read-only `--json` call.

## Before any command

| Signal | Cause | Do |
|---|---|---|
| `gsd-cli` not found on PATH (the `gsd-cli --version` probe fails because the command is missing) | gsd-cli is not installed | Tell the user to install gsd-cli 4.0.0 or later, then stop |
| The probe fails with a usage error (`No such option '--version'`) or reports a version below 4.0.0 | Installed gsd-cli is older than the skill requires | Tell the user to upgrade gsd-cli to 4.0.0 or later, then stop. Do not parse text output instead |
| The probe prints `gsd-cli unknown` | gsd-cli runs from a source tree without an installed package, so its version cannot be checked | Tell the user to install gsd-cli 4.0.0 or later as a package, then stop |

## By error.kind

| `error.kind` | Typical cause | Do |
|---|---|---|
| `usage` | Bad arguments. Common: `--json` on a blueprint preview without `--config` (`--json requires --config`); `--json` with `--details`; `--pick N` for a session that does not exist; unknown `schema` name | Fix the invocation and rerun. For `--pick N`, list candidates with `sessions --pick --json` |
| `config`: outside a project | `No GSD project found`: no `.planning/config.json`, `.gsd-cli/policy.json` or `.gsd-cli/config.default.json` here | If the project has a `.planning/` directory without config (for example only `.planning/codebase/` from `gsd-map-codebase`), offer `gsd-cli init`, which accepts it, and run it only if the user says yes. Otherwise ask the user for the project directory; do not run `init` to "fix" this |
| `config`: 3.x layout | `This project uses the gsd-cli 3.x layout; run 'gsd-cli init' to move gsd-cli files into .gsd-cli/` | The project still has `gsd-cli.config.json` or `.planning/config.default.json` from gsd-cli 3.x. Explain that `init` moves gsd-cli's files into `.gsd-cli/` in one recoverable step, and run it only if the user says yes. Afterwards the user commits `.gsd-cli/`, the deleted old files and `.gitignore`; every collaborator needs gsd-cli 4.0.0 or later first. If `init` reports that an old and a new file both exist and differ, the user keeps one by hand |
| `init` finds no project | `No GSD project found: run a GSD command such as gsd-map-codebase or gsd-new-project first to create .planning/` | There is no `.planning/` in the project (up to the Git root, never the home directory). Tell the user to start GSD there first; do not create `.planning/` |
| `config`: policy missing | `Missing project policy; run 'gsd-cli init'` | Offer `gsd-cli init`; run it only if the user says yes (it writes files and removes a tracked `.planning/config.json` from the git index; it never commits) |
| `config`: file unreadable | `Cannot read <path>: ...` for `.gsd-cli/policy.json`, `.planning/config.json` or `.gsd-cli/config.default.json`: invalid JSON, including a `NaN`, `Infinity` or `-Infinity` constant (`NaN is not valid JSON`) | Show the message, which names the file (and position for syntax errors); offer to fix it, for example by replacing the constant with a real value. GSD cannot read such a file either |
| `config`: pending recovery | `Pending configuration recovery`; `status` shows `pending_recovery: true` | See "Other signals" |
| `config`: held lock or conflict | `Another gsd-cli process is preparing configuration`; or `Configuration conflict at <path>` between `config.json` and `config.default.json` | Lock: retry shortly. Conflict: tell the user to reconcile the named path by hand; do not choose a side |
| `config`: unsafe path | `Refusing symlink: <path>` for a config file that is a symlink | Tell the user; do not follow or replace it |
| `config`: value not representable | `Cannot represent the result as JSON`: a working-config or session-log value the schema cannot hold | Report it; the text command may still show it |
| `policy` | `.gsd-cli/policy.json` is invalid; the message starts with the offending path | Show the message, fix that path (see policy-editing.md), rerun `gsd-cli policy --json`; or offer to revert the edit |
| `version` | A GSD version or `gsd.min_version` could not be parsed (partial version, `v` prefix) | Fix `gsd.min_version` to a full SemVer such as `1.25.0`; for an installed version, the GSD installation is malformed: see `unverifiable` |
| `os` | A file or process error (permissions, unreadable file) | Show the message; the user must fix access |
| `requirements` | A `check` failed (`data.results` still lists every runtime), or `docs --check` found stale pages (`data.files` lists every page) | For `check`, branch on each result's `reason` below; for `docs`, see "By docs reason" |
| `incomplete` | A preview could not collect all resolver evidence. `data` can contain partial resolver evidence | Read `data.diagnostics`; see "Other signals" for Node. A `below_minimum` diagnostic (`required >= X`) means the installation is older than `gsd.min_version` |

## By check reason

| `reason` | Cause | Do |
|---|---|---|
| `ok` | Installation meets `gsd.min_version` | Nothing |
| `below_minimum` | Installed GSD is older than `gsd.min_version` | Tell the user to update GSD for that runtime through GSD's update workflow, naming `directory` and `installed` from the entry, then rerun `check`. Lowering `gsd.min_version` is a separate decision the user makes. `--secure` does not bypass it |
| `unverifiable` | `VERSION` unreadable or malformed, or the bundle is incomplete | The installation is missing or broken: repair or reinstall GSD at `directory`. A broken project-local (`.claude/gsd-core`, `.codex/gsd-core`) or overridden (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`) installation blocks and is never bypassed: gsd-cli does not fall back to the global one. If the user did not intend a local or overridden install, they should remove or fix it |

Each runtime is checked on its own; one runtime failing does not mean the other is unusable.

## By docs reason

| `reason` | Cause | Do |
|---|---|---|
| `ok` | The committed `.gsd-cli/docs/` pages match the policy, the tracked defaults and the installed GSD | Nothing |
| `drift` | The policy or `.gsd-cli/config.default.json` changed, or a blueprint was added or removed, since the pages were written | Give the user `gsd-cli docs` to run, then commit `.gsd-cli/docs/` |
| `gsd_version_mismatch` | The pages were generated with another GSD version than the one installed (`recorded_gsd_versions` versus `gsd_versions`) | Tell the user; whoever has the team's GSD version runs `gsd-cli docs` and commits, or the user updates GSD first |

`docs` also fails without `data`: an unmarked file at a page's path (for example a hand-written `.gsd-cli/docs/README.md`)
is kind `config` naming the file, to be moved away or deleted by the user; a GSD older than 1.25.0, a missing one or
an unreadable `VERSION` is kind `version`; a failing GSD registry reader (Node missing or the installation broken) is
kind `config`.

## Finding codes

| Code | Severity | Raised when |
|---|---|---|
| `model_mismatch` | `mismatch` | The resolved model differs from the configured one. |
| `effort_mismatch` | `mismatch` | The resolved effort differs from the configured one. |
| `effort_clamped` | `mismatch` | The runtime clamped the requested effort. |
| `installed_effort_mismatch` | `mismatch` | Effort drift: Claude's installed agent frontmatter effort differs from the configured effort. |
| `installed_effort_differs` | `note` | Installed Claude frontmatter differs from the proposed project definition. |
| `project_effort_unverified` | `unknown` | Actual Claude effort for the project definition is unobserved. |
| `model_unknown` | `unknown` | The model expectation or the resolution is missing. |
| `effort_unknown` | `unknown` | The effort expectation or the resolution is missing. |
| `forwarded_may_override` | `unknown` | Forwarded child arguments may override inherited session effort. |
| `installed_effort_unknown` | `unknown` | The resolver supplied no installed-file evidence for Claude effort. |
| `inherit_depends_on_forwarded` | `unknown` | A requested inherited effort depends on forwarded session options. |
| `propagation_unknown` | `unknown` | Codex effort propagation is unsupported or unknown. |
| `unregistered_agent` | `unknown` | The agent is not in the installed GSD catalog. |
| `alias_equivalent` | `note` | A Claude model alias was confirmed equivalent by the installed catalog. |
| `inherits_session_effort` | `note` | The installed agent inherits the session effort. |

Read each role's `expected`, `resolved`, `project_definition` and `findings` together.
For `installed_effort_differs`, explain the installed source and the proposed local effort.
The next Claude launch refreshes owned definitions from the selected installation. A local ownership
conflict requires the user to reconcile the named file. Preserve user-authored files and leave global
agent definitions alone. Treat `project_effort_unverified` as missing evidence of actual execution.

## Other signals

| Signal | Cause | Do |
|---|---|---|
| `resolver_available: false` in `sessions` | No checked runtime had Node plus a usable `bin/lib/commands.cjs` in its installation | Explain that installed resolver comparisons were skipped. Report any marks based on launch records, reviewers or parent requests. Ask the user to install Node (and repair the GSD installation if Node is present) |
| `diagnostics` in a preview that mention Node or the resolver, with `complete: false` | Node is missing, or the installed GSD resolver is old or malformed | Tell the user to install Node; if it exists, update or repair GSD. Use the available rows and report which evidence is missing |
| `status.pending_recovery: true`, or `Pending configuration recovery` | An earlier write was interrupted; a journal (`.gsd-cli/local/journal.json`) records it | The next launch or `init` completes the recovery. Do not delete the journal, and do not edit the files it covers; if an external edit blocks replay, the user preserves copies and reconciles by hand. Previews are refused until then (`status` still works) |
| A launch is blocked by `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `CODEX_API_KEY` | A billing guard: the session or a selected reviewer would use that runtime with an API key set instead of subscription login | Tell the user to unset that variable in their shell for subscription login. Do not unset or read its value yourself. The guard applies to launches, not to read-only commands |
| `launch` is `null` for a session | No launch record matched (the session was not started by gsd-cli, or the record is missing) | Say the blueprint cannot be identified; do not guess |
| `differs_from_shipped` lists paths you did not edit | Local customization or a change in the starter since `init` | Report; do not "sync" the policy to the starter without the user asking |
