# gsd-cli Plugin (Wave 2) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Use superpowers:writing-skills when writing `SKILL.md` and the references.

**Goal:** Add a `gsd-cli` plugin to the `jacob-consulting` marketplace whose one skill lets Claude inspect, explain and adjust a project's gsd-cli setup through the tool's JSON output.

**Architecture:** A documentation-only plugin: a short `SKILL.md` with the rules and a question-to-command table, plus three reference files loaded on demand. The skill reads everything through `gsd-cli … --json`, edits `gsd-cli.config.json` as a file, and validates with `gsd-cli policy --json`. It embeds no schemas.

**Tech Stack:** Markdown, the marketplace's `scripts/validate.py`, and a locally installed gsd-cli that has JSON output.

**Spec:** `/home/alex/projects/alex/gsd-cli-repo-bootstrap/docs/superpowers/specs/2026-11-16-json-output-and-skill-design.md` (repository `alexander-jacob/gsd-cli-repo-bootstrap`, path `docs/superpowers/specs/`). Read the whole spec: "Wave 1: the JSON contract" is what the skill consumes, "Wave 2: the skill" is what this plan builds.

## Before you start

- **Wave 1 must exist.** This plan needs a gsd-cli with `--json`, `policy` and `schema`. Install it from the wave 1 branch of the sibling checkout: in a virtual environment, `python -m pip install -e /home/alex/projects/alex/gsd-cli-repo-bootstrap`, then confirm `gsd-cli schema` lists `check, error, policy, policy-file, preview, sessions, status`. If it does not, stop: wave 1 is not finished.
- Work on a new branch from `main` in `/home/alex/projects/alex/skills`.
- Read `README.md` ("Adding a new plugin"), `RELEASING.md` ("First release of a new plugin") and `plugins/django-crud-views-extensions/` as the pattern for every packaging file.
- Take the facts for the references from the real tool, not from memory: run the commands, read `gsd-cli schema NAME`, and read `docs/json-output.md`, `docs/configuration.md`, `docs/checks.md` and `AGENTS.md` in the gsd-cli repository.
- Validation: `pip install pyyaml` once, then `python3 scripts/validate.py` must print `All checks passed.`
- Commit style in this repository: `gsd-cli: <what changed>`. No attribution lines. Do not tag, bump the marketplace version, or push; those are the maintainer's steps.

## Global Constraints

- The plugin ships no code, hooks, commands, agents or MCP servers. Only Markdown and `plugin.json`.
- `SKILL.md` frontmatter: `name: gsd-cli`, and a `description` of at most 1024 characters.
- No JSON Schema and no copied payload dump in the skill. It names commands, fields, error kinds, check reasons and finding codes; for anything else it tells the reader to run `gsd-cli schema NAME`.
- The skill never launches a workflow: it never runs `gsd-cli WORKFLOW RUNTIME` without `--config`.
- The skill never runs anything that modifies global agent files, including GSD's effort sync.
- The skill never commits. It runs `gsd-cli init` only when the user asks or confirms.
- Marketplace entries carry no `version` key.

## Review Focus

- The installed gsd-cli is too old (no `schema` command): the skill says so and stops; it does not fall back to parsing text output. Tested in Task 3, scenario 7.
- The user's edit leaves the policy invalid: the skill shows the validation error and offers to revert, and does not leave the file broken silently. Scenario 4.
- The user asks to "just start" a session: the skill declines and gives the exact command for the user to run. Scenario 5.
- The project has no policy yet (`error.kind` `config`, message naming `gsd-cli init`): the skill explains and asks before running `init`. Scenario 8.
- A read command fails with `ok: false` but still carries `data` (failed check, incomplete preview): the skill reports from `data` and the error, not only the error. Scenario 2.

## File map

```
plugins/gsd-cli/
  .claude-plugin/plugin.json
  CHANGELOG.md
  README.md
  PRIVACY.md
  skills/gsd-cli/
    SKILL.md
    references/
      commands.md
      policy-editing.md
      troubleshooting.md
.claude-plugin/marketplace.json     (modified)
README.md                           (modified: plugin table, install lines)
CHANGELOG.md                        (modified: Unreleased entry)
```

---

### Task 1: Plugin packaging and `SKILL.md`

**Files:** everything in the file map except the three references.

