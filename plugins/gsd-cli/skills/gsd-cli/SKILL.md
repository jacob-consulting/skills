---
name: gsd-cli
description: "Inspect, explain and adjust a project's gsd-cli setup: the launcher that opens Claude or Codex with project-owned GSD workflow presets. Use when the user asks about gsd-cli or gsd-cli.config.json; which model or effort a GSD agent, session or reviewer gets and why; workflow presets (plan, exec, custom), levels (low, medium, high), reviewer groups, agent_levels or agent_efforts; whether the installed GSD meets gsd.min_version; why a launch was blocked; what model a recent session or subagent actually ran and whether it matched the preset; effort drift between policy and installed agent files; or wants to change any of these. Reads through gsd-cli --json output; edits policy only with confirmation; never launches a session."
---

# gsd-cli

gsd-cli is a launcher that opens Claude or Codex with workflow presets owned by the project in
`gsd-cli.config.json` (model, effort, permissions and reviewer groups per workflow and level). This skill answers
questions about that setup and edits the policy, always through gsd-cli's `--json` output rather than by parsing text.

## Rules

1. **Probe first.** Run `gsd-cli --version`. It must print `gsd-cli X.Y.Z` with a version of 2.1.1 or later. If the
   command fails, prints `unknown` or an older version, say gsd-cli 2.1.1 or later is required and stop. Do not fall
   back to parsing text.
2. **Read through JSON.** Use `--json` for every read. Run `gsd-cli schema NAME` only when a field's meaning is unclear.
3. **Never launch.** Do not run `gsd-cli WORKFLOW RUNTIME` without `--config`.
4. **Never touch global agents.** Report effort drift and name the fix for the user to run (see Never).
5. **Edits are confirmed and validated.** Follow "Changing policy" below. Never commit.
6. **`init` only on request.** It writes files. Run it only when the user asks or after they confirm.

## Reading a result

Every `--json` call prints one object: `schema_version`, `command`, `ok`, `data`, `error`.

- The exit code mirrors `ok`. `error` is `null` on success, otherwise `{kind, message}`.
- Look at `error.kind` first (`usage`, `config`, `policy`, `version`, `os`, `requirements`, `incomplete`).
- `ok: false` can still carry `data`: a failed `check` lists every result, an `incomplete` preview is still useful.
- Branch on `kind`, `reason`, `code` and `severity`, never on `message` wording.

## Which command answers what

| The user wants | Command |
|---|---|
| Current settings, pending recovery | `gsd-cli status --json` |
| Policy, local customizations, drift from the starter | `gsd-cli policy --json` |
| Is my GSD install good enough | `gsd-cli check [claude\|codex] --json` |
| What a preset would launch; why an agent gets a model or effort; effort drift | `gsd-cli WORKFLOW RUNTIME [LEVEL] --config --json` |
| What recent sessions actually ran, mismatches, which preset a session came from | `gsd-cli sessions [claude\|codex] [--pick [N]] --json` |

Effort drift is an entry in the preview's `agents` with a finding whose `code` is `installed_effort_mismatch`.
For older sessions use `sessions --pick --json` to list them, then `--pick N --json`; it never prompts.

## Changing policy

1. State the exact change (key, old value, new value) and wait for a yes. A yes covers only that change. If a
   requested value is not allowed (invariants in `references/policy-editing.md`, or `gsd-cli schema policy-file`),
   say so, list the allowed values and ask which one; do not substitute a value and do not edit.
2. Edit `gsd-cli.config.json`.
3. Run `gsd-cli policy --json`.
4. On failure, show `error.message` (it starts with the offending path) and offer to revert the edit.
5. On success, show `git diff -- gsd-cli.config.json` and the relevant `--config --json` preview to confirm the effect.

Read `references/policy-editing.md` before editing; it holds the invariants and recipes.

## Never

- Launch a session. Give the user the command to run: `gsd-cli <workflow> <runtime> [level]`.
- Run GSD's effort sync, or anything else that modifies global agent files. Report the drift and tell the user to
  run GSD's effort sync (preview with `--dry-run`, then `--apply`) themselves; the exact command is in
  `references/troubleshooting.md`.
- Commit, tag or push.
- Run `init` unasked, or edit anything other than `gsd-cli.config.json`.

## References

- `references/commands.md` — read when you need an exact invocation, payload field or error kind.
- `references/policy-editing.md` — read before any policy edit: structure, invariants, edit recipes.
- `references/troubleshooting.md` — read when a check, launch or preview fails: failure, cause, fix.
