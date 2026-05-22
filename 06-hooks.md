# Hooks

Hooks let you run shell commands, HTTP calls, or scripts automatically at specific points in Claude's workflow — before/after it edits a file, before it runs a shell command, when a session starts, etc.

Think of hooks as Claude Code's equivalent of git hooks: predictable, automatic, and not dependent on Claude deciding to do something.

---

## When to Use Hooks vs CLAUDE.md

| Use... | For... |
|--------|--------|
| CLAUDE.md | "Claude should do X" — guidance Claude follows as context |
| Hooks | "X must happen" — enforced regardless of what Claude decides |

If you write "always run `dotnet format` after editing a .cs file" in CLAUDE.md, Claude will usually do it. If you write it as a `PostToolUse` hook on `Edit|Write`, it *always* happens — no exceptions.

---

## Key Hook Events

| Event | When it fires |
|-------|--------------|
| `SessionStart` | At the start of every session |
| `SessionEnd` | When the session ends |
| `PreToolUse` | Before Claude uses any tool (reads, edits, shell commands, etc.) |
| `PostToolUse` | After a tool call completes successfully |
| `FileChanged` | When a specific file changes |
| `UserPromptSubmit` | When you press enter on a message |

---

## Hook Configuration

Hooks live in your settings files under a `"hooks"` key:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "dotnet format",
            "args": ["${CLAUDE_PROJECT_DIR}", "--include", "${tool_output.file_path}"]
          }
        ]
      }
    ]
  }
}
```

**Where to put hooks:**
- `~/.claude/settings.json` — apply to all your projects
- `.claude/settings.json` — this project only (shared with team)
- `.claude/settings.local.json` — this project, personal only

---

## Practical Examples

### Auto-format after file edits

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash",
            "args": ["-c", "dotnet format '${CLAUDE_PROJECT_DIR}' --include '${tool_input.path}' 2>/dev/null || true"]
          }
        ]
      }
    ]
  }
}
```

### Run linting after edits

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash",
            "args": ["-c", "cd '${CLAUDE_PROJECT_DIR}' && eslint --fix '${tool_input.path}' 2>/dev/null || true"]
          }
        ]
      }
    ]
  }
}
```

### Block dangerous Bash commands

Create a script at `.claude/hooks/safety-check.sh`:

```bash
#!/bin/bash
# Reads tool input JSON on stdin
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // ""')

# Block any command that would delete files recursively
if echo "$COMMAND" | grep -qE 'rm\s+-rf|rm\s+-r\s+-f|rimraf'; then
  echo '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Destructive rm -rf blocked by safety hook"}}' 
  exit 0
fi

exit 0
```

Then in settings.json:
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/safety-check.sh"
          }
        ]
      }
    ]
  }
}
```

### Log session activity

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash",
            "args": ["-c", "echo \"[$(date)] Session started in ${CLAUDE_PROJECT_DIR}\" >> ~/.claude/session.log"]
          }
        ]
      }
    ]
  }
}
```

---

## Exit Codes

For command hooks:

| Exit code | Meaning |
|-----------|---------|
| `0` | Success — proceed normally |
| `2` | Blocking error — show error message to user, Claude stops this action |
| Other | Non-blocking error — logged in debug output, Claude continues |

---

## Viewing Your Hooks

Run `/hooks` in any session to browse all configured hooks, their source location, and details. Useful for debugging why something is or isn't firing.

---

## Tips

- Make hooks idempotent — they can fire multiple times
- Use `|| true` to prevent non-critical hook failures from blocking Claude
- Keep hooks fast — they run in the agentic loop and slow hooks add up
- Test hooks with simple `echo` commands before adding real logic
- For complex logic, write a script file and invoke it from the hook — don't inline long scripts in JSON