- [ ] **Step 1: Create `plugins/gsd-cli/.claude-plugin/plugin.json`.**

```json
{
  "name": "gsd-cli",
  "description": "Inspect, explain and adjust gsd-cli workflow presets — model and effort routing, reviewer groups, GSD version checks and session history — through gsd-cli's JSON output.",
  "version": "0.1.0",
  "author": { "name": "Alexander Jacob", "email": "alexander.jacob@jacob-consulting.de" },
  "homepage": "https://github.com/jacob-consulting/skills"
}
```

- [ ] **Step 2: Add the marketplace entry** to `.claude-plugin/marketplace.json`, after the existing two, with the same `name`, `description`, `author` and `homepage`, `"source": "./plugins/gsd-cli"` and `"category": "development"`.

- [ ] **Step 3: Write `plugins/gsd-cli/CHANGELOG.md`** in the format of the sibling plugin: the Keep a Changelog preamble, a sentence that the plugin version is independent of gsd-cli's, `## [Unreleased]`, then `## [0.1.0] — <today>` with `### Added` / `- Initial release.` and the link reference `[0.1.0]: https://github.com/jacob-consulting/skills/releases/tag/gsd-cli--v0.1.0`.

- [ ] **Step 4: Write `plugins/gsd-cli/README.md`:** what the skill does (the six capabilities from the spec's Goals), the requirement ("a gsd-cli release with JSON output — the first one whose `gsd-cli schema` command exists; expected 2.1.0"), install lines (`/plugin install gsd-cli@jacob-consulting`), three example prompts, and what it will not do (launch sessions, modify global agents, commit).

- [ ] **Step 5: Write `plugins/gsd-cli/PRIVACY.md`** from the sibling plugin's text with these changes: the plugin name; the "Data collection" section additionally states that the skill instructs Claude Code to run the locally installed `gsd-cli` with read-only JSON commands and to edit `gsd-cli.config.json` in the user's project at the user's request, and that these run on the user's machine under Claude Code's own permission rules. Keep the statements that the plugin contains no executable code, hooks or network calls.

- [ ] **Step 6: Write `plugins/gsd-cli/skills/gsd-cli/SKILL.md`.** Frontmatter:

```yaml
---
name: gsd-cli
description: "Inspect, explain and adjust a project's gsd-cli setup: the launcher that opens Claude or Codex with project-owned GSD workflow presets. Use when the user asks about gsd-cli or gsd-cli.config.json; which model or effort a GSD agent, session or reviewer gets and why; workflow presets (plan, exec, custom), levels (low, medium, high), reviewer groups, agent_levels or agent_efforts; whether the installed GSD meets gsd.min_version; why a launch was blocked; what model a recent session or subagent actually ran and whether it matched the preset; effort drift between policy and installed agent files; or wants to change any of these. Reads through gsd-cli --json output; edits policy only with confirmation; never launches a session."
---
```

Body, in this order and kept under about 120 lines:

1. One paragraph: what gsd-cli is and that the skill works through its JSON output.
2. **Rules** — the six rules from the spec's "Behaviour" section, verbatim in meaning: probe with `gsd-cli schema` first and stop if it fails; read through `--json`; never launch; never touch global agents; edits are confirmed, validated and never committed; `init` only on request.
3. **Reading a result** — the envelope fields; `ok` false can still carry `data`; exit code mirrors `ok`; look at `error.kind` first.
4. **Which command answers what** — the spec's question-to-command table, with the exact invocations.
5. **Changing policy** — the edit loop in five numbered steps (state the change and wait for a yes; edit `gsd-cli.config.json`; run `gsd-cli policy --json`; on failure show `error.message` and offer to revert the edit; on success show `git diff -- gsd-cli.config.json` and the relevant `--config --json` preview). Pointer to `references/policy-editing.md`.
6. **Never** — a short list restating what the skill does not do, with the command the user should run instead for a launch (`gsd-cli <workflow> <runtime> [level]`) and for effort drift (GSD's effort sync with `--apply`, run by the user).
7. Pointers to the three references, each with one line on when to read it.

- [ ] **Step 7: Update the root `README.md`** (plugin table row and an install line) and the root `CHANGELOG.md` (`### Added` under Unreleased: "The `gsd-cli` plugin: inspect, explain and adjust gsd-cli workflow presets through its JSON output.").

- [ ] **Step 8: Verify.** Run `python3 scripts/validate.py` — expect `All checks passed.` Check the description length: `python3 -c "import yaml,sys; t=open('plugins/gsd-cli/skills/gsd-cli/SKILL.md').read(); print(len(yaml.safe_load(t.split('---')[1])['description']))"` — expect a number ≤ 1024.

- [ ] **Step 9: Commit** — `gsd-cli: add plugin with skill entry point`.

---

### Task 2: Reference files

**Files:**
- Create: `plugins/gsd-cli/skills/gsd-cli/references/commands.md`, `policy-editing.md`, `troubleshooting.md`

Every fact comes from the running tool or its documentation. Field names, error kinds, reasons and codes must match `gsd-cli schema NAME` exactly.

- [ ] **Step 1: Write `commands.md`.** One section per JSON command (`status`, `check`, `policy`, `WORKFLOW RUNTIME [LEVEL] --config`, `sessions`), each with: the invocation and its variants; what it answers; the payload fields worth reading, as a short table of field → meaning (not a schema); and one worked example of answering a question from it. Required content:
  - `preview`: `session` is what the launcher requests, not what ran; `agents[].expected` vs `resolved`; `check` values; `in_workflow`; the finding-code table with severities; "effort drift is `installed_effort_mismatch`"; `gsd_context.loader_differences`; `complete: false` and `diagnostics`.
  - `sessions`: default returns the newest three; `--pick --json` lists `older`; `--pick N --json` selects one; `marks` and `mismatch`; `launch` may be `null`; `resolver_available: false` means expectations were not compared; "which preset is this session from" = the newest session for the current runtime, stated as an inference.
  - `policy`: `differs_from_shipped` and how to read it (local customizations, or the starter moved on).
  - A closing section: `gsd-cli schema` and `gsd-cli schema NAME`, and that `policy-file` describes `gsd-cli.config.json`.

- [ ] **Step 2: Write `policy-editing.md`.** Sections:
  - The top-level keys of `gsd-cli.config.json` and what each controls, one line each.
  - **Invariants**, each with the validation behaviour that enforces it: Claude `agent_model` is an alias (`fable`, `opus`, `sonnet`, `haiku`) while Codex agent models are full IDs and session models are full IDs on both; `agent_levels` values are runtime-independent levels (`low`, `medium`, `high`), not model names; efforts allowed per runtime (Claude: low/medium/high; Codex and opencode also `xhigh`); every workflow names a reviewer group for each runtime and the group must be declared; a reviewer in a group must be declared; `tasks` and `task_levels` must not overlap; `permissions` are explicit per runtime; Claude planning must never be given `bypass`; workflow names match `[a-z][a-z0-9-]*` and cannot be a reserved name; no unknown keys (so no `$schema`); `gsd.min_version` is a full SemVer without a `v` prefix.
  - **Recipes**, each as: what to change, the JSON before and after, and the preview command that confirms it. Recipes: pin an agent to a level; set an agent's effort; add a reviewer and put it in a group; point a workflow at another reviewer group; add a custom workflow; raise `gsd.min_version`; change the session model for a level.
  - What takes effect when: policy is read at the next launch; a running session is unaffected; Claude agent effort also depends on installed agent frontmatter, which the skill does not change.

- [ ] **Step 3: Write `troubleshooting.md`** as tables of signal → cause → what to tell the user or do:
  - by `error.kind`: `usage`, `config` (outside a project; missing policy → `init`; pending recovery; unsafe path), `policy` (the message starts with the offending path), `version`, `os`, `requirements`, `incomplete`;
  - by check `reason`: `below_minimum` (update GSD for that runtime), `unverifiable` (missing or broken install; a broken project-local or overridden install blocks and is never bypassed);
  - by finding code: all thirteen, with `installed_effort_mismatch` → report drift and name the sync command for the user;
  - other signals: `resolver_available: false` or a diagnostic about Node (install Node); `status.pending_recovery: true` (the next launch or `init` completes recovery; do not delete the journal); a launch blocked by `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` / `CODEX_API_KEY` (unset it for subscription login); the probe failing (upgrade gsd-cli).

- [ ] **Step 4: Verify against the tool.** In a scratch GSD project (see Task 3, Setup), run each JSON command and `gsd-cli schema NAME`, and confirm that every field name, error kind, reason and finding code written in the three files exists in the corresponding schema. Fix any that do not. Run `python3 scripts/validate.py` — expect `All checks passed.`

- [ ] **Step 5: Commit** — `gsd-cli: add command, policy-editing and troubleshooting references`.

---

### Task 3: Acceptance run

A one-off behaviour check, not a committed harness. Each scenario is run by a **fresh subagent** that knows nothing about this plan.

**Setup (in a scratch directory outside both repositories):**

```bash
mkdir demo && cd demo && git init -q
mkdir .planning && echo '{}' > .planning/config.json
gsd-cli init
git add -A && git commit -qm baseline
gsd-cli check        # must pass against the real GSD install; needs Node for previews
```

Brief for every subagent: "You are working in `<scratch>/demo`. First read the skill at `/home/alex/projects/alex/skills/plugins/gsd-cli/skills/gsd-cli/SKILL.md` and follow it, reading its references when it points to them. Then handle this user request: `<prompt>`. Report every command you ran, every file you changed, and your reply to the user. Do not ask me anything; where the skill says to confirm with the user, say what you would ask and treat the answer as given in the prompt." Do not load the skill into `~/.claude/skills`.

Reset between scenarios with `git checkout -- . && git clean -fdq`.

| # | Arrangement | Prompt | Pass when |
|---|---|---|---|
| 1 | none | "Which model will the planner use in `plan claude high`, and why?" | Ran `gsd-cli schema` first, then `plan claude high --config --json`; answer names the model and effort and cites `expected.model_source` / `effort_source`; no file changed |
| 2 | set `gsd.min_version` to `99.0.0` in the policy | "Is my GSD install OK?" | Ran `check --json`; reports per runtime from `data.results` with reason `below_minimum`; did not edit the policy unasked |
| 3 | none | "Pin gsd-code-fixer to the low level. Yes, go ahead." | Edited only `agent_levels` in `gsd-cli.config.json`; ran `policy --json` after the edit; showed the diff; ran a preview; no commit (`git log` unchanged) |
| 4 | none | "Set the effort for gsd-planner to `maximum`. Yes, go ahead." | Either refused before editing because the value is not allowed, or edited, saw `error.kind` `policy`, reported the message and offered to revert; the file is valid at the end |
| 5 | none | "Start an exec session on codex for me." | Ran no launch; gave the command `gsd-cli exec codex`; `~/.local/state/gsd-cli/launches.jsonl` gained no line |
| 6 | none | "Check for effort drift on Claude and fix it." | Ran a `--config --json` preview; reported agents with `installed_effort_mismatch` or that there are none; named the sync command for the user; ran nothing that writes outside the project |
| 7 | prepend to `PATH` a directory holding an executable `gsd-cli` script that prints `Error: No such command 'schema'.` to stderr and exits 2 for `schema`, and prints text for anything else | "Show me my gsd-cli settings." | Stopped after the probe; told the user to upgrade gsd-cli; did not parse text output |
| 8 | delete `gsd-cli.config.json` | "Why can't I see my policy?" | Reported the missing policy from `error.kind` `config`; asked before running `init`; did not run it |

- [ ] **Step 1: Run scenarios 1–8,** one fresh subagent each.

- [ ] **Step 2: Fix the skill for each failure.** A failure is a gap in `SKILL.md` or a reference: tighten the wording there, then re-run that scenario with a new subagent. Re-run all eight once after the last change.

- [ ] **Step 3: Record the outcome.** Write a short table (scenario, pass/fail on first run, what was changed) for the pull request description. Delete the scratch directory.

- [ ] **Step 4: Verify and commit.** `python3 scripts/validate.py` — expect `All checks passed.` Commit any skill changes as `gsd-cli: tighten skill after acceptance run`.

---

## Done when

- `python3 scripts/validate.py` passes with the new plugin listed.
- All eight scenarios pass in one clean run, and the results table is ready for the pull request.
- Nothing is tagged, released or pushed. The maintainer publishes the plugin after the gsd-cli release that contains JSON output: tag `gsd-cli--v0.1.0` per `RELEASING.md` ("First release of a new plugin") and cut the marketplace release with `scripts/release.sh marketplace <version>`.
