# GuildOS MCP tool reference

Server: `https://guildos.me/api/v1/mcp` (Streamable HTTP, JSON-RPC 2.0, stateless). Each tool answers JSON, as text and as `structuredContent`. A tool appears in `tools/list` only when the connection holds its permission.

## get_roster

Permission: `read:roster`. The guild's current members (who left is not listed), by rank, a page at a time.

| Argument | Type | Notes |
| --- | --- | --- |
| `offset` | integer, 0-100000 | Start of the page. Pass the previous answer's `next`. |
| `limit` | integer, 1-200 | Members per page, default 50. |
| `gear` | boolean | Adds each member's equipped items. Large: use a small `limit`. |

Answer: `{ members, hidden, total, next }`. Each member: `key` (the id to pass to `sign_up`), `name`, `class`, `level`, `rank`, `rankIndex`, `itemLevel`, `mainKey` (null for a main, else the main's key), `attendance` (percent, null when no night counted), `spec`, `professions` (`{ name, rank }`), `lastSeenAt`, and with `gear`: `gear` (`{ slot, itemId, name, quality, itemLevel, enchant?, gems?, suffix? }`, null when the addon never sent it). `hidden` counts members who asked not to be named. `next` is null on the last page.

## list_raids

Permission: `read:raids`. No arguments. Raids from 30 days ago to 90 days ahead, oldest first.

Answer: `{ raids }`. Each raid: `id`, `title`, `startsAt` (ISO, UTC), `status` (`open`, `locked`, `cancelled`), `kind`, `size`, `difficulty`, `instances`, `signupsCloseAt`, `counts` (`yes`, `late`, `tentative`, `no`, `waitlisted`).

## get_raid_signups

Permission: `read:raids`.

| Argument | Type | Notes |
| --- | --- | --- |
| `raidId` | string, required | An `id` from `list_raids`. |

Answer: `{ raidId, signups }`, or `{ error: "not_found" }`. Each sign-up: `character` (`{ key, name, class }`, or null for someone who asked not to be named), `status` (`yes`, `tentative`, `late`, `no`), `role` (`TANK`, `HEALER`, `DPS`), `spec`, `waitlisted`, `benched`, `approved` (null when the raid needs no approval), `signedAt`.

## get_attendance

Permission: `read:attendance`. No arguments.

Answer: `{ members, hidden }`. Each member: `key`, `name`, `attendance` (percent, null when no night counted yet).

## get_loot

Permission: `read:loot`. Newest first.

| Argument | Type | Notes |
| --- | --- | --- |
| `limit` | integer, 1-500 | Items per page, default 100. |
| `before` | integer, epoch seconds | The previous answer's `next`, to page back. |

Answer: `{ items, hidden, next }`. Each item: `playerKey`, `player`, `itemId`, `itemName`, `quality` (game quality, 4 = epic), `at` (ISO), `raid`, `why` (the reason as the guild shares it publicly, or null).

## sign_up

Permission: `write:signups` (opt-in at sign-in, or a key given that scope). Not read-only. Ask the person first.

| Argument | Type | Notes |
| --- | --- | --- |
| `raidId` | string, required | From `list_raids`. |
| `character` | string, required | A member `key` from `get_roster`. |
| `status` | `yes`, `tentative`, `late` or `no`, required | |
| `spec` | string | Optional; must be a spec of the character's class. |
| `reason` | string, up to 200 | Optional note, for example why late. |

Answer: `{ signup }` (the sign-up as `get_raid_signups` shows it; it may be `waitlisted`), or `{ error }`: `character` (not a confirmed member today), `raid` (not this guild's), `status`, `closed` (locked, past, deadline, wrong game or spec), `body`.

## HTTP errors

| Status | Body | Meaning |
| --- | --- | --- |
| 401 | `unauthorized` | No valid sign-in or key (also an API key whose guild lost the tier). Reconnect. |
| 403 | `plan_required` | The guild does not have Cidadela. |
| 403 | `forbidden` | The connection lacks that permission. |
| 429 | `rate_limited` | 60 requests a minute; wait `retryAfter` seconds. |
