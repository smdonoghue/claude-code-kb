# Skills & Commands

Slash commands let you invoke specific capabilities with `/command-name`. There are two types: **built-in commands** (fixed logic) and **skills** (prompt-based, and you can create your own).

---

## Built-in Commands

Type these at any time in a session:

| Command | What it does |
|---------|-------------|
| `/help` | Show available commands and help |
| `/clear` | Clear conversation and start fresh (CLAUDE.md reloads) |
| `/compact` | Summarise conversation to free context space (CLAUDE.md reloads) |
| `/config` | Open interactive settings UI |
| `/memory` | View and edit all loaded CLAUDE.md and auto memory files |
| `/model` | Switch model or adjust effort level |
| `/permissions` | View and manage allowed/denied tools |
| `/hooks` | Browse configured hooks |
| `/doctor` | Diagnose configuration issues |
| `/mcp` | Manage connected MCP servers |
| `/status` | Show session status |

---

## Bundled Skills

These ship with Claude Code and work like slash commands — but they run Claude with detailed instructions rather than fixed logic:

| Skill | What it does |
|-------|-------------|
| `/review` | Code review of the current diff |
| `/security-review` | Security-focused review of pending changes |
| `/init` | Generate or improve CLAUDE.md for the current project |
| `/debug` | Structured debugging workflow |
| `/simplify` | Simplify complex code |
| `/batch` | Run a task across multiple files |
| `/run` | Launch and drive your app to verify a change |
| `/verify` | Confirm a code change works without falling back to just tests |
| `/schedule` | Create a scheduled recurring task (Routine) |
| `/loop` | Repeat a prompt on an interval within the current session |

### `/review` in practice

```
/review
```
Runs a code review on your current uncommitted changes. Use before committing or opening a PR.

```
/review --comment
```
Posts findings as inline PR comments (requires GitHub integration).

---

## Custom Skills

Create your own skills for repeatable workflows your team runs regularly. A skill is a directory containing a `SKILL.md` file.

### Where to put skills

| Location | Who can use it |
|----------|---------------|
| `~/.claude/skills/<name>/SKILL.md` | You, across all projects |
| `.claude/skills/<name>/SKILL.md` | Your team, this project |

The directory name becomes the slash command: `~/.claude/skills/deploy-staging/SKILL.md` → `/deploy-staging`

### Basic skill structure

```
.claude/skills/pr-checklist/SKILL.md
```

```yaml
---
description: Run our team PR checklist before merging. Use when asked to review changes for PR readiness.
---

Run through this PR checklist and report on each item:

## Checklist

1. **Tests**: Are there tests for the new behaviour? Do they run and pass?
2. **CLAUDE.md**: Does this change require updating CLAUDE.md?
3. **Breaking changes**: Does anything in the public API change? Are callers updated?
4. **Security**: Any new endpoints? Are they authenticated? Any unvalidated input?
5. **Performance**: Any new queries? Could they be slow at scale?
6. **Logging**: Are important operations logged? Is sensitive data excluded from logs?

Report a ✅ or ❌ for each item with a brief explanation.
```

Invoke with `/pr-checklist`.

### Skills with dynamic context

Use `` !`command` `` to inject live output into your skill before Claude sees it:

```yaml
---
description: Summarise recent git activity and flag anything risky
---

## Recent changes
!`git log --oneline -20`

## Uncommitted changes
!`git diff HEAD`

Summarise what's changed and flag anything that looks risky (missing tests, security-sensitive changes, large refactors without tests).
```

### Skills with frontmatter options

```yaml
---
name: deploy-staging
description: Deploy current branch to staging
disable-model-invocation: true   # Only you can invoke — Claude won't trigger it automatically
allowed-tools: Bash(./scripts/deploy.sh *)
---

Deploy $ARGUMENTS to staging:

1. Run `./scripts/deploy.sh staging $ARGUMENTS`
2. Wait for deployment to complete
3. Run smoke tests
4. Report the deployed version and URL
```

`disable-model-invocation: true` is important for side-effectful skills like deployments — you don't want Claude deciding to deploy because the code "looks ready".

---

## Skill Ideas for a C#/React Team

```
.claude/skills/
├── add-migration/      # Run EF Core migration with standard naming
├── pr-checklist/       # Team PR checklist
├── add-endpoint/       # Step-by-step guide for adding a new API endpoint
├── add-feature/        # Full vertical slice scaffold
└── release-notes/      # Generate release notes from git log
```

---

## Legacy: `.claude/commands/`

An older location for custom commands. Files at `.claude/commands/deploy.md` and skills at `.claude/skills/deploy/SKILL.md` both create `/deploy` and work the same way. Existing `.claude/commands/` files continue to work — no need to migrate unless you want the extra skill features (supporting files, `context: fork`, etc.).
