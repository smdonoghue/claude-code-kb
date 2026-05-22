# Team Setup

Getting the team using Claude Code consistently is mostly about three files: `CLAUDE.md`, `.claude/settings.json`, and optionally some shared skills. Set these up once and everyone benefits.

---

## The Files to Commit

```
your-repo/
├── CLAUDE.md                        # Project brief — commit this
├── .claude/
│   ├── settings.json                # Shared permissions — commit this
│   ├── settings.local.json          # Personal settings — gitignore this
│   └── skills/                      # Shared team skills — commit these
│       ├── pr-checklist/
│       │   └── SKILL.md
│       └── add-feature/
│           └── SKILL.md
```

Add to `.gitignore`:
```
CLAUDE.local.md
.claude/settings.local.json
```

---

## Writing a Good Team CLAUDE.md

A good project CLAUDE.md reads like an onboarding doc for a new developer. Cover:

### 1. Build and test commands

```markdown
## Commands
- Build: `dotnet build src/EnergyMonitor.sln`
- Test all: `dotnet test src/EnergyMonitor.sln`
- Test fast (unit only): `dotnet test tests/EnergyMonitor.Unit`
- Format: `dotnet format src/EnergyMonitor.sln`
- New migration: `dotnet ef migrations add <Name> --project src/EnergyMonitor.Infrastructure --startup-project src/EnergyMonitor.Api`
```

### 2. Project structure

```markdown
## Structure
- `src/EnergyMonitor.Api` — Minimal API endpoints and middleware
- `src/EnergyMonitor.Application` — MediatR handlers, DTOs, service interfaces
- `src/EnergyMonitor.Domain` — Pure domain model. Zero infrastructure dependencies.
- `src/EnergyMonitor.Infrastructure` — EF Core, Azure SDKs, external service implementations
- `tests/EnergyMonitor.Unit` — Pure unit tests. No I/O.
- `tests/EnergyMonitor.Integration` — Tests against a real SQL Server via Testcontainers.
```

### 3. Conventions Claude wouldn't infer

```markdown
## Conventions
- Never throw exceptions from domain — use Result<T, Error> pattern (see Domain/Shared/Result.cs)
- All API endpoints require `[Authorize]` unless decorated with `[AllowAnonymous]`
- Repository interfaces live in Application, implementations in Infrastructure
- Use `IDateTimeService` (not `DateTime.Now` or `DateTimeOffset.Now`) for testability
- Azure Key Vault for secrets in all environments — never appsettings for secrets
```

### 4. Domain knowledge

```markdown
## Domain
This is an energy management platform. Key terms:
- **Meter**: A physical measuring device at a site. Has a unique MPAN (Meter Point Admin Number).
- **Reading**: A timestamped energy value submitted by a meter. Immutable once stored.
- **Site**: A building or facility. Has one or more meters.
- **Tariff**: Pricing structure applied to a site. Sites can have overlapping tariffs with priority rules.
- **Standing charge**: Fixed daily charge regardless of consumption.
```

### 5. Things to avoid

```markdown
## Don't Do
- Don't mock the database in integration tests — we learned the hard way
- Don't add configuration values to appsettings.json — use Key Vault references
- Don't change the public API of any service marked with `// External API` 
- Don't add sync-over-async (`Task.Result`, `.Wait()`) — this has caused deadlocks before
```

---

## Shared Settings (`.claude/settings.json`)

Pre-approve the operations your team runs constantly so no one gets friction on routine tasks:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(dotnet build *)",
      "Bash(dotnet test *)",
      "Bash(dotnet format *)",
      "Bash(dotnet ef migrations *)",
      "Bash(git status)",
      "Bash(git log *)",
      "Bash(git diff *)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git checkout *)",
      "Bash(git branch *)",
      "Bash(npm *)",
      "Bash(npx *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(**/appsettings.Production.json)",
      "Read(**/appsettings.Staging.json)"
    ]
  }
}
```

---

## Shared Team Skills

Skills in `.claude/skills/` are available to everyone who checks out the repo. Build them for your most common workflows:

### PR checklist skill

`.claude/skills/pr-ready/SKILL.md`:
```yaml
---
description: Check if the current changes are ready to raise as a PR. Run before opening a pull request.
---

Check the current changes against our PR checklist:

!`git diff main --stat`
!`git log main.. --oneline`

## Checklist

1. **Tests passing**: Run `dotnet test` and confirm no failures
2. **New code covered**: Is new behaviour tested?
3. **No secrets**: Check for hardcoded credentials, connection strings, or tokens
4. **CLAUDE.md current**: Does this change require an update to CLAUDE.md?
5. **Breaking changes**: Any changes to public API surface? Are callers updated?
6. **Logging**: Important operations logged? Sensitive data excluded?
7. **Migration**: If DB changes, is the migration backward-compatible?

Report each item with ✅ / ⚠️ / ❌ and a short explanation.
```

---

## Personal Settings (`.claude/settings.local.json`)

Each developer's personal preferences. Gitignored — doesn't affect teammates:

```json
{
  "permissions": {
    "allow": [
      "Bash(git push *)"
    ]
  }
}
```

---

## Onboarding Developers

The simplest onboarding: "Install Claude Code, run `claude` in the repo, then run `/init`."

But document what they should know upfront:
1. Read `CLAUDE.md` before their first session — it contains the project conventions
2. Review `.claude/settings.json` so they understand what's pre-approved
3. Check `.claude/skills/` for team-specific slash commands
4. Run `/memory` to see what's loaded into their session

---

## Keeping CLAUDE.md Healthy

CLAUDE.md rots if you never maintain it. Review it:
- When a new developer asks a question Claude should have known
- When Claude makes the same mistake twice (add a "don't do X" rule)
- After major architectural changes
- Quarterly, to remove outdated content

A rule of thumb: if you found yourself correcting Claude three times for the same thing, it belongs in CLAUDE.md.
