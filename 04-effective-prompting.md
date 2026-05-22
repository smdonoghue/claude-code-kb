# Effective Prompting

The biggest factor in output quality isn't the task complexity — it's how clearly you communicate what you want. These patterns apply regardless of what you're building.

---

## Be Specific, Not Vague

| Vague | Specific |
|-------|----------|
| "Fix the bug" | "The `CreateBooking` endpoint returns 500 when `startDate` is null. Fix it and add a test." |
| "Improve performance" | "The dashboard query in `DashboardRepository.GetSummary()` is timing out for accounts with >10k records. Profile and fix it." |
| "Refactor this" | "Extract the validation logic from `BookingService.Create()` into a separate `BookingValidator` class following the pattern in `UserValidator`." |
| "Add tests" | "Add unit tests for `PricingCalculator` covering: standard rate, off-peak discount, weekend surcharge, and null input validation." |

---

## Give Context, Don't Just Give Instructions

Claude does better when it understands *why*, not just *what*. Include:

- **The error message** — paste the full stack trace, not a summary of it
- **What you've already tried** — saves Claude repeating your dead ends
- **The constraint** — "we can't change the DB schema" or "this needs to be backwards-compatible"
- **The example** — "do it like how X works in this codebase"

```
The checkout flow throws this exception in production:

System.InvalidOperationException: Sequence contains no elements
   at System.Linq.Enumerable.Single[TSource](...)
   at BookingService.ConfirmBooking(Guid id) in BookingService.cs:line 47

This only happens for bookings created before 2024-01-15. I think it's related to the
migration we ran on that date. Don't change the migration — fix the query to handle
the legacy data.
```

---

## Plan Before You Code

For any task spanning multiple files or where the approach isn't obvious, ask Claude to plan first:

```
Before writing any code, describe your approach to implementing the recurring bookings feature.
What files will you change and why?
```

Or use `/plan` to enter plan mode — Claude produces a step-by-step plan and waits for your approval before executing anything.

**Why this matters:** It's much cheaper to redirect a plan than to review and undo a large, wrong diff. A 30-second plan review can save you 10 minutes of cleanup.

---

## Point to Specific Files

Claude can search your codebase, but it's faster and more accurate when you tell it where to look:

```
Look at `src/Api/Endpoints/BookingsEndpoints.cs` and `src/Domain/Services/BookingService.cs`.
The endpoint is calling service methods that should be in a command handler. Refactor to
use MediatR following the pattern in `src/Api/Endpoints/UserEndpoints.cs`.
```

---

## Break Large Tasks Down

Don't ask Claude to build a whole feature in one go. Break it into logical steps:

1. "Scaffold the domain model for Recurring Bookings — just the entities and value objects, no persistence yet."
2. "Now add EF Core configuration and a migration for these entities."
3. "Implement `RecurringBookingService.Generate()` which produces individual booking instances."
4. "Add integration tests for the happy path and the edge cases around DST transitions."

Each step is reviewable. If step 2 goes wrong, you fix it before building on top of it.

---

## Use Examples

If you want Claude to match a pattern, show it the pattern:

```
Add a new endpoint to retrieve booking history. Follow the same structure as
`GetBookingById` in `BookingsEndpoints.cs` — same error handling, same response format,
same authentication middleware.
```

---

## Common Patterns That Work Well

### "Explain before you change"
```
Explain what `ProcessPayment()` in PaymentService.cs does, then fix the issue where
it doesn't handle declined cards correctly.
```

### "Check X before doing Y"
```
Check if there are any existing tests for PricingCalculator before adding new ones.
If there are, extend them. If not, create a new test file.
```

### "Don't do Z"
```
Refactor BookingService to use async/await throughout. Don't change the public API signature —
this service is used by external clients.
```

### "Verify when done"
```
Add the RecurringBooking entity to the DbContext, run the build to confirm it compiles,
then run the tests to confirm nothing is broken.
```

---

## What Claude Doesn't Know (Unless You Tell It)

- **Your business rules** — "a booking can only be cancelled 24h in advance" is not in the code, it's in your head
- **Your team's preferences** — "we always use FluentValidation, never DataAnnotations" belongs in CLAUDE.md
- **Production constraints** — "this table has 50M rows, we can't add a non-nullable column without a migration strategy"
- **External system quirks** — "the Azure Service Bus SDK has a bug with sessions, we worked around it by..."
- **Why legacy code is the way it is** — if the old code must stay for a reason, say so

---

## Reviewing Claude's Work

Claude makes mistakes. Review diffs like you would a colleague's PR:

- Does the code do what was asked?
- Are there edge cases not handled?
- Does it follow the project conventions?
- Are there any security implications (SQL injection, unvalidated input, exposed secrets)?
- Do the tests actually test the right things?

Asking Claude to explain its own changes is useful:
```
Walk me through what you changed and why, file by file.
```
