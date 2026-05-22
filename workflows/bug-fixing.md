# Workflow: Bug Fixing

Bug fixing is where Claude Code often shines — it can trace errors through a codebase faster than you can manually search. The key is giving it enough signal to work with.

---

## The Golden Rule: Give the Full Error

Don't paraphrase. Paste the complete error message, stack trace, and any relevant log output. The line numbers and type names are how Claude locates the problem.

Bad:
```
The booking endpoint is crashing with a null reference error
```

Good:
```
Getting this exception in production:

System.NullReferenceException: Object reference not set to an instance of an object.
   at EnergyMonitor.Infrastructure.Services.MeterService.GetCurrentTariff(Guid meterId)
     in /src/Infrastructure/Services/MeterService.cs:line 89
   at EnergyMonitor.Application.Features.Readings.SubmitReading.Handler.Handle(...)
     in /src/Application/Features/Readings/SubmitReading.cs:line 34
   at MediatR.Mediator.Send(...)

This only happens for meters created before 2024-06-01. Meters created after that date work fine.
```

---

## Include Reproduction Context

```
To reproduce:
1. Find a meter created before 2024-06-01 in the database
2. Submit a reading via POST /api/meters/{id}/readings
3. Exception is thrown

It doesn't happen for meters created after that date. We ran a data migration on 2024-06-01
that added the TariffId column — I suspect meters that existed before the migration have a
null TariffId.
```

---

## The Debugging Flow

### 1. Let Claude investigate first

```
Look at this exception and figure out the root cause. Read the relevant files.
Don't fix it yet — explain what's happening and why.
```

Understanding the root cause before fixing prevents patching symptoms. A null check that masks the real problem is worse than no fix at all.

### 2. Confirm the diagnosis

Once Claude explains the root cause, sanity-check it:
```
That makes sense. What are the options for fixing this?
What are the tradeoffs?
```

### 3. Choose and implement

```
Go with option 2 — handle the null TariffId by falling back to the default tariff.
Add a log warning when the fallback is used so we can track affected meters.
Also add a test that covers this scenario.
```

### 4. Verify the fix

```
Run the tests. If they pass, also check if there are any related tests that might be affected.
```

---

## Intermittent / Hard-to-Reproduce Bugs

For bugs without a clear reproduction:

```
We're seeing occasional timeouts on the dashboard endpoint in production under high load.
No stack trace — just HTTP 504s. The endpoint calls DashboardRepository.GetSummary().

Look at that method and the query it executes. Identify any potential performance issues
or race conditions that could cause timeouts under load. Don't fix yet — list what you find.
```

Then review Claude's analysis and make a decision.

---

## Regression Bugs ("It was working before")

```
This worked in v2.3.1 but broke in v2.4.0.

The recent changes are in these commits (run `git log v2.3.1..v2.4.0 --oneline` to see them).
Find which change introduced the regression and explain why it broke.
```

Claude can read git history and diff output — give it the git commands to run rather than pasting all the diffs yourself.

---

## The "I Don't Know Where The Bug Is" Case

```
Users are reporting that their dashboard shows incorrect total energy consumption.
The correct figure should be the sum of all readings for the site in the date range.

I don't know where the calculation happens. Find the relevant code, trace through
how the total is calculated, and identify where it might be going wrong.

Don't fix it yet. Show me your findings.
```

Claude is good at tracing execution paths through a codebase — let it do the detective work.

---

## After the Fix

Always ask for a regression test if there isn't one:
```
Add a regression test that would have caught this bug.
```

And consider whether CLAUDE.md needs updating:
```
Add a note to CLAUDE.md that meters may have a null TariffId if created before 2024-06-01,
and that code dealing with tariffs must handle this.
```

Future sessions (and future bugs) benefit from that context.

---

## Common Mistakes to Avoid

- **Accepting a null-check without understanding why the null exists** — you've hidden the bug, not fixed it
- **Not testing the fix** — always run tests, even if Claude says "this is straightforward"
- **Fixing symptoms without finding root cause** — ask "is this the root cause, or a symptom of something deeper?"
- **Not adding a regression test** — if it broke once, it can break again
