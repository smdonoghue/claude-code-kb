# Claude Code Knowledge Base

A practical reference for developers getting the most out of Claude Code — from first install through advanced team workflows.

> **Keep current:** Claude Code evolves fast. This guide was written against the current docs at [code.claude.com/docs](https://code.claude.com/docs). When in doubt, the official docs are authoritative.

---

## Contents

| File | What it covers |
|------|----------------|
| [01 — Getting Started](01-getting-started.md) | Installation, interfaces, first session |
| [02 — Core Concepts](02-core-concepts.md) | How Claude Code thinks and works |
| [03 — Memory & Context](03-memory-and-context.md) | CLAUDE.md, auto memory, settings files |
| [04 — Effective Prompting](04-effective-prompting.md) | How to communicate to get good results |
| [Workflow: New Project](workflows/new-project.md) | Starting a greenfield project |
| [Workflow: New Feature](workflows/new-feature.md) | Adding features to existing code |
| [Workflow: Bug Fixing](workflows/bug-fixing.md) | Diagnosing and fixing bugs |
| [05 — Skills & Commands](05-skills-and-commands.md) | Slash commands and custom skills |
| [06 — Hooks](06-hooks.md) | Automating actions around Claude's work |
| [07 — Advanced Features](07-advanced.md) | MCP, subagents, CLI scripting, scheduling |
| [08 — Team Setup](08-team-setup.md) | CLAUDE.md, settings, conventions for teams |
| [09 — Azure DevOps](09-azure-devops.md) | MCP setup, work items, pipelines, PR workflow |
| [10 — ReSharper](10-resharper.md) | CleanupCode/InspectCode CLI, hooks, CI pipeline integration |
| [11 — Token Optimisation](11-token-optimisation.md) | Tracking usage, reducing cost, caching, team controls |
| [12 — Interfaces](12-interfaces.md) | VS Code, JetBrains, Desktop app, web, iOS, session handoff |

---

## The 20% That Gets You 80%

If you read nothing else, start here:

1. **CLAUDE.md is your project brief** — a markdown file at your repo root that Claude reads at the start of every session. Use it for build commands, conventions, architecture notes. See [Memory & Context](03-memory-and-context.md).

2. **Give Claude context, not just instructions** — paste full error messages, point to specific files, describe the *why* not just the *what*. See [Effective Prompting](04-effective-prompting.md).

3. **Use plan mode for complex tasks** — say "plan before you code" or type `/plan`. Review the plan, redirect it, then let Claude execute. Avoids large, wrong diffs.

4. **Permissions default to prompt-on-use** — Claude will ask before running commands or editing files. You can pre-approve common operations in `.claude/settings.json`.

5. **Each session starts fresh** — nothing persists automatically except CLAUDE.md and auto memory. If context matters across sessions, write it down somewhere Claude can read it.
