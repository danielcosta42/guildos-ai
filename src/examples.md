# Example prompts

Things people ask an assistant connected to GuildOS, and the tools that answer them.

| Ask | Tools |
| --- | --- |
| "Who is coming to Thursday's raid, by role?" | `list_raids`, `get_raid_signups` |
| "Build a 25-player lineup for Saturday from the sign-ups." | `list_raids`, `get_raid_signups`, `get_roster` |
| "Which mains have not answered the next raid?" | `list_raids`, `get_raid_signups`, `get_roster` |
| "Attendance report for November: who is under 70%?" | `get_attendance`, `list_raids`, `get_raid_signups` |
| "Summarise loot from the last two weeks. Is it spread fairly?" | `get_loot`, `get_attendance` |
| "Who has the lowest item level among the healers signed up?" | `get_raid_signups`, `get_roster` |
| "Check the tanks' gear for missing enchants before the next boss." | `get_raid_signups`, `get_roster` with `gear: true` |
| "How many members do we have per class?" | `get_roster` (every page) |
| "Sign my Thrall up as late for Friday." | `list_raids`, `get_roster`, then confirm, then `sign_up` |

A good answer names the raid and date it used, shows a table, notes hidden members as a count only, and says what it could not see.
