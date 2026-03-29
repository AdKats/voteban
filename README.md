# CVoteBan — Vote Ban/Kick Plugin for Procon

A Procon plugin that enables player-driven voting to ban or kick players from Battlefield servers (BF3, BF4). Useful for combating hackers and disruptive players when admins are not available.

## Features

### Vote Ban
- Players can initiate a vote to ban a suspected cheater or disruptive player
- Configurable number of requests required before a vote begins
- Configurable pass percentage (% of online players who must vote YES)
- Configurable vote duration with periodic progress updates in chat
- Supports ban by GUID, IP, Name, or PunkBuster GUID
- Supports permanent or temporary bans with configurable duration
- Customizable ban reason message with `%player%` and `%reason%` placeholders

### Vote Kick
- Similar to Vote Ban but kicks the player instead of banning
- Independent configuration for thresholds, percentages, and durations

### Hack Cry Responder
- Detects when players mention "hack" (or configurable trigger words) in chat
- Automatically responds with instructions on how to use the vote system
- Configurable trigger count and response message

### Whitelist / Immunity
- Procon admins (users with layer access) are automatically protected
- Additional players can be whitelisted by name
- Entire clan tags can be whitelisted
- Configurable punishment for voting against immune players (None, Kill, Kick, Temp Ban, Perm Ban)

### Fuzzy Player Name Matching
- If a voter misspells a player name, the plugin suggests the closest match
- Substring matching is tried first, then probability-based fuzzy matching
- Players confirm or deny the suggestion with `!yes` or `!no`

## Installation

1. Download `CVoteBan.cs` from the [latest release](../../releases/latest)
2. Place the file in your Procon `Plugins/BF4/` (or `Plugins/BF3/`) directory
3. Restart Procon or reload plugins
4. Enable the plugin and configure settings in the Procon plugin interface

## In-Game Commands

All commands are customizable in the plugin settings.

| Command | Description |
|---------|-------------|
| `!voteban <player> <reason>` | Request a vote to ban a player (reason required on first request) |
| `!votekick <player>` | Request a vote to kick a player |
| `!yes` | Vote YES or confirm a suggested player name |
| `!no` | Vote NO or decline a suggested player name |
| `!cancelvote` | Cancel the current vote (admin only) |

Commands also work with the `@` prefix (e.g., `@voteban`).

## Settings

### Vote Ban
- **Enable Vote Ban?** — Enable/disable vote banning
- **Vote Ban Player Count Threshold** — Minimum players online for vote ban to work (0 = no minimum)
- **Start Vote Ban Number** — Number of `!voteban` requests needed to start the vote
- **Vote Ban Pass Percentage** — Percentage of players who must vote YES
- **Vote Ban Duration (in minutes)** — How long the voting period lasts
- **Vote Ban Progress Display Interval (in seconds)** — How often vote progress is shown
- **Ban Type** — GUID, IP, Name, or PB GUID
- **Ban Duration** — Permanent or Temporary
- **Ban Length (in minutes)** — Duration for temporary bans
- **Ban Reason Message** — Custom message with `%player%` and `%reason%` variables

### Vote Kick
- Same structure as Vote Ban with independent settings

### Hack Cry Responder
- **Enable Hack Cry Responder?** — Enable/disable the responder
- **Hack Cry Trigger Number** — How many trigger words before responding
- **Hack Cry Trigger Response** — Custom response with `%vbcommand%` and `%vkcommand%` variables
- **Additional Triggers** — Extra trigger words besides "hack"

### Whitelist
- **In-Game Names** — Additional protected players
- **Clan Tags** — Protected clan tags
- **Action Taken** — Punishment for voting against immune players
- **Temporary Ban Length** — Duration if action is "Temporarily Ban"

### In-Game Messages
- All plugin messages can be customized via the Message List
- Messages support `say` (chat) and `yell` (on-screen) delivery
- Messages can target `all` players or the relevant `player`

## Author

**TimSad** — [Original forum thread](https://www.phogue.net/forumvb/showthread.php?3582)

## License

GPLv3 — see [LICENSE](LICENSE)
