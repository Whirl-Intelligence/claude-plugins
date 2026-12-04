# Whirl plugins for Claude

Whirl's Claude plugin marketplace. The `whirl` plugin connects Claude to [Whirl](https://whirl.sh).

| Path | Purpose |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace catalog listing the `whirl` plugin. |
| `plugins/whirl/.claude-plugin/plugin.json` | Plugin manifest. Bump `version` on every release. |
| `plugins/whirl/.mcp.json` | Connects Whirl's Claude MCP endpoint, `https://api.whirl.sh/claude/mcp`. It lists the same tools as `/mcp` except the research tools, which Whirl agents handle through `submit_task`. Claude handles OAuth through Whirl's discovery metadata, CIMD and dynamic client registration. |
| `plugins/whirl/skills/whirl/SKILL.md` | Short usage guidance. Detailed handbook and configuration rules stay in the MCP server's skill resources. |

## Install

```
/plugin marketplace add whirl-intelligence/claude-plugins
/plugin install whirl@whirl
```

## Validate before publishing

```
claude plugin validate .
```

## Release checks

Before submitting to Anthropic's plugin directory or Connectors Directory, test the live connection from Claude: sign-in and consent, tool listing and calls, token refresh, revocation, workspace-restricted access and one harmless pending-action approval.
