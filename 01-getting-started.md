# Getting Started with Claude Code

## What Is Claude Code?

Claude Code is an agentic coding tool that reads your codebase, edits files, runs commands, and integrates with your dev tools. It's not an autocomplete plugin — it's a coding collaborator that can understand your entire project and work across multiple files to get things done.

Key distinction: you describe what you want in natural language, Claude plans an approach, executes it, and verifies the result. It uses tools (read file, run shell command, edit file, web search, etc.) to do real work — not just generate text you paste elsewhere.

---

## Installation

### Terminal CLI (recommended for most devs)

**macOS / Linux / WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell:**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Homebrew (macOS):**
```bash
brew install --cask claude-code
# Note: doesn't auto-update, run `brew upgrade claude-code` manually
```

After installing, verify everything is working:
```bash
claude doctor
```

Then start a session in any project:
```bash
cd your-project
claude
```

You'll be prompted to log in on first use.

### Other Interfaces

| Interface | Best for |
|-----------|----------|
| **VS Code extension** | Inline diffs, @-mentions, conversation history in your editor |
| **JetBrains plugin** | Same, for IntelliJ/WebStorm/Rider etc. |
| **Desktop app** | Visual diff review, multiple sessions, scheduling, cloud sessions |
| **Web (claude.ai/code)** | No local setup, work on repos you don't have locally, mobile |

All surfaces share the same CLAUDE.md files, settings, and MCP servers — switch freely between them.

---

## Your First Session

1. `cd` into a project directory and run `claude`
2. Describe what you want: "Explain the auth flow in this codebase" or "Add input validation to the CreateUser endpoint"
3. Claude will read relevant files, propose changes, and ask for permission before running anything destructive
4. Type `y` (or just press Enter) to approve tool calls, `n` to deny

### Useful first commands to try
```
What does this project do?
/help
/init
```

`/init` is particularly valuable — it analyses your codebase and generates a starter `CLAUDE.md` with build commands, test instructions, and conventions it discovers automatically.

---

## The Permission Model

Claude Code uses a tool-approval system. By default:
- Reading files: **auto-approved**
- Writing/editing files: **prompts for approval**
- Running shell commands: **prompts for approval**
- Network requests: **prompts for approval**

You'll see a prompt like:
```
Claude wants to run: npm run test
[y/n]
```

You can pre-approve common safe operations in `.claude/settings.json` to reduce friction — see [Team Setup](08-team-setup.md) for how.

---

## Updating Claude Code

**Native install:** Updates automatically in the background.

**Homebrew:** `brew upgrade claude-code`

**WinGet:** `winget upgrade Anthropic.ClaudeCode`

Check your current version: `claude --version`
