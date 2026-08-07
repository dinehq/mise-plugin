# mise-plugin

Portable [Agent Plugins](https://agent-plugins.org) v1 package for [Mise](https://mise.work).

## Install

Load this directory as an Agent Plugin, or install it from the included
Claude Code and Codex marketplace metadata.

Claude Code:

```sh
claude plugin marketplace add dinehq/mise-plugin
claude plugin install mise@mise-plugin
```

Codex 0.147 or newer:

```sh
codex plugin marketplace add dinehq/mise-plugin
codex plugin add mise@mise-plugin
```

## Auth

The MCP server at `https://api.mise.work/mcp` uses OAuth. Your client runs the sign-in flow on first connect; no credentials are stored in the plugin.

## Layout

```
plugin.json             Plugin manifest
mcp.json                Streamable HTTP MCP configuration
skills/mise/SKILL.md    Mise agent skill
.claude-plugin/         Claude Code discovery metadata
.agents/plugins/        Codex discovery metadata
LICENSE                 MIT license
```
