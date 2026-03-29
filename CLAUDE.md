# CVoteBan — Procon v2 Plugin

## Project Overview

CVoteBan is a C# plugin for Procon v2 (Battlefield game server administration) that allows players to initiate democratic votes to ban or kick other players from the server.

- **Language:** C#
- **License:** GPLv3
- **Author:** TimSad
- **Version:** 2.0.1.0
- **Supported games:** BF3, BF4
- **Dependencies:** None (Procon v2 runtime only)

## Architecture

Single-file plugin: `src/CVoteBan.cs`

The plugin class `CVoteBan` extends `PRoConPluginAPI` and implements `IPRoConPluginInterface`.

### Key Components

- **Vote Ban system** — Configurable threshold-based vote to ban players (by GUID, IP, Name, or PB GUID)
- **Vote Kick system** — Configurable threshold-based vote to kick players
- **Hack Cry Responder** — Detects trigger words ("hack", configurable) and informs players about the vote system
- **Whitelist system** — Protects admins and specified players/clan tags from being voted against
- **BattlelogClient** — Inner class for fetching clan tags from Battlelog (BF3)

### Event Registrations

Registered in `OnPluginLoaded()`:
- `OnGlobalChat` — Main chat handler for all vote commands
- `OnTeamChat` — Delegates to OnGlobalChat
- `OnSquadChat` — Delegates to OnGlobalChat
- `OnListPlayers` — Processes player lists for vote validation, banning, kicking
- `OnRoundOver` — Resets all vote state
- `OnPunkbusterPlayerInfo` — Handles IP/PB GUID-based bans
- `OnPunkbusterEndPlayerInfo` — Fallback for PB-based bans when player not found live
- `OnPlayerLeft` — Cancels kick votes if target leaves
- `OnLevelLoaded` — Resets state on map change

### Threading Model

Uses `System.Timers.Timer` for:
- **Vote duration timer** — Ends vote after configured timeout (minutes)
- **Vote progress display timer** — Periodically shows vote progress in chat (seconds)

No dedicated consumer threads. All processing is event-driven via Procon callbacks.

### In-Game Commands (configurable)

- `!voteban <player> <reason>` — Start a vote ban request
- `!votekick <player>` — Start a vote kick request
- `!yes` / `!no` — Cast vote or confirm/deny suggested player name
- `!cancelvote` — Cancel current vote (admin only)

## Code Style

Style is enforced by `.editorconfig` and checked via `dotnet format` in CI.

**Critical conventions:**
- **Use `String`, `Int32`, `Boolean`, `Double`** — NOT `string`, `int`, `bool`, `double`. The codebase uses explicit System type names everywhere.
- **Allman brace style** — opening brace on its own line
- **4 spaces** for indentation, LF line endings
- **Block-scoped namespaces** (not file-scoped)
- **`using` directives outside namespace**, System usings first

## Build & CI

- `CVoteBan.csproj` at root is a **CI-only artifact** for `dotnet format`. It is NOT a real build file — Procon v2 assemblies are unavailable for compilation.
- **CI workflow** (`.github/workflows/ci.yml`): runs on push to `master` and PRs. Checks `dotnet format whitespace` and `dotnet format style --exclude-diagnostics IDE1007`.
- **Release workflow** (`.github/workflows/release.yml`): triggered by `v*` tags. Packages `.cs` files from `src/` into a zip and creates a GitHub Release.

### Running style checks locally

```bash
dotnet restore
dotnet format whitespace --verify-no-changes
dotnet format style --verify-no-changes --severity warn --exclude-diagnostics IDE1007
```

## Branch Structure

- `master` — current development, Procon v2 only
- `legacy` — archived Procon v1 version, no longer maintained
