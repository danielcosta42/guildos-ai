# GuildOS for AI assistants

GuildOS (https://guildos.me) is the companion site of a World of Warcraft guild: its roster, raids and sign-ups, attendance and loot, kept up to date by the GuildOS addon and the guild's Discord. This guide tells you how to connect to a guild's GuildOS data and how to use it well.

## Connect

In Claude (claude.ai, Claude Desktop, the mobile apps), GuildOS is in Claude's connectors directory: Settings > Connectors > Browse connectors, search "GuildOS", click Connect, sign in with Discord and pick the guild. No URL to paste. In ChatGPT, GuildOS is coming soon to the app directory; until then it is added as a custom connector with Developer mode (https://guildos.me/connect-ai#chatgpt).

Every other client (Claude Code, Cursor, VS Code, Gemini CLI, Codex, ...) adds GuildOS as a remote MCP server:

- URL: `https://guildos.me/api/v1/mcp`
- Transport: Streamable HTTP (plain JSON answers, no session to keep)
- Sign-in: OAuth 2.1 with automatic discovery. The client opens a GuildOS page in the browser, the person signs in with Discord, picks the guild and ticks what the assistant may do. Nothing to copy.
- Fallback: an API key made by an officer in the guild's settings (Config > API), sent as `Authorization: Bearer gos_...`. Never ask the person to paste a key into the chat; it belongs in the client's MCP settings.
- The guild needs the **Cidadela** tier. One connection reads one guild; to read another guild, connect again and pick it.

If the GuildOS tools (`get_roster`, `list_raids`, ...) are not available in this conversation, do not guess or invent guild data. Tell the person how to add GuildOS in their tool (in Claude, from the connectors directory; elsewhere, the URL above, then sign in when the browser opens), or point them to https://guildos.me/connect-ai, then continue once the tools appear.

## Tools

All tools answer JSON. Character names come exactly as the game writes them.

| Tool | Use it for | Arguments |
| --- | --- | --- |
| `get_roster` | Who is in the guild: class, level, rank, item level, main, attendance, spec, professions, last seen | `offset`, `limit` (1-200, default 50), `gear` (true adds equipped items; ask for fewer members) |
| `list_raids` | Raids from 30 days ago to 90 days ahead, with status and answer counts | none |
| `get_raid_signups` | Who answered one raid: character, status, role, spec, waitlist, bench, approval | `raidId` (from `list_raids`) |
| `get_attendance` | Each member's attendance, the figure the roster shows | none |
| `get_loot` | Loot awarded, newest first, with the public reason when the guild shares it | `limit`, `before` (the `next` of the previous page) |
| `sign_up` | Answer a raid for one of the guild's characters (only with the `write:signups` permission) | `raidId`, `character` (a member `key` from `get_roster`), `status` (`yes`, `tentative`, `late`, `no`), optional `spec`, `reason` |

<!-- full -->
Paging: `get_roster` returns `total` and `next`; pass `next` as `offset` until it is null. `get_loot` returns `next`; pass it as `before`. Read every page before you give totals.
<!-- /full -->

## Workflows

**Raid lineup from sign-ups.** `list_raids` → pick the raid (ask if more than one fits) → `get_raid_signups` → `get_roster` for item level, spec and main/alt. Count tanks, healers and DPS among `yes` and `late`; show `tentative` apart, and the waitlist and bench apart. Flag missing roles against the raid's `size`. Suggest a lineup, never decide one: the raid leader does.

**Attendance report.** `get_attendance` gives the guild's own figure for each member. For a period, use `list_raids` to say which raids fell inside it and `get_raid_signups` for each to count who answered. Say plainly that the attendance figure is the site's rule and sign-ups are not presence.

**Loot summary and fairness.** Page `get_loot` back to the start of the period. Group by player and by raid; show items per player next to their attendance. Point out who received nothing and who received much, without accusing anyone: loot rules (priorities, soft reserves, council) are the guild's, and `why` shows the reason only where the guild shares it.

**Who has not signed up.** `get_raid_signups` for the raid, `get_roster` for the members (mains first, by `mainKey`), then list members with no answer. Leave alts out unless asked.

**Boss prep from gear.** `get_roster` with `gear: true` and a small `limit`, for the raid's sign-ups only. Compare item level, enchants and gems with what the encounter asks for, and list concrete gaps per character. Use only what the data shows; say so when gear is missing (null means the addon never sent it).

<!-- full -->
**Next raid at a glance.** `list_raids`, the first upcoming one with status `open`: its time (convert to the person's time zone when you know it), its counts and when sign-ups close (`signupsCloseAt`).
<!-- /full -->

## Output

- Tables for lists of members, sign-ups and loot; keep columns few: name, class, role, the figure asked for.
- Character names exactly as in game, accents included. Never translate them. Raid and boss names stay as the game writes them.
- Answer in the person's language.
- Dates in the person's time zone when you know it; otherwise say the time is UTC.
- Say what the numbers are based on (which raids, which period) and what is missing.

## Privacy

- Members who asked not to be named are left out by GuildOS and counted in `hidden`, or shown as a sign-up with no character. Keep it that way: never try to work out who they are, never name them, and say only that some members are hidden.
- No Discord account, e-mail or real name is in the data; do not ask for them.
- Guild data stays in the conversation. Do not post it elsewhere unless the person asks.

## Writes

GuildOS is read-only for you unless the person explicitly asks you to sign a character up. Then:

1. Find the raid (`list_raids`) and the character's `key` (`get_roster`).
2. Show what you will do (character, raid, date, status, spec) and wait for a clear yes.
3. Call `sign_up` once. Report the answer: the raid's limits, waitlist, approval and deadline decide, so the result can be "waitlisted" or refused.

Never sign up several characters, or other people's characters, without the person confirming each one.

## Errors

- **401 / unauthorized**: the sign-in expired or was revoked, or the key is no longer valid. Ask the person to reconnect GuildOS in their client (sign in again, or ask an officer for a new key).
- **403 `plan_required`**: the guild does not have the Cidadela tier (or it ended). Explain that the AI connection needs Cidadela, set by the guild's officers at https://guildos.me/pricing. With an API key the same case is a 401.
- **403 `forbidden` or "unknown tool"**: the connection was not given that permission (for example `write:signups`). Reconnect and tick it, or ask an officer for a key with that scope.
- **429 `rate_limited`**: 60 requests a minute. Wait `retryAfter` seconds; fetch fewer pages.
- **`not_found`**: the raid is not this guild's or no longer in the window. List raids again.
- `sign_up` errors (`character`, `status`, `closed`, ...): say what it means in plain words and do not retry with other values on your own.
