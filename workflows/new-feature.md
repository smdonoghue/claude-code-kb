# Workflow: Adding a New Feature

Use this flow when extending an existing codebase with new functionality.

---

## Before You Start

The most common mistake is jumping straight to "implement X" without orienting Claude first. A few seconds of setup pays off.

### Step 1: Orient Claude to the relevant code

```
I'm going to add a carbon reporting feature to this project. Before writing any code,
read these files to understand the existing patterns:

- src/EnergyMonitor.Application/Features/Readings/GetReadings.cs (command/query pattern)
- src/EnergyMonitor.Api/Endpoints/ReadingsEndpoints.cs (endpoint registration pattern)
- src/EnergyMonitor.Infrastructure/Persistence/ReadingsRepository.cs (data access pattern)
- tests/EnergyMonitor.Integration/Features/ReadingsTests.cs (test pattern)

Confirm you've read and understood these before we proceed.
```

### Step 2: Describe the feature with acceptance criteria

Vague: "Add carbon reporting"

Good:
```
Add a carbon intensity report feature:

- New endpoint: GET /api/sites/{siteId}/carbon-report?from={date}&to={date}
- Returns: total kWh consumed, estimated kg CO2 (using a fixed factor of 0.233 kgCO2/kWh),
  breakdown by day
- Requires authentication (same as existing endpoints)
- Returns 404 if siteId doesn't exist, 400 if date range is invalid or >90 days
- Unit test: carbon calculation logic
- Integration test: happy path and the 404/400 error cases

Follow the exact same patterns as the Readings feature.
```

---

## During Implementation

### Ask for a plan first on anything non-trivial

```
Before writing any code, outline your implementation plan: which files you'll create,
which you'll modify, and in what order.
```

Review the plan. Ask questions. Redirect if something looks wrong. Then:

```
That looks good. Go ahead.
```

### Review as you go, not just at the end

If Claude is implementing file-by-file, review each file before asking it to move on. It's much easier to catch a wrong pattern in one file than to untangle it from five.

### Keep Claude honest about tests

Claude will often write tests that pass trivially or don't actually test the right thing. Be explicit:

```
The tests should actually exercise the carbon calculation — not just assert the endpoint
returns 200. Make sure the test data produces a predictable output you can assert against.
```

---

## Handling "Fit Into Existing Patterns"

The best prompt you can give is a reference to existing, working code in the same codebase:

```
Add the ExportReport feature. Follow the exact same structure as ExportReadings in:
- src/EnergyMonitor.Application/Features/Readings/ExportReadings.cs
- src/EnergyMonitor.Api/Endpoints/ReadingsEndpoints.cs (the export endpoint)
```

This works better than describing the pattern abstractly, because Claude can read the existing code directly.

---

## Handling Constraints

Always state constraints upfront — don't let Claude design around them and then tell it:

```
Add the feature without:
- Changing the database schema (we're in a release freeze)
- Adding new NuGet packages
- Modifying the existing Readings endpoints (they're used by external clients)
```

---

## Common Pitfalls

**"Claude added code I didn't ask for"**
This is a sign your prompt was interpreted more broadly than intended. Be explicit about scope:
```
Only change files in src/EnergyMonitor.Application/Features/CarbonReport/.
Don't modify any existing files — only create new ones.
```

**"The generated code doesn't follow our conventions"**
Either the conventions aren't in CLAUDE.md, or the examples Claude read aren't following them either. Fix CLAUDE.md and/or point Claude at a better reference file.

**"Claude changed something that was already working"**
Add to your prompt: "Don't modify anything outside the files listed. Don't 'improve' things that aren't part of this task."

---

## When the Feature Spans Multiple Sessions

At the end of each session, capture the state:
```
Summarise what we've implemented so far, what's remaining, and any decisions or constraints
I should know for next session.
```

Add the summary to CLAUDE.md or a notes file so the next session picks it up.
