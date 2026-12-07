# TaskP3 Skill

Agent skill and Claude plugin for managing TaskP3 tasks through the TaskP3 MCP server or the public `p3` CLI:
find, create and update tasks, claim work, link pull requests, reply to triage and check delivery.

## Install

### Claude

Install the **TaskP3** plugin from the Claude Directory. It adds the `p3-task-tracking` skill and the
TaskP3 connector. Sign in with your TaskP3 account when Claude asks.

### Other agents

```bash
npx skills add Raidon-Inc/taskp3-skill -a cursor
npx skills add Raidon-Inc/taskp3-skill -a windsurf
npx skills add Raidon-Inc/taskp3-skill -a github-copilot
npx skills add Raidon-Inc/taskp3-skill -a cline
```

Any supported agent:

```bash
npx skills add Raidon-Inc/taskp3-skill
```

## Requirements

- A connected TaskP3 MCP server, or the `p3` CLI ≥ 1.0.0 with its matching API deployment, installed and authenticated (`npm i -g @taskp3/cli`)
- Access to the relevant TaskP3 organization/project

## What the plugin contains

| Path | Purpose |
| --- | --- |
| `skills/p3-task-tracking/` | The skill: workflow instructions and `references/` |
| `.mcp.json` | The TaskP3 connector, a remote MCP server at `https://api.taskp3.com/mcp` |
| `.claude-plugin/plugin.json` | Plugin name, version and links |

The plugin runs no local code and has no hooks. The connector sends requests only to
`https://api.taskp3.com/mcp`, signed in with OAuth as your TaskP3 user, and can read and change
only what that account can in TaskP3. The skill may suggest `p3` CLI commands, which you install
and run yourself.

## Task organization

Tasks belong directly to projects. Feature trees are retired; use project-wide task listing and search.

## Source

`skills/`, `.claude-plugin/` and `.mcp.json` mirror `packages/p3-cli/skills/p3-task-tracking` and
`packages/p3-cli/claude-plugin` in the TaskP3 repository. CI publishes them here and raises the plugin
version with each change; direct edits to those paths are overwritten on the next sync.

## Safety

This repo contains only public workflow instructions and the public connector address. It does not
include private TaskP3 source code, credentials, internal endpoints, or customer data.
