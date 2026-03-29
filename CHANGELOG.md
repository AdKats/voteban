# Changelog

## v2.1.0 — Procon v2 Refactor

- Move source to `src/` directory, strip BOM, convert to UTF-8 with LF line endings
- Convert code style to System types (`String`, `Int32`, `Boolean`, etc.)
- Remove `d.bash` utility script
- Add `.editorconfig` for code style enforcement
- Add `CVoteBan.csproj` for CI format checks (not a build file)
- Add CI and release GitHub Actions workflows
- Add `CLAUDE.md`, `README.md`, `CHANGELOG.md`, `LICENSE`, `.gitignore`

## v2.0.1.0

- Changed plugin file to `CVoteBan.cs` (supports both BF3 and BF4)
- Changed name to "Vote Ban"

## v2.0.0.3

- Important fixes

## v2.0.0.0

- Version 2 release
- BF3 cleanup and trigger word improvements
- Reset handling improvements

## v1.5.0

- Added player count threshold messages
- Added Vote Ban and Vote Kick player count threshold feature

## v1.3.0

- Added customizable in-game messages
- Additional message types and formatting options
