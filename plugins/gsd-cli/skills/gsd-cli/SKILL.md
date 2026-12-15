---
name: gsd-cli
description: "Use when inspecting or changing a project's gsd-cli setup, runtime blueprints, session or per-agent models and efforts, shared reviewers, project-local Claude agent definitions, GSD installation checks, or model and effort evidence in session history."
---

# gsd-cli

gsd-cli opens Claude Code or Codex with a named blueprint from the project's `.gsd-cli/policy.json`.
Use the selected runtime and blueprint for every routing question. Each runtime has its own names and shared reviewers.

## Rules

1. **Probe first.** Run `gsd-cli --version`. It must print `gsd-cli X.Y.Z` with a version of 4.0.0 or later. If the
   command fails, prints `unknown` or an older version, say gsd-cli 4.0.0 or later is required and stop. Do not fall
   back to parsing text.
2. **Read through JSON.** Use `--json` for status, policy, check, previews and sessions. The version and schema probes have their own output formats. Run `gsd-cli schema NAME` only when a field's meaning is unclear.
3. **Never launch.** Do not run `gsd-cli RUNTIME BLUEPRINT` without `--config`.
4. **Never touch global agents.** Use the preview to explain proposed project-local definitions and the available resolver evidence.
5. **Edits are confirmed and validated.** Follow "Changing policy" below. Never commit.
6. **`init` only on request.** It writes files. Run it only when the user asks or after they confirm.

## Reading a result

Check for envelope version 2 before interpreting these fields. Every `--json` call prints one object containing `schema_version`, `command`, `ok`, `data`, `error`.

- The exit code mirrors `ok`. `error` is `null` on success, otherwise `{kind, message}`.
- Look at `error.kind` first (`usage`, `config`, `policy`, `version`, `os`, `requirements`, `incomplete`).
- `ok: false` can still carry `data`: a failed `check` lists every result, a failed `docs --check` lists every page, an `incomplete` preview is still useful.
- Branch on `kind`, `reason`, `code` and `severity`, never on `message` wording.

## Which command answers what

| The user wants | Command |
|---|---|
| Current settings, pending recovery | `gsd-cli status --json` |
| Policy, local customizations, drift from the starter | `gsd-cli policy --json` |
| Is my GSD install good enough | `gsd-cli check [claude\|codex] --json` |
| What a blueprint requests and which policy path supplied each field | `gsd-cli RUNTIME BLUEPRINT --config --json` |
| What recent sessions actually ran, mismatches, which blueprint a session used | `gsd-cli sessions [claude\|codex] [--pick [N]] --json` |
| Whether the committed blueprint pages in `.gsd-cli/docs/` are current | `gsd-cli docs --check --json` (read-only). To write or refresh the pages, give the user `gsd-cli docs` to run; it writes `.gsd-cli/docs/` |
| Watch `/gsd-review` reviewers' findings as they arrive, or reread past review runs and reviewers' session logs | Give the user `gsd-cli tui [--phase PHASE]` to run: it is an interactive, read-only viewer with no `--json`, and needs the `tui` extra. gsd-cli is not on PyPI, so the extra comes from the release wheel of the probed version X.Y.Z: `pipx install --force 'gsd-workflow-cli[tui] @ https://github.com/alexander-jacob/gsd-cli-repo-bootstrap/releases/download/vX.Y.Z/gsd_workflow_cli-X.Y.Z-py3-none-any.whl'`. Do not run it yourself |

Discover blueprint names in `data.policy.runtimes.<runtime>.blueprints` from `policy --json`.
For example, preview `gsd-cli codex high --config --json` if that name exists. For the executor, select the row in
`data.agents` whose `agent` is `gsd-executor` and read `expected.effort` and `expected.effort_source`.
For Claude, inspect that row's `project_definition`, `resolved` and `findings`. Installed frontmatter can
differ from the proposed project file. Report `project_effort_unverified` when actual effort is unobserved.
For older sessions use `sessions --pick --json` to list them, then `--pick N --json`; it never prompts.

## Changing policy

1. State the exact change (key, old value, new value) and wait for a yes. A yes covers only that change. If a
   requested value is not allowed (invariants in `references/policy-editing.md`, or `gsd-cli schema policy-file`),
   say so, list the allowed values and ask which one; do not substitute a value and do not edit.
2. Edit `.gsd-cli/policy.json`.
3. Run `gsd-cli policy --json`.
4. On failure, show `error.message` (it starts with the offending path) and offer to revert the edit.
5. On success, show `git diff -- .gsd-cli/policy.json` and the relevant `--config --json` preview to confirm the effect.

Read `references/policy-editing.md` before editing; it holds the invariants and recipes.

## Never

- Launch a session. Give the user `gsd-cli <runtime> <blueprint>` to run. Both runtimes bypass permission prompts by default. Append `--secure` when normal permissions are wanted.
- Edit generated project agent files or synchronize global agents. The launcher manages its owned files on launch.
- Commit, tag or push.
- Run `init` unasked, or edit anything other than `.gsd-cli/policy.json`.

## References

- `references/commands.md` — read when you need an exact invocation, payload field or error kind.
- `references/policy-editing.md` — read before any policy edit: structure, invariants, edit recipes.
- `references/troubleshooting.md` — read when a check, launch or preview fails: failure, cause, fix.
