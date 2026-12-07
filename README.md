# Whirl plugins for Claude

Source of the Whirl plugin in Claude's plugin directory. Users install it from the directory; this repository is what Anthropic reads and scans for each release.

| Path | Purpose |
| --- | --- |
| `plugins/whirl/.claude-plugin/plugin.json` | Plugin manifest and directory listing links. Bump `version` on every release. |
| `plugins/whirl/.mcp.json` | Connects Whirl's Claude MCP endpoint, `https://api.whirl.sh/claude/mcp`. |
| `plugins/whirl/skills/whirl/SKILL.md` | Short usage guidance. Detailed handbook and configuration rules stay in the MCP server's skill resources. |
| `.claude-plugin/marketplace.json` | Lets you install this checkout in Claude Code to test a change before release. |

## Release

1. Validate: `claude plugin validate --strict plugins/whirl`.
2. Test a change before release: `/plugin marketplace add ./` from a checkout, then `/plugin install whirl@whirl`.
3. Push to `main`. The directory scans each new commit on the tracked branch and serves it once it passes.

The directory submission uses this repository with plugin path `plugins/whirl`.
