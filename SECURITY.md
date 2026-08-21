# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/mysticlancerpace/roblox-fps-unlocker/security/advisories/new).

We aim to acknowledge reports within **48 hours** and ship a fix for confirmed critical issues within **7 days**.

## Official downloads only

FPS Unlocker for Roblox is distributed **only** through [GitHub Releases](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases) and, once accepted, winget and Scoop. Every release is published with SHA-256 checksums.

"Roblox FPS unlocker" is a popular search term, and fake downloads with similar names are common, sometimes bundled with password stealers. If a site asks you to turn off your antivirus or to enter your Roblox password, it is not this project. This app never asks for your Roblox account.

## What the app can access

- `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` (frame cap), read and written while Roblox is closed
- `%LOCALAPPDATA%\Roblox\Versions\version-…\ClientSettings\ClientAppSettings.json` (allowlisted lag fix flags)
- Bloxstrap's folder, read only, to detect it
- Background apps you select, paused or closed while Roblox runs and resumed afterwards
- Frame timing events from Windows via PresentMon, only during an FPS test
- Its own folder `%LOCALAPPDATA%\FPSUnlockerRoblox` (settings, backups, logs)

It does not open the Roblox process, does not read cookies or account data, and has no telemetry. The only network request is the optional update check against GitHub Releases.
