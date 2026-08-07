# mise-plugin

Agent plugin for [Mise](https://mise.work). Packages the Mise MCP server and an agent skill in the portable [Agent Plugins](https://agent-plugins.org) format, with a Claude Code layout included.

## Install

Claude Code:

```
claude plugin marketplace add dinehq/mise-plugin
claude plugin install mise@mise-plugin
```

Any Agent Plugins v1 client: load this directory. The manifest is `plugin.json`, the MCP config is `mcp.json`, skills are in `skills/`.

## Auth

The MCP server at `https://api.mise.work/mcp` uses OAuth. Your client runs the sign-in flow on first connect; no credentials are stored in the plugin.

## Layout

```
plugin.json      Agent Plugins manifest
mcp.json         Agent Plugins MCP config (streamable-http)
skills/mise/     Skill teaching agents Mise conventions
.claude-plugin/  Claude Code plugin and marketplace manifests
.mcp.json        Claude Code MCP config
```
