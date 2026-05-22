# Token Usage: Tracking and Optimisation

Token usage directly affects cost and session quality. A bloated context makes Claude slower and more expensive; a well-managed one keeps it fast and focused.

---

## Understanding Token Usage

Every Claude Code session uses tokens for:

| What | Notes |
|------|-------|
| System prompt | CLAUDE.md files, loaded every session |
| Conversation history | Everything said so far in the session |
| File contents | Each file read via the Read tool |
| Tool outputs | Results from Bash commands, search results, etc. |
| Claude's responses | Output tokens are counted too |

**Input tokens are cheaper than output tokens.** Reading a large file costs less than asking Claude to generate a large output. That said, a bloated context window still hurts — it slows responses and eventually forces compaction.

---

## Monitoring Usage

### In-session

```
/status
```

Shows how much of the context window is currently used and what's in it. Run this during a long session to see if you're approaching limits.

### Account-level

Visit [claude.ai/settings/billing](https://claude.ai/settings/billing) to:
- See total spend by day/month
- Set a monthly spending limit (recommended for teams)
- Review usage per project

---

## Strategies to Reduce Token Usage

### 1. Keep CLAUDE.md focused

CLAUDE.md is loaded on every session — every line costs tokens. Be ruthless about what goes in:

- **Include:** commands that change, project structure, non-obvious conventions, domain terms
- **Exclude:** general best practices Claude already knows, lengthy explanations, anything you could derive from the code

A 50-line CLAUDE.md is usually better than a 300-line one.

### 2. Use `/compact` mid-session

```
/compact
```

Replaces the full conversation history with a summary, freeing a large portion of the context window. Use it when:
- A session has run long and you're switching to a new subtask
- You've finished a phase (e.g., debugging is done, now you're adding tests)
- `/status` shows you're using more than ~70% of the window

After compaction, CLAUDE.md is re-injected automatically so your project instructions survive.

### 3. Start fresh sessions for fresh tasks

Sessions don't carry forward by default — that's a feature, not a bug. If you're starting a genuinely new task, a new session means you're not paying for the context of the last one.

```bash
# Explicitly clear session state:
claude --new-session
```

Or just open a new terminal tab and run `claude`.

### 4. Point to files, don't paste them

**Less efficient:**
```
Here's my Repository.cs: [pastes 300 lines]
Can you refactor the query methods?
```

**More efficient:**
```
Refactor the query methods in src/Infrastructure/Repositories/SiteRepository.cs
```

Claude reads the file itself. It only loads what it needs, and doesn't consume your chat context with a large paste.

### 5. Use the Explore subagent for research

For read-only investigation tasks, ask Claude to use the Explore subagent explicitly:

```
Use the Explore agent to find all usages of the old IEnergyReadingService interface.
```

Explore runs in its own context window, so heavy file reading doesn't eat into your main session. Results come back as a summary.

### 6. Break large tasks into sessions

A single "implement the whole feature" session is tempting but expensive. Three focused sessions are often cheaper and produce better results:

1. Session 1: Explore and plan — outputs a plan document
2. Session 2: Implement — reads the plan, writes code
3. Session 3: Review and test — reads the diff, writes tests

### 7. Use plan mode before complex edits

```
/plan
```

Planning before executing prevents the most expensive scenario: Claude writes 15 files in the wrong direction, you correct it, it rewrites them. That's 3× the tokens for the same result.

### 8. Match effort level to task complexity

Reserve `ultrathink` and `/model --effort max` for genuinely hard problems:

- **Routine tasks** (rename, add a field, write a test): default effort
- **Moderate tasks** (new endpoint, debugging a null ref): default effort
- **Complex tasks** (architectural decision, tricky concurrency bug): `ultrathink` or `--effort max`

Higher effort burns more output tokens. It's worth it when you need deep reasoning; wasteful when you don't.

---

## Prompt Caching

Claude Code uses Anthropic's prompt caching. Content that appears at the start of every request — primarily your CLAUDE.md — is cached and reused at a fraction of the cost after the first read.

**Practical implications:**
- CLAUDE.md is cached (cheap after first read in a session)
- Repeated file reads within a session can hit the cache
- Cache TTL is ~5 minutes; `/loop` intervals under 5 minutes benefit from warm cache

You don't configure caching — it happens automatically. But knowing it exists means a large CLAUDE.md is less expensive than it might appear.

---

## Team Cost Controls

If you're running Claude Code across a team, set guardrails early:

1. **Spending limits**: Set per-user or org-level limits at `claude.ai/settings/billing`
2. **Shared CLAUDE.md**: A well-written shared CLAUDE.md means fewer correction turns across all developers (each correction costs tokens)
3. **Shared skills**: Pre-packaged prompts in `.claude/skills/` avoid developers re-explaining the same task repeatedly
4. **Hooks**: Auto-formatting via a CleanupCode hook costs nothing extra and means Claude doesn't need to spend tokens reformatting code

---

## Quick Reference

| Problem | Solution |
|---------|---------|
| Session feels slow/expensive | `/status` to check usage, then `/compact` |
| Repeating context every session | Add it to CLAUDE.md or auto memory |
| Claude reading too many wrong files | Be more specific about which file to look at |
| Long research task eating context | Ask Claude to use the Explore subagent |
| Same task asked by multiple devs | Write a team skill in `.claude/skills/` |
| Unexpected costs | Set a spending limit in billing settings |
