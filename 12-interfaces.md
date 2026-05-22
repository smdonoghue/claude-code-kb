# Using Claude Code Beyond the Terminal

Claude Code isn't terminal-only. There are five surfaces — terminal, VS Code/JetBrains, Desktop app, web, and mobile — each suited to different workflows.

---

## The Surfaces at a Glance

| Surface | Best for |
|---------|---------|
| **Terminal CLI** | Complex multi-file tasks, scripting, CI |
| **VS Code / JetBrains** | Inline edits, staying in your IDE |
| **Desktop app** | Visual diff review, drag-and-drop, non-engineers |
| **Web (claude.ai/code)** | Quick tasks, no install, any machine |
| **iOS app** | Monitoring sessions, light interaction on the go |

They share the same Claude model and tools — the difference is the UI and workflow integration, not capability.

---

## Terminal CLI

The primary surface. Full tool access, scriptable, best for agentic multi-step work.

```bash
# Interactive session
claude

# One-shot (headless/scriptable)
claude -p "What does the ProjectionService class do?"

# Pipe input
git diff main | claude -p "Review this diff for security issues."
```

When you need Claude to read many files, run builds, and make decisions across the whole codebase — use the terminal.

---

## VS Code Extension

Install via the Extensions panel: search **Claude Code**.

### What it adds

- **Inline chat**: Select code, press the shortcut, ask a question or request a change without leaving the editor
- **Diff view**: See Claude's proposed edits as a side-by-side diff before accepting
- **Integrated terminal**: The Claude terminal session runs inside VS Code's terminal panel — you stay in one window
- **File context**: Drag open files into the chat to give Claude context

### When to use it over the terminal

- You're doing focused single-file edits and want to stay in your IDE flow
- You want to review diffs inline without switching windows
- You're onboarding teammates who are already VS Code users — lower barrier than a terminal

### Keyboard shortcut

The default shortcut to open inline Claude chat in VS Code is `Ctrl+Shift+C` (Windows/Linux) or `Cmd+Shift+C` (Mac) — check the extension settings if it conflicts with something.

---

## JetBrains Extension (Rider, IntelliJ, etc.)

Install via **Settings → Plugins** → search **Claude Code**.

Works the same way as VS Code: inline chat, diff view, terminal integration. If your team uses JetBrains Rider for C# development (common when also using ReSharper), this is the natural home.

### JetBrains + ReSharper tip

With the JetBrains extension, Claude edits appear as normal file changes — your existing ReSharper inspections and code cleanup will still run on save. You get Claude's changes *and* ReSharper's style enforcement in one flow.

---

## Desktop App (Mac / Windows)

Download from [claude.ai/download](https://claude.ai/download).

### What the Desktop app adds

- **Drag and drop files**: Drop a file or folder onto the window to add it to context — useful for screenshots, diagrams, or documents
- **Visual diff view**: A richer, more visual diff than the terminal for reviewing changes
- **Session handoff**: Start a session in the terminal, then pull it into Desktop with `/desktop` for visual review

```
# In your terminal session, when you want to move to Desktop:
/desktop
```

### When to use it

- Reviewing a large set of changes visually before committing
- Working with images or screenshots (e.g., "match this design mockup")
- Non-engineering stakeholders who want to interact with Claude but not use a terminal

---

## Web App (claude.ai/code)

No installation required. Open [claude.ai/code](https://claude.ai/code) in a browser.

### Capabilities

- Full interactive sessions with the same Claude model
- Can read and write files if you grant folder access (browser permission prompt)
- All slash commands, skills, and MCP servers work
- Sessions can be continued across devices via the web

### Limitations vs. the CLI

- Slightly more friction for multi-file tasks (no native file system access on all browsers)
- Can't run arbitrary shell commands unless you've set up a remote dev environment

### When to use it

- Quick question or one-off task when you're not at your dev machine
- Demonstrating Claude Code to a stakeholder without them installing anything
- Continuing a session you started elsewhere when you only have a browser

---

## iOS App

Available on the App Store: **Claude Code** by Anthropic.

### What you can do

- View active and recent sessions
- Send messages to continue a running session (Claude executes on the server)
- Start new sessions
- Review outputs, diffs, and file changes

### Remote Control

The most powerful mobile workflow is **Remote Control** — continue a session that's actively running on your dev machine from your phone:

1. On your terminal, start a long-running task (e.g., "implement this feature")
2. On your iPhone, open the Claude Code app
3. The active session appears — you can watch it work and send follow-up messages

This is particularly useful if you've kicked off a long task and want to monitor progress or redirect Claude without being at your desk.

---

## Moving Sessions Between Surfaces

Sessions can flow between surfaces:

### Terminal → Desktop

```
/desktop
```

Opens the current terminal session in the Desktop app. Useful for visual diff review at the end of a coding session.

### Web → Terminal (Teleport)

Start a task in the browser, then pull it into your terminal:

```bash
claude --teleport
```

This imports the active web session into your local terminal with full tool access.

### Anywhere → iOS

Any running session is visible in the iOS app automatically. No special command needed.

---

## Choosing the Right Surface

| Scenario | Recommended surface |
|---------|-------------------|
| Complex feature implementation | Terminal CLI |
| Quick refactor of one file | VS Code / JetBrains inline |
| Reviewing a large diff visually | Desktop app |
| Showing Claude to a colleague | Web app |
| Monitoring a long-running task | iOS app |
| "Not at my desk" quick question | Web app or iOS |
| CI/CD automation | Terminal CLI (headless) |

---

## Settings Shared Across Surfaces

Your `~/.claude/settings.json`, CLAUDE.md files, and MCP server configurations apply across all surfaces — you configure once and it works everywhere. The same permissions, the same skills, the same memory.

The only exception is `settings.local.json` and `CLAUDE.local.md` — these are machine-specific by design.
