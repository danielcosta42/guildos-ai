# GuildOS AI pack

Everything an AI assistant needs to connect to GuildOS and use it well: one guidance text, packaged for each tool.

In Claude (claude.ai, Claude Desktop, the mobile apps), GuildOS is in Claude's connectors directory: Settings > Connectors > Browse connectors, search "GuildOS", click Connect, sign in with Discord and pick your guild. In ChatGPT it is coming soon to the app directory; until then, add it as a custom connector with Developer mode (below).

Under the hood, GuildOS is a remote MCP server at `https://guildos.me/api/v1/mcp` (Streamable HTTP). Clients sign in with OAuth 2.1, discovered automatically: the browser opens GuildOS, the person signs in with Discord, picks the guild and ticks the permissions. An officer's API key (`Authorization: Bearer gos_...`, made in the guild's Config > API) is the fallback for clients without OAuth. The guild needs the Cidadela tier.

## Layout

| Path | What it is | Edited by hand? |
| --- | --- | --- |
| `src/guidance.md` | The one guidance text: connecting, tools, workflows, output, privacy, writes, errors | yes |
| `src/tools.md`, `src/examples.md` | The tool reference and example prompts | yes |
| `build.mjs` | Builds every file below from `src/` (and the site's copy) | yes |
| `skills/guildos/` | The Agent Skill (`SKILL.md` and `references/`) | generated |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | The Claude Code plugin and its marketplace | generated |
| `gemini-extension.json`, `GEMINI.md` | The Gemini CLI extension | generated |
| `AGENTS.md`, `codex/config.toml` | Codex and other tools that read `AGENTS.md` | generated |
| `cursor/rules/guildos.mdc`, `cursor/mcp.json` | Cursor | generated |
| `vscode/mcp.json`, `vscode/copilot-instructions.md` | VS Code and GitHub Copilot | generated |
| `chatgpt/custom-gpt-instructions.md` | ChatGPT: connector setup and instructions for a GPT or Project | generated |
| `gemini/gem-instructions.md` | Gemini in the browser (Gems) | generated |

Change `src/` or `build.mjs`, then run `node ai/build.mjs`. `node ai/build.mjs --check` fails when a generated file is out of date; `apps/web/test/ai-pack.test.ts` runs it in CI. The `<!-- full -->` blocks of `src/guidance.md` are left out of the condensed guides (Gemini, ChatGPT, Gem).

## Downloads

The site serves each file at `https://guildos.me/ai/<path>` (for example `/ai/skills/guildos/SKILL.md`) and a zip per target:

| Zip | Contents |
| --- | --- |
| `/ai/guildos-skill.zip` | `guildos/` (the skill folder) |
| `/ai/claude-plugin.zip` | `guildos/` (plugin, marketplace, `.mcp.json`, skill) |
| `/ai/gemini-extension.zip` | `guildos/` (extension, `GEMINI.md`, skill) |
| `/ai/cursor.zip` | `.cursor/mcp.json`, `.cursor/rules/guildos.mdc`, `.cursor/skills/guildos/` |
| `/ai/vscode.zip` | `.vscode/mcp.json`, `.github/copilot-instructions.md`, `.github/skills/guildos/` |
| `/ai/codex.zip` | `AGENTS.md`, `codex/config.toml`, `.agents/skills/guildos/` |

The links, with a one-line hint per tool in the site's nine languages, are `components/ai-skill-downloads.tsx` in `apps/web`.

## Each target

**Agent Skill** (Claude apps, Claude Code, the Claude API, Codex, Cursor, VS Code / Copilot, Gemini CLI and other tools that read `SKILL.md`). Unzip `guildos-skill.zip` into the tool's skills folder: `~/.claude/skills/` for Claude Code, `.github/skills/` for VS Code, `~/.codex/skills/` or `.agents/skills/` for Codex. In the Claude apps, upload the zip in Settings > Capabilities > Skills. The skill also needs the MCP server added in the same tool.

**Claude Code plugin** (skill and MCP server in one install):

```sh
unzip claude-plugin.zip
claude plugin marketplace add ./guildos     # or /plugin marketplace add ./guildos inside Claude Code
claude plugin install guildos@guildos-ai    # or /plugin install guildos@guildos-ai
```

Then run `/mcp` in Claude Code and sign in to GuildOS. Without the plugin: `claude mcp add --transport http guildos https://guildos.me/api/v1/mcp`.

**Claude apps** (claude.ai, desktop, mobile): GuildOS is in Claude's connectors directory. Settings > Connectors > Browse connectors, search "GuildOS", click Connect, sign in with Discord and pick your guild. Advanced: Settings > Connectors > Add custom connector, URL `https://guildos.me/api/v1/mcp`, then connect and sign in.

**Gemini CLI extension**:

```sh
unzip gemini-extension.zip
gemini extensions install ./guildos
```

Gemini CLI signs in through OAuth the first time a GuildOS tool is used (or run `/mcp auth guildos`).

**Codex**: put `AGENTS.md` in the project (or `~/.codex/AGENTS.md`), then:

```sh
codex mcp add guildos --url https://guildos.me/api/v1/mcp
codex mcp login guildos
```

or copy `codex/config.toml` into `~/.codex/config.toml`.

**Cursor**: unzip `cursor.zip` at the project's root (or copy `cursor/mcp.json` to `~/.cursor/mcp.json` for every project). Cursor asks to sign in to GuildOS in Settings > MCP.

**VS Code / GitHub Copilot**: unzip `vscode.zip` at the project's root, open `.vscode/mcp.json` and choose Start on the `guildos` server; VS Code opens the GuildOS sign-in.

**ChatGPT**: GuildOS is coming soon to the ChatGPT app directory. Until then, follow `chatgpt/custom-gpt-instructions.md`: add GuildOS as a custom connector (Developer mode), then paste the instructions into a GPT or a Project.

**Gemini in the browser (Gems)**: paste `gemini/gem-instructions.md` into a Gem. A Gem cannot call MCP servers yet, so it works on pasted data and points to Gemini CLI for live data.

## A public mirror

Claude Code marketplaces and Gemini CLI extensions install straight from a GitHub repository whose root holds `.claude-plugin/marketplace.json` and `gemini-extension.json`. That is this folder's layout, and the public repository `danielcosta42/guildos-ai` mirrors it at its root (it is live). To publish an update, mirror this folder to its root:

```sh
git clone https://github.com/danielcosta42/guildos-ai.git /tmp/guildos-ai
rsync -a --delete --exclude .git ai/ /tmp/guildos-ai/
cd /tmp/guildos-ai && git add -A && git commit -m "Update the GuildOS AI pack" && git push
```

Anyone can install with one command (also shown on `/connect-ai`):

```sh
# Claude Code
/plugin marketplace add danielcosta42/guildos-ai
/plugin install guildos@guildos-ai

# Gemini CLI
gemini extensions install https://github.com/danielcosta42/guildos-ai
```

No key or secret is in this pack, and none may be added: every client signs in through OAuth, and an API key lives only in the person's own client settings.
