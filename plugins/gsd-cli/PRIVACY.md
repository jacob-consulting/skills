# Privacy Policy — gsd-cli (Claude Code plugin)

_Last updated: 2026-11-16_

The `gsd-cli` plugin is **documentation only**. It bundles a single Claude Code skill
(`SKILL.md` and Markdown reference files) that provides guidance for inspecting and adjusting a project's
`gsd-cli` setup.

## Data collection

This plugin **collects, stores, and transmits no user data.**

- It contains **no** MCP servers, hooks, commands, agents, executable code, or network calls.
- It has no telemetry, analytics, tracking, or logging.
- It does not read, upload, or share your code, files, prompts, or any other information.

The skill instructs Claude Code to run the locally installed `gsd-cli` with read-only JSON commands, and to edit
`.gsd-cli/policy.json` in your project at your request. It also runs `gsd-cli init`, which writes project files, when you
ask. These actions run on your machine under Claude Code's own
permission rules; the plugin itself neither runs nor observes them.

The plugin is inert content that Claude Code reads locally. Any processing of your prompts and
code is performed by Claude Code and Anthropic's models under
[Anthropic's privacy policy](https://www.anthropic.com/legal/privacy) — not by this plugin.

## Publisher

Jacob Consulting GmbH — see the company
[Datenschutzerklärung](https://jacob-consulting.de/#datasecurity).

## Contact

Alexander Jacob — <alexander.jacob@jacob-consulting.de>
