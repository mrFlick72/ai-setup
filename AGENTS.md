# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository. `CLAUDE.md` only imports it, so edit this file.

## Purpose

This repository is the single home for the owner's personal AI setup (hooks, skills and similar), to be distributed into other projects. Content here is meant to be consumed elsewhere, so it should not assume it is running inside this repository.

## Architecture

Claude Code is the main consumer, but other models and tools must be able to use this content too. Keep the content tool-neutral and the tool-specific parts thin:

- `skills/<name>/SKILL.md`: portable content. Write plain instructions with `name` and `description` frontmatter; avoid depending on Claude-only tool names or frontmatter unless the skill is inherently Claude-specific.
- `hooks/scripts/`: hook logic as standalone scripts. Keep the logic separate from parsing Claude's hook input, so another tool can call it.
- `hooks/hooks.json`: Claude Code adapter that wires events to those scripts, referenced as `"${CLAUDE_PLUGIN_ROOT}/hooks/scripts/<script>"`.
- `.claude-plugin/`: Claude Code adapter. The repository root is both the marketplace (`mrflick72`) and its only plugin (`ai-setup`).

Adapters for other tools should point at `skills/` and `hooks/scripts/`, not copy them.

`version` is deliberately omitted from the manifests, so the git commit identifies each release. Setting it would stop projects receiving updates until it is bumped. The validator's warning about it is expected.

## Commands

```bash
claude plugin validate .     # check the manifests
claude --plugin-dir .        # try the plugin without installing it

# from a consuming project (once this repository is pushed)
claude plugin marketplace add mrFlick72/ai-setup
claude plugin install ai-setup@mrflick72 --scope project
```
