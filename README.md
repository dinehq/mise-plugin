# Mise

Give your coding agent access to [Mise](https://mise.work). Ask it to find work due today, turn a bug report into a task, or post a progress update.

This [Agent Plugins](https://agent-plugins.org) v1 package connects your client to the hosted Mise MCP server and includes a [skill](skills/mise/SKILL.md) that explains how to use it.

## Set up your client

### Claude Code

```sh
claude plugin marketplace add dinehq/mise-plugin
claude plugin install mise@mise-plugin
```

### Codex

Use Codex CLI 0.147 or newer.

```sh
codex plugin marketplace add dinehq/mise-plugin
codex plugin add mise@mise-plugin
```

### Cursor

Merge the `mise` entry into `mcpServers` in your project's `.cursor/mcp.json`. Keep any existing servers. For all projects, use `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "mise": { "url": "https://api.mise.work/mcp" }
  }
}
```

This configures the server. To add the skill, copy [SKILL.md](skills/mise/SKILL.md) to `.cursor/skills/mise/SKILL.md` in your project or `~/.cursor/skills/mise/SKILL.md` for all projects.

### Gemini CLI

Add the server and install the skill for your user account so both are available across projects.

```sh
gemini mcp add mise https://api.mise.work/mcp --transport http --scope user
gemini skills install https://github.com/dinehq/mise-plugin --path skills/mise
```

## Connect and verify

On first use, follow your client's OAuth prompt to sign in to Mise. The server at `https://api.mise.work/mcp` acts as your account. The plugin stores no credentials.

Try a read-only request to check the connection.

> What are my Mise tasks for today? Include a link to each task.
