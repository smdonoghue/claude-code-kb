# Workflow: Starting a New Project

Use this flow when spinning up a greenfield project. The goal is to get Claude aligned on your architecture, conventions, and tooling from the start — so you don't have to keep re-explaining it.

---

## Phase 1: Scaffold

Start with a focused brief. The more concrete, the better:

```
Create a new ASP.NET Core 9 Web API project called "EnergyMonitor".

Tech stack:
- C# minimal API endpoints
- MediatR for CQRS
- EF Core with SQL Server
- FluentValidation for request validation
- Serilog for structured logging
- xUnit + Testcontainers for integration tests

Structure:
- src/EnergyMonitor.Api          — API project (endpoints, middleware)
- src/EnergyMonitor.Application  — MediatR handlers, DTOs, interfaces
- src/EnergyMonitor.Domain       — Pure domain model, no deps
- src/EnergyMonitor.Infrastructure — EF Core, external services
- tests/EnergyMonitor.Unit
- tests/EnergyMonitor.Integration

Follow vertical slice architecture. Don't create a solution file yet — I'll do that.
```

Let Claude scaffold, then review the structure before asking it to add functionality.

---

## Phase 2: Generate CLAUDE.md

Once the project has some shape, run `/init`. Claude will:
- Discover your build and test commands
- Document the project structure
- Capture any conventions it can infer

Then **extend it** with things Claude wouldn't discover on its own:
- Business domain concepts
- Why certain architectural decisions were made
- Any "never do X" rules
- External system URLs/conventions your project depends on

Example additions to the generated CLAUDE.md:
```markdown
## Domain Context
This is an energy management system. Key concepts:
- Meter: a physical device at a site
- Reading: a timestamped energy value from a meter
- Site: a building or facility with one or more meters
- Tariff: the pricing structure applied to a site

## Conventions
- Never use raw kWh — always use our `EnergyValue` value object which enforces decimal precision
- Readings from meters are immutable once stored
- All timestamps are stored in UTC; display conversion happens in the frontend

## External Dependencies
- Azure Service Bus: energy reading ingestion (see docs/service-bus.md)
- Meterpoint API: meter registration (credentials in Azure Key Vault, not env vars)
```

---

## Phase 3: Set Up Permissions

Add a `.claude/settings.json` at the project root so the team doesn't get prompted for routine operations:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(dotnet build *)",
      "Bash(dotnet test *)",
      "Bash(dotnet format *)",
      "Bash(dotnet ef *)",
      "Bash(git status)",
      "Bash(git log *)",
      "Bash(git diff *)",
      "Bash(git add *)",
      "Bash(git commit *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(**/appsettings.Production.json)"
    ]
  }
}
```

Commit this alongside CLAUDE.md so the whole team gets the same experience.

---

## Phase 4: Build Iteratively

Don't ask for the whole system upfront. Work in vertical slices:

1. First slice: "Implement the `RegisterMeter` feature end-to-end — domain model, command handler, endpoint, and integration test."
2. Second slice: "Implement `SubmitReading`..."
3. And so on.

After each slice: review the diff, run the tests, and check the code follows your conventions before moving on. It's much easier to correct course early than to undo 10 features of wrong patterns.

---

## Phase 5: Establish Patterns Early

The first few features set the template for everything that follows. Be deliberate:

- If you want FluentValidation everywhere, make sure the first command uses it
- If you want a specific error handling pattern, establish it in slice 1
- If you have naming conventions (e.g. `*Command`, `*Query`, `*Handler`), enforce them now

Once Claude has seen good examples in your codebase, it will follow them. If the first examples are inconsistent, everything after will be too.

---

## Tips

- **Use `/review` after each significant chunk** — Claude will do a code review on what it just wrote
- **Run tests as part of the prompt** — "implement X and run the tests to verify" keeps you from accumulating broken code
- **Don't skip CLAUDE.md** — teams that skip it spend the first 5 minutes of every session re-explaining the project
