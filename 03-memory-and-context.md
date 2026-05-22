# Memory & Context

Claude Code has two complementary systems for carrying knowledge across sessions: **CLAUDE.md files** (you write them) and **auto memory** (Claude writes them). Both load into every new session automatically.

---

## CLAUDE.md Files

A CLAUDE.md file is a plain markdown file that Claude reads at the start of every session. Think of it as a project brief — the things you'd tell a new developer on their first day.

### Where to put them

| Location | Scope | Shared? |
|----------|-------|---------|
| `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) | Every session on this machine | Via IT/MDM |
| `~/.claude/CLAUDE.md` | All your projects | Just you |
| `./CLAUDE.md` or `./.claude/CLAUDE.md` | This project | Team (commit it) |
| `./CLAUDE.local.md` | This project | Just you (gitignore it) |

For most teams: commit a `CLAUDE.md` at the project root. Individuals add personal preferences to `CLAUDE.local.md` (add to `.gitignore`).

### What to put in CLAUDE.md

Good candidates:
```markdown
## Build & Test
- Build: `dotnet build`
- Test: `dotnet test`
- Lint: `dotnet format --verify-no-changes`

## Architecture
- API layer: `src/Api/` — ASP.NET minimal API controllers
- Domain: `src/Domain/` — pure C# business logic, no infrastructure deps
- Infrastructure: `src/Infrastructure/` — EF Core, Azure SDK calls

## Conventions
- Use Result<T> pattern for error handling, never throw from domain
- All endpoints require authentication via `[Authorize]` unless explicitly opted out
- Integration tests live in `tests/Integration/`, unit tests in `tests/Unit/`
- New migrations: `dotnet ef migrations add <Name> --project src/Infrastructure`
```

**Keep it under 200 lines.** Longer files consume more context and Claude follows them less reliably. Use [path-scoped rules](#path-scoped-rules) for instructions that only apply to certain parts of the codebase.

### /init to generate a starter

Run `/init` inside a session to have Claude analyse your codebase and generate a CLAUDE.md automatically. It discovers build commands, test instructions, and conventions. Refine from there with things Claude wouldn't discover on its own.

### Importing other files

Use `@path/to/file` syntax to import content from other files:

```markdown
See @README.md for project overview.
See @docs/architecture.md for system design decisions.
```

Imported files load into context at startup alongside CLAUDE.md.

---

## Path-Scoped Rules (`.claude/rules/`)

For larger projects, break instructions into topic files in `.claude/rules/`:

```
.claude/
├── CLAUDE.md          # General project instructions
└── rules/
    ├── testing.md     # Testing conventions
    ├── api-design.md  # API patterns
    └── security.md    # Security requirements
```

You can also scope rules to specific file patterns using frontmatter — they only load when Claude is working with matching files:

```markdown
---
paths:
  - "src/api/**/*.cs"
---

# API Guidelines
- All endpoints must validate input using FluentValidation
- Return ProblemDetails for all error responses
```

This keeps context lean — API rules only load when Claude is touching API files.

---

## Auto Memory

Auto memory lets Claude accumulate knowledge across sessions without you writing anything. Claude saves notes about your project as it works — build commands it discovers, debugging patterns, architecture notes, preferences it picks up from your corrections.

**Stored at:** `~/.claude/projects/<repo>/memory/`

The `MEMORY.md` index (first 200 lines) loads into every session. Topic files (`debugging.md`, `api-conventions.md`, etc.) load on demand.

**View and edit:** Run `/memory` in any session to browse all loaded CLAUDE.md files and the auto memory folder. You can edit or delete anything — it's plain markdown.

### Asking Claude to remember something
```
Remember that this project uses integration tests against a real SQL Server — never mock the database.
```
Claude saves it to auto memory. Or you can say "add this to CLAUDE.md" and it'll write it there instead.

---

## Settings Files

Settings control Claude's behaviour (permissions, model, environment variables). Same four-level scope as CLAUDE.md:

| File | Scope |
|------|-------|
| `~/.claude/settings.json` | You, all projects |
| `.claude/settings.json` | Team, this project (commit to git) |
| `.claude/settings.local.json` | You, this project (gitignore) |
| Managed policy location | Organisation-wide |

### Key settings you'll actually use

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(dotnet build)",
      "Bash(dotnet test *)",
      "Bash(dotnet format *)",
      "Bash(git status)",
      "Bash(git log *)",
      "Bash(git diff *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

Permission rules use `Tool` or `Tool(specifier)` syntax. `*` is a wildcard. Evaluation order: deny → ask → allow (first match wins).

Use `/config` inside a session to view and modify settings interactively.
