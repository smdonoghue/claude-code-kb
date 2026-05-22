# Core Concepts

## The Agentic Loop

Claude Code works in an agentic loop — not a single request/response. When you give it a task, it:

1. Reads context (CLAUDE.md, files you mention, auto memory)
2. Plans an approach
3. Executes tools (read file, run command, edit file...)
4. Observes results and adjusts
5. Repeats until the task is done or it needs input

This means a single prompt like "fix the failing test" might trigger 10-15 tool calls behind the scenes. Claude reads the test output, traces the failure through source files, edits code, re-runs tests, and verifies the fix — all without you lifting a finger.

---

## Context Window

Like any LLM, Claude Code has a finite context window. What goes into it:

- CLAUDE.md files (loaded at session start)
- Auto memory index (first 200 lines of MEMORY.md)
- Conversation history
- Files Claude reads during the session
- Tool outputs (shell command results, etc.)

**Practical implications:**
- Long sessions accumulate context — Claude may become less precise near the limit
- Use `/compact` to summarise the conversation and free space (CLAUDE.md is re-injected automatically)
- In very long tasks, consider breaking into multiple sessions with a clear handoff

---

## Sessions Start Fresh

Each session begins with an empty context window, populated only by:
- Your CLAUDE.md files
- Auto memory
- What you tell it in the current conversation

There is no memory of your previous conversation unless you've written it to CLAUDE.md or auto memory captured it. This is intentional — it keeps behaviour predictable.

**What this means in practice:** If you spent an hour explaining your architecture in session 1, and you need that context in session 2, write it to CLAUDE.md. Don't rely on Claude "remembering".

---

## Tools Claude Uses

These are the main tool categories you'll encounter in the permission prompts:

| Tool | What it does |
|------|-------------|
| **Read** | Reads a file from disk |
| **Edit / Write** | Modifies or creates files |
| **Bash** | Runs shell commands |
| **WebFetch** | Fetches a URL |
| **WebSearch** | Searches the web |
| **Grep / Glob** | Searches for patterns across files |
| **Agent** | Spawns a subagent for parallel work |
| **Skill** | Invokes a slash command / skill |

---

## What Claude Code Is Good At

- Navigating an unfamiliar codebase quickly
- Implementing well-defined features across multiple files
- Writing tests for existing code
- Fixing a specific bug when given the error message + stack trace
- Refactoring to a pattern you describe
- Writing commit messages, PR descriptions, changelogs
- Answering "how does X work in this codebase?" questions

## What Needs More Care

- **Ambiguous requirements** — the more vague, the more likely Claude will make reasonable-but-wrong assumptions. Be specific.
- **Large architectural changes** — break into smaller steps, review each one
- **Anything touching credentials/secrets** — always review diffs involving config files
- **Generated code you don't understand** — if you can't read it, don't merge it. Ask Claude to explain it first.

---

## The `!` Prefix (Running Shell Commands Yourself)

In the Claude Code chat, prefix a message with `!` to run it as a shell command in the current session:

```
! git log --oneline -10
```

The output lands directly in the conversation, so Claude can see it and respond to it. Useful for sharing output from commands you want to run yourself.
