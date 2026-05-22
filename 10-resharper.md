# ReSharper & Code Quality

Claude Code works well with ReSharper — both for respecting your existing ReSharper settings and for running the ReSharper CLI tools (`CleanupCode`, `InspectCode`) automatically as part of its workflow.

---

## ReSharper Command Line Tools

JetBrains ships two CLI tools as a .NET global tool package:

| Tool | What it does |
|------|-------------|
| `jb cleanupcode` | Applies code style and formatting rules (your `.DotSettings` / `.editorconfig`) |
| `jb inspectcode` | Runs ReSharper's code inspections, outputs a report |

### Installation

**As a global tool** (each dev installs once):
```bash
dotnet tool install -g JetBrains.ReSharper.GlobalTools
```

**As a local tool** (recommended for teams — pins the version in the repo):
```bash
dotnet new tool-manifest   # creates .config/dotnet-tools.json, run once per repo
dotnet tool install JetBrains.ReSharper.GlobalTools
```

Add this to CLAUDE.md if using local tools:
```markdown
## ReSharper CLI
- Installed as a local tool: run `dotnet tool restore` before first use in a new clone
- CleanupCode: `dotnet tool run jb cleanupcode YourSolution.sln`
- InspectCode: `dotnet tool run jb inspectcode YourSolution.sln`
```

With a global install, the commands are simply `jb cleanupcode ...` and `jb inspectcode ...`.

---

## CleanupCode: Auto-Format After Edits

### Basic usage

```bash
# Clean entire solution
jb cleanupcode YourSolution.sln

# Clean specific files (Ant-style wildcards)
jb cleanupcode --include="src/Api/**/*.cs" YourSolution.sln

# Use a specific cleanup profile
jb cleanupcode --profile="Built-in: Reformat Code" YourSolution.sln

# Use a custom DotSettings file
jb cleanupcode --settings="path/to/TeamSettings.DotSettings" YourSolution.sln
```

**Important:** Build the solution before running CleanupCode. It needs resolved binary references:
```bash
dotnet build YourSolution.sln && jb cleanupcode YourSolution.sln
```

### Run via a hook (auto-cleanup after every edit)

Add to `.claude/settings.json` to run CleanupCode automatically after Claude edits a `.cs` file:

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
            "args": [
              "-c",
              "FILE='${tool_input.path}'; if [[ \"$FILE\" == *.cs ]]; then jb cleanupcode --include=\"$(basename $FILE)\" '${CLAUDE_PROJECT_DIR}/YourSolution.sln' 2>/dev/null || true; fi"
            ]
          }
        ]
      }
    ]
  }
}
```

This means every `.cs` file Claude writes or edits gets immediately cleaned up to your ReSharper standards — without you having to ask.

> **Tip:** CleanupCode can be slow on large solutions. Filter to only the changed file with `--include` to keep it fast in the agentic loop.

### Built-in cleanup profiles

| Profile | What it applies |
|---------|----------------|
| `Built-in: Full Cleanup` | All cleanup tasks (default) |
| `Built-in: Reformat Code` | Formatting only |
| `Built-in: Reformat & Apply Syntax Style` | Formatting + syntax style |

Your team's custom profiles (defined in `.DotSettings`) are also available by name.

---

## InspectCode: Quality Gate

InspectCode runs the full set of ReSharper code inspections and outputs a report.

```bash
# Output SARIF (default from v2024.1+, supported by Azure DevOps)
jb inspectcode YourSolution.sln -o=report.sarif

# Output XML (older format, still supported)
jb inspectcode YourSolution.sln -o=report.xml -f=xml

# Only report errors and warnings (skip hints)
jb inspectcode YourSolution.sln --severity=WARNING -o=report.sarif
```

### Ask Claude to analyse InspectCode output

```
Run InspectCode on the solution and report any errors or warnings it finds.
Group them by file and explain what each issue is.
```

Or for targeted review:
```
Run InspectCode on just the files I've changed and fix any issues it finds.
Don't touch files I haven't changed.
```

### InspectCode in Azure DevOps Pipelines

```yaml
# azure-pipelines.yml
- task: DotNetCoreCLI@2
  displayName: 'Restore ReSharper tools'
  inputs:
    command: custom
    custom: tool
    arguments: restore

- script: |
    jb inspectcode $(Build.SourcesDirectory)/YourSolution.sln \
      -o=$(Build.ArtifactStagingDirectory)/inspection.sarif \
      --severity=WARNING
  displayName: 'ReSharper InspectCode'

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: '$(Build.ArtifactStagingDirectory)/inspection.sarif'
    ArtifactName: 'code-inspection'
```

Azure DevOps can display SARIF results inline in the pipeline UI.

---

## CLAUDE.md Setup for ReSharper Projects

Add a ReSharper section to tell Claude how code quality works in your project:

```markdown
## Code Quality: ReSharper
- Settings file: `YourSolution.DotSettings` (committed to git — source of truth for all rules)
- CleanupCode: `jb cleanupcode YourSolution.sln` — run after edits to apply formatting
- InspectCode: `jb inspectcode YourSolution.sln -o=report.sarif` — run to check quality
- Profile for cleanup: "Built-in: Reformat Code" for quick formatting, "Built-in: Full Cleanup" for comprehensive

## Code Style (from DotSettings)
- Indentation: 4 spaces
- Braces: Allman style (opening brace on new line)
- `var` usage: always use `var` when type is apparent
- Null checks: prefer null-conditional (`?.`) over null checks
- String interpolation: prefer `$""` over `string.Format`
- File-scoped namespaces: enabled (C# 10+)
```

The style notes save Claude from guessing — and mean it won't write code that CleanupCode will immediately reformat.

---

## Permissions to Add

```json
{
  "permissions": {
    "allow": [
      "Bash(jb cleanupcode *)",
      "Bash(jb inspectcode *)",
      "Bash(dotnet tool *)"
    ]
  }
}
```

---

## Tips

- **CleanupCode as a hook beats asking Claude to format** — hooks are deterministic; asking Claude to "follow our formatting" is not. Let the tool enforce it.
- **Commit `.DotSettings` to git** — this is the single source of truth for your code style. If it's not in source control, teammates get different results.
- **Tell Claude your style rules explicitly in CLAUDE.md** — even though CleanupCode will fix formatting, Claude writing closer to your style means fewer rewrites and cleaner intermediate states.
- **Use `--include` to target changed files only** — running CleanupCode on the whole solution per-edit is too slow; targeting the changed file keeps the hook fast.
- **InspectCode on every PR via pipeline** — catches quality regressions automatically before they land in main.
