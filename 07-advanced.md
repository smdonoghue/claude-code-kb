# Advanced Features

---

## MCP: Model Context Protocol

MCP servers extend Claude Code with access to external tools and data sources. Instead of copy-pasting content from Jira into the chat, Claude can read the ticket directly. Instead of explaining your Slack thread, Claude can read it.

### Common MCP servers

| Server | Gives Claude access to |
|--------|----------------------|
| GitHub | Repos, PRs, issues, code search |
| Jira / Linear | Tickets, sprints, project state |
| Slack | Channels, threads, users |
| Google Drive | Docs, sheets, slides |
| Azure DevOps | Repos, work items, pipelines |
| Postgres / SQL Server | Database queries |
| Custom | Your own internal APIs or tools |

### Adding an MCP server

Run `/mcp` in a session to manage servers interactively. Or add directly to your settings:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

Once connected, Claude can use MCP tools naturally: "Look at the issue #234 in our repo and implement the described feature."

---

## Subagents

Claude Code can spawn subagents — parallel Claude instances that work on subtasks independently and report back. You won't usually invoke these directly, but Claude may use them automatically for complex tasks.

You can also explicitly ask for parallel work:
```
Analyse these three files in parallel and report any security issues in each:
- src/Api/Endpoints/BookingsEndpoints.cs
- src/Api/Endpoints/UsersEndpoints.cs
- src/Api/Endpoints/PaymentsEndpoints.cs
```

### Built-in agent types

| Agent | Good for |
|-------|---------|
| **Explore** | Read-only codebase investigation — fast, no side effects |
| **Plan** | Designing implementation plans |
| **general-purpose** | Full capabilities, general tasks |

---

## CLI: Headless and Piped Mode

Claude Code works as a Unix-style command-line tool — you can pipe input into it and script it:

```bash
# Analyse recent logs
tail -200 app.log | claude -p "Identify any errors or anomalies. Output a bullet list."

# Code review a diff
git diff main | claude -p "Review this diff for bugs and security issues."

# Bulk operations
git diff main --name-only | claude -p "Review these changed files for breaking changes."

# Non-interactive one-shot
claude -p "What does the ProjectionService class do?" --no-interactive
```

The `-p` flag sends a prompt without entering interactive mode. Useful for CI scripts or integration with other tools.

### Running in CI

```yaml
# GitHub Actions example
- name: Security review
  run: |
    git diff origin/main | claude -p "Review for security vulnerabilities. 
    Exit with code 1 if critical issues found, 0 otherwise." \
    --output-format json
```

---

## Effort Levels

For complex reasoning tasks (architectural decisions, tricky bugs), bump the effort level:

```
/model --effort max
```

Or use `ultrathink` in your prompt to trigger deep reasoning for just that turn:

```
ultrathink: What's the best strategy for migrating this monolith to microservices 
given our current team size and Azure constraints?
```

Higher effort = more thorough analysis but slower response. Use it when the question warrants it, not for routine tasks.

---

## Extended Context with Plan Mode

For complex multi-file features, enter plan mode to get a reviewed plan before any code is written:

```
/plan
```

Or just ask:
```
Before implementing anything, create a detailed plan for adding multi-tenancy to this application.
Include every file you'll create or change and the order of operations.
```

Plan mode prevents the "Claude went off in the wrong direction for 20 files" problem.

---

## Scheduling and Automation

### Routines (cloud-based, run even when your machine is off)

```
/schedule
```

Opens the scheduling UI. Create recurring tasks like:
- "Every weekday morning, summarise open PRs and flag any that are stale"
- "After each push to main, analyse the diff and post a summary to Slack"
- "Weekly: audit dependencies for security vulnerabilities"

### `/loop` (repeats in current session)

```
/loop 5m /review
```

Runs `/review` every 5 minutes in the current session. Useful for monitoring or polling.

---

## Working Across Devices

Claude Code sessions aren't tied to a single machine:

- **Remote Control**: Continue a local session from your phone or another browser
- **Teleport**: Start a task on the web, pull it into your terminal with `claude --teleport`
- **Desktop handoff**: Move a terminal session to the Desktop app with `/desktop` for visual diff review
- **iOS app**: View and interact with sessions from your phone

---

## GitHub Integration

For automated PR review on every PR:
```
/schedule
```
Then choose "GitHub Actions" integration. Claude can auto-review PRs and post inline comments.

Or configure it directly in `.github/workflows/claude-review.yml` — see the official docs for the current workflow syntax.

---

## Context Window Visualisation

When a session gets long, run `/status` to see how much context you're using and what's in it. Use `/compact` to summarise and free space — Claude re-injects CLAUDE.md after compaction so your instructions survive.
