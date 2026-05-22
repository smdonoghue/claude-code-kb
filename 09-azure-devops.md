# Azure DevOps Integration

Claude Code can connect directly to Azure DevOps via an MCP server, giving it access to work items, repos, pull requests, pipelines, and wikis — without you copy-pasting context from the browser.

---

## Setup: Azure DevOps MCP Server

Microsoft publishes an official MCP server for Azure DevOps. The quickest way to add it is:

```bash
claude mcp add azure-devops -- npx -y @azure-devops/mcp YourOrgName
```

Replace `YourOrgName` with your Azure DevOps organisation name (the part in `dev.azure.com/YourOrgName`).

Alternatively, add it manually to your settings:

**`~/.claude/settings.json`** (applies to all your projects):
```json
{
  "mcpServers": {
    "azure-devops": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp", "YourOrgName"]
    }
  }
}
```

Or per-project in `.claude/settings.json` — useful if you work across multiple ADO organisations.

### Authentication

Four options, in order of convenience:

| Method | How |
|--------|-----|
| **Azure CLI** (recommended) | Run `az login` once; MCP uses your existing session. |
| **Interactive** | Browser login prompt on first use. |
| **PAT** | Set `PERSONAL_ACCESS_TOKEN` env var (base64-encoded `user:token`). |
| **Bearer token** | Set `ADO_MCP_AUTH_TOKEN` env var. |

For the Azure CLI method, add the flag to your MCP server args:
```json
"args": ["-y", "@azure-devops/mcp", "YourOrgName", "--authentication", "azurecli"]
```

> **Note on the Remote MCP Server:** Microsoft also offers a hosted remote MCP at `https://mcp.dev.azure.com/{org}` — but as of now it requires dynamic OAuth registration and doesn't fully support Claude Code. Stick with the npm-based server above.

### Verify it's working

```bash
/mcp
```

Lists connected servers and their status. If Azure DevOps shows as connected, you're good.

---

## What Claude Can Do With ADO Connected

Once connected, Claude has access to:

| Capability | Example |
|-----------|---------|
| Work items | Read requirements, update status, add comments |
| Repos | Browse code, create branches, view history |
| Pull requests | Create PRs, read review comments, update descriptions |
| Pipelines | Read pipeline definitions, view run status/failures |
| Wiki | Read documentation pages |
| Search | Search code and work items across the organisation |

---

## Practical Workflows

### Implement from a work item

```
Read work item #1234 and implement the described feature.
Before writing any code, summarise what the ticket is asking for and confirm
your understanding.
```

Claude reads the ticket (including acceptance criteria and any comments), plans the implementation, and proceeds. It won't silently misinterpret vague requirements — it'll surface them.

### Create a PR from current changes

```
Create a pull request for the current branch. Use the linked work item #1234 for context
in the description. Set reviewers to the team (check who's reviewed similar code recently).
Target branch: main.
```

### Diagnose a failing pipeline

```
Pipeline run #567 in the EnergyMonitor project is failing. Read the failure logs and
explain what's gone wrong. Don't fix it yet.
```

Claude reads the pipeline logs directly, traces the failure, and gives you a root-cause explanation.

### Link commits to work items

```
Create a commit for the current changes. The commit message should reference work item #1234
using ADO's AB# syntax.
```

ADO auto-links commits to work items when the message contains `AB#<id>` — Claude knows this format if you mention it (or put it in CLAUDE.md).

---

## Add to CLAUDE.md

Tell Claude about your ADO setup so it doesn't have to ask:

```markdown
## Azure DevOps
- Organisation: contoso
- Project: EnergyMonitor
- Main branch: main
- Work item types: Epic → Feature → User Story → Task → Bug
- Commit message format: include `AB#<id>` to link to work items
- PR target: always main unless specified otherwise
- Pipeline: `EnergyMonitor-CI` runs on every PR; must pass before merge
```

### Add to permissions

Pre-approve the `az` CLI and `npx` calls Claude may need:

```json
{
  "permissions": {
    "allow": [
      "Bash(az devops *)",
      "Bash(az pipelines *)",
      "Bash(az boards *)",
      "Bash(az repos *)"
    ]
  }
}
```

---

## Azure DevOps CI/CD Pipeline Integration

### Run pipeline from Claude

If you have the Azure CLI installed with `az devops` extension:

```
Queue a new run of the EnergyMonitor-CI pipeline for the current branch and monitor it.
```

```bash
# Claude can run this via Bash tool:
az pipelines run --name "EnergyMonitor-CI" --branch feature/my-feature --org https://dev.azure.com/contoso --project EnergyMonitor
```

### Read pipeline YAML in context

```
Read the pipeline definition at azure-pipelines.yml and explain what each stage does.
Then add a new stage that runs the integration tests.
```

Claude reads the YAML directly — no need to paste it in. Changes can be made and committed as part of the same session.

### Automated PR review via pipeline

You can trigger Claude from a pipeline step — useful for automated code review or analysis on every PR:

```yaml
# azure-pipelines.yml excerpt
- script: |
    git diff origin/$(System.PullRequest.TargetBranch) | \
    claude -p "Review this diff for bugs and security issues. Output SARIF format." \
    > review.sarif
  displayName: 'Claude Code Review'
  condition: eq(variables['Build.Reason'], 'PullRequest')
```

---

## Tips

- **Ask Claude to check the ticket before implementing** — "read the work item and confirm your understanding before writing code." Catches misinterpretations before they cost you time.
- **Put the ADO project name in CLAUDE.md** — so Claude doesn't have to ask which project to use when creating PRs or querying pipelines.
- **Reference work items in commit messages** — tell Claude the `AB#id` convention in CLAUDE.md and it'll include it automatically.
