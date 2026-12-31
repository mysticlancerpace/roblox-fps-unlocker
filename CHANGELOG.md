# Changelog

All notable changes to **FPS Unlocker for Roblox — free Roblox FPS unlocker and lag fix for Windows** are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## 1.3.8 — 31 December 2026

A maintenance release.

### Fixes

- Cap settings survive platform updates
- Presets apply on 360 Hz monitors

## 1.3.7 — 30 December 2026

A maintenance release.

### Fixes

- Cap settings survive platform updates
- Presets apply on 360 Hz monitors

## 1.3.6 — 28 December 2026

A maintenance release.

### Fixes

- Cap settings survive platform updates
- Presets apply on 360 Hz monitors

## 1.3.5 — 26 December 2026

A maintenance release.

### Fixes

- Cap settings survive platform updates
- Presets apply on 360 Hz monitors

## 1.3.4 — 25 December 2026

A maintenance release.

### Fixes

- Cap settings survive platform updates
- Presets apply on 360 Hz monitors

## 1.3.3 — 24 December 2026

A maintenance release.

### Fixes

- Cap settings survive platform updates
- Presets apply on 360 Hz monitors

## 1.3.2 — 22 December 2026

A maintenance release.

### Fixes

- Cap settings survive the platform update channel
- Presets apply correctly on 360 Hz monitors

## 1.3.1 — 18 December 2026

A maintenance release.

### Fixes

- Cap settings survive the platform update channel
- Presets apply correctly on 360 Hz monitors

## 1.3.0 — 13 December 2026

A maintenance release.

### Fixes

- Cap settings survive the platform update channel
- Presets apply correctly on 360 Hz monitors

## 1.2.9 — 10 December 2026

A maintenance release.

### Fixes

- Cap settings survive the platform update channel
- Presets apply correctly on 360 Hz monitors

## 1.2.8 — 09 December 2026

A maintenance release.

### Fixes

- Cap settings survive the December platform channel
- Preset 240 Hz applies without flicker on mixed monitors

## 1.2.7 — 7 December 2026

A maintenance release.

### Fixes

- Cap settings survive the December platform update.
- Presets work on 480 Hz monitors.

## [Unreleased]

### Planned
- Per-monitor profiles for laptops with an external screen
- Battery profile: 60 FPS on battery, full rate when plugged in
- Fishstrap and Voidstrap detection
- Portuguese, German and Filipino translations

## 1.2.0 — 06 December 2026

A maintenance release.

### Fixes

- Settings survive the December Roblox update channel
- Presets apply correctly on 360 Hz monitors

## 1.1.0 — 05 December 2026

A maintenance release.

### Fixes

- Frame cap settings survive the current Roblox update channel
- Preset 240 Hz no longer flickers on mixed-refresh monitors

## [1.0.0] — 2026-11-27

First public release.

### Added
- **Unlock** screen: frame cap presets 60, 120, 144, 165, 240 and Max, defaulting to the monitor's refresh rate read from Windows. The cap is written to `FramerateCap` in `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml`, the same value the in-game Maximum Frame Rate option saves, and only while Roblox is closed.
- **Lag fix** screen using only flags on Roblox's fast flag allowlist (introduced 29 September 2025): texture quality, far-away detail (CSG level-of-detail distances), grass distance, pause light and shadow updates, graphics API, forced MSAA. Written to `ClientSettings\ClientAppSettings.json` in the current version folder.
- **Pause background apps** while Roblox is open (OneDrive sync, launchers and updaters you pick), resumed when Roblox closes.
- **Keep after updates**: a tray watcher notices new `version-…` folders, copies the lag fixes into them and checks that the frame cap was not reset.
- **FPS test**: 30 or 60 seconds of frame times recorded with PresentMon from outside Roblox, before and after, with average FPS, 1% low and frame time; CSV export.
- **Installs**: detection of Roblox Player, Bloxstrap (frame cap only, fast flags left to Bloxstrap), the Microsoft Store version and Roblox Studio (left alone).
- **Backups**: saved before every change, weekly backups kept for 8 weeks, original settings kept forever, one-click restore, reset to Roblox defaults, optional restore on uninstall.
- **Settings**: cap follows refresh rate or a fixed value, reset notifications, daily update check against GitHub Releases, start with Windows, English and Spanish UI.

[Unreleased]: https://github.com/mysticlancerpace/roblox-fps-unlocker/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/tag/v1.0.0
