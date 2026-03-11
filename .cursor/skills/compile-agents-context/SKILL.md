---
name: compile-agents-context
description: "Generate or refresh AGENTS.md for a repository. Use when a user asks to run or replicate `/init`, document project context, catalog agents/skills, or set up AGENTS.md maintenance."
---

# Compile AGENTS Context

Create and maintain `AGENTS.md` as a living map of project context and the agent/skill ecosystem.

## Inputs

Accept these optional controls when provided by the user:
- `scan_depth`: `shallow` | `medium` | `deep` (default: `medium`)
- `include_dependencies`: `true` | `false` (default: `true`)
- `auto_watch`: `true` | `false` (default: `true`)

If not provided, use defaults.

## Process

1. Analyze project structure, purpose, stack, and workflow patterns.
2. Discover agents and skills across common locations (`.cursor/`, `.agents/`, `agents/`, prompts folders).
3. Extract conventions (style, architecture, testing, build/deploy patterns).
4. Generate `AGENTS.md` using guidance from `../context-compilation-guide/SKILL.md`.
5. If `auto_watch` is `true`, create or update `.cursor/rules/agents-maintainer.md`.

## Output Requirements

- Produce a complete `AGENTS.md` with concrete, repository-specific details.
- Avoid placeholders when discoverable data exists.
- Include skill registry entries with accurate paths to `SKILL.md` files.
- Return a short summary of:
  - Files created/updated
  - Agent/skill counts discovered
  - Any assumptions or missing data

## Quality Bar

- Prefer verifiable facts from repository files over guesses.
- Keep sections concise but actionable.
- Ensure paths and names are exact so other agents can use them directly.
