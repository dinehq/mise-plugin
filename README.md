# mise-plugin

Agent plugin for [Mise](https://mise.work). Packages the Mise MCP server and an agent skill in the portable [Agent Plugins](https://agent-plugins.org) format, with client-specific layouts alongside for Claude Code, Codex, and Gemini CLI.

## Install

**Claude Code**

```
claude plugin marketplace add dinehq/mise-plugin
claude plugin install mise@mise-plugin
```

**Codex CLI**

```
codex plugin marketplace add dinehq/mise-plugin
codex plugin add mise@mise-plugin
```

**Cursor**

```
git clone https://github.com/dinehq/mise-plugin ~/.cursor/plugins/local/mise
```

Then reload Cursor. For team-wide installs, add this repo as a Team Marketplace under Dashboard, Plugins.

**Gemini CLI**

```
gemini extensions install https://github.com/dinehq/mise-plugin
```

**Any Agent Plugins v1 client**

Load this directory as is: `plugin.json` is the manifest, `mcp.json` the MCP config (streamable-http), `skills/` the skills.

## Auth

The MCP server at `https://api.mise.work/mcp` uses OAuth. Your client runs the sign-in flow on first connect; no credentials are stored in the plugin.

## Layout

```
plugin.json             Agent Plugins manifest
mcp.json                Agent Plugins MCP config (streamable-http)
skills/mise/            Skill teaching agents Mise conventions
assets/mise.svg         Mise mark used as the plugin icon
.claude-plugin/         Claude Code plugin and marketplace manifests
.cursor-plugin/         Cursor plugin manifest (adds logo)
.mcp.json               Claude Code MCP config
gemini-extension.json   Gemini CLI extension manifest
.agents/plugins/        Codex marketplace catalog
plugins/mise/           Codex plugin (Codex requires a subdirectory, so it
                        carries its own copies of the skill, MCP config, and icon)
```
