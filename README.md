<div align="center">

<img src="assets/banner.svg" alt="Roblox FPS unlocker: Roblox stops at 60 FPS, a 240 Hz monitor can show 240 frames per second" width="100%">

<h1>FPS Unlocker for Roblox — Free Roblox FPS Unlocker and Lag Fix for Windows</h1>

<p><b>FPS Unlocker for Roblox</b> is a free, open-source <b>Roblox FPS unlocker</b> for Windows 10 and 11 that sets the <b>Roblox frame cap</b> to your monitor's refresh rate in one click, keeps it after Roblox updates and fixes lag in busy servers.<br>
120, 144, 165 or <b>Roblox 240 FPS</b>, written to the same settings file the in-game menu uses. Nothing injected.</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-4cb4ff?style=flat-square&labelColor=12151c"></a>
<img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-4cb4ff?style=flat-square&labelColor=12151c">
<a href="https://github.com/DISCORD_INVITE"><img alt="Discord community" src="https://img.shields.io/badge/Discord-join-4cb4ff?style=flat-square&labelColor=12151c"></a>
</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="Download FPS Unlocker for Roblox for Windows (installer)" src="https://img.shields.io/badge/Download_for_Windows-installer-4cb4ff?style=for-the-badge&labelColor=04182b&logo=windows&logoColor=white"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="Download the portable zip" src="https://img.shields.io/badge/Portable-zip-12151c?style=for-the-badge&labelColor=12151c&color=222733"></a>
</p>

<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a>

<p>
<a href="#why-is-roblox-capped-at-60-fps">Why 60?</a> ·
<a href="#quick-start-3-steps">Quick start</a> ·
<a href="#what-it-does">Features</a> ·
<a href="#in-game-setting-vs-fps-unlocker">In-game setting vs FPS Unlocker</a> ·
<a href="#faq">FAQ</a> ·
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest">Releases</a>
</p>

</div>

---

## At a glance

| | |
|---|---|
| **What it is** | Roblox FPS unlocker and lag fix for PC |
| **Price / license** | Free, MIT open source. No ads, no account |
| **Platforms** | Windows 10 (1909+) and Windows 11, x64. Roblox Player (roblox.com or Bloxstrap); the Microsoft Store version gets the frame cap only |
| **Data** | No telemetry. The only network call is the update check |
| **Main features** | Frame cap matched to your monitor (120 / 144 / 165 / 240 / Max), kept after Roblox updates, lag fixes with allowlisted fast flags, pause background apps, before/after FPS test, backups and one-click restore |
| **What it changes / never touches** | Frame cap: `FramerateCap` in `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml`, the file the in-game Maximum Frame Rate option saves. Lag fixes: allowlisted flags in the current version folder's `ClientAppSettings.json`. Never opens the Roblox process, injects DLLs or edits memory |
| **Anti-cheat** | Hyperion is not touched. No third-party tool can promise anything on Roblox's behalf, and this one never claims to be "ban-proof" |
| **Alternative to** | `rbxfpsunlocker` (archived June 2024); works next to the in-game Maximum Frame Rate option and Bloxstrap |
| **Version** | 1.0.0 |

## Why is Roblox capped at 60 FPS?

Roblox ships with a **frame cap of 60 FPS**. Most phones, laptops and office monitors refresh 60 times a second, so for years 60 was a sensible default. But a gaming monitor at 144, 165 or 240 Hz can show far more frames than that. With the cap on, the monitor shows the same picture several times in a row and the game feels heavier than it is.

In plain words: **your PC may be able to draw 200+ frames a second, Roblox asks it to stop at 60, and your monitor waits.**

Two things changed recently, and most "Roblox FPS unlocker" guides online are out of date:

1. **2024:** Roblox added a **Maximum Frame Rate** option to its in-game settings on PC. It offers a few fixed steps, up to 240.
2. **29 September 2025:** Roblox started reading only an **allowlist** of fast flags from `ClientAppSettings.json`. The old frame-rate flag is not on that list, so tweaks that relied on it are now ignored.

FPS Unlocker for Roblox works with both of those changes, not around them. It sets the frame cap in the same place the in-game menu saves it, matches it to your monitor, checks it after every Roblox update, and only uses flags that Roblox still allows for its lag fixes.

## Quick start (3 steps)

| 1. Download | 2. Close Roblox | 3. Click **Unlock** |
|---|---|---|
| Get the [installer or portable zip](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest). No account needed. | Roblox saves its settings when it closes, so it has to be closed to keep the new cap. | The app reads your monitor's refresh rate (240 Hz here) and sets the cap to it. Join a game and press <kbd>Shift</kbd>+<kbd>F5</kbd> to see the FPS. |

<div align="center">
<img src="assets/gifs/unlock-roblox-fps.gif" alt="Unlock Roblox FPS demo: choosing 120, 144 and then 240 FPS and clicking Unlock 240 FPS" width="860">
</div>

## What it does

<table>
<tr>
<td width="33%" valign="top">✓ <b>One-click FPS unlock</b><br><sub>Sets the Roblox frame cap to 120, 144, 165, 240 or Max. Defaults to your monitor's refresh rate.</sub></td>
<td width="33%" valign="top">✓ <b>Kept after Roblox updates</b><br><sub>Updates install into a new <code>version-…</code> folder. The app notices, re-applies your lag fixes there and checks the cap.</sub></td>
<td width="33%" valign="top">✓ <b>Lighter in busy servers</b><br><sub>Simpler far-away detail and shorter grass distance, using only flags on Roblox's allowlist.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Texture quality</b><br><sub>Low, Auto or High. Low saves video memory on 4 GB graphics cards and laptops.</sub></td>
<td valign="top">✓ <b>Skip shadows</b><br><sub>Pauses light and shadow updates. Usually the biggest win on integrated graphics.</sub></td>
<td valign="top">✓ <b>Pause background apps</b><br><sub>OneDrive sync, game launchers and updaters wait while Roblox is open, then come back.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Before and after FPS test</b><br><sub>30 or 60 seconds, frame times recorded with PresentMon from outside Roblox: average FPS, 1% low, frame time.</sub></td>
<td valign="top">✓ <b>Finds every Roblox install</b><br><sub>Roblox Player, Bloxstrap and the Microsoft Store version, so changes go to the right place.</sub></td>
<td valign="top">✓ <b>Backups and one-click restore</b><br><sub>Saved before every change. Your original settings are kept forever and can come back on uninstall.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Graphics API and anti-aliasing</b><br><sub>Try DirectX 11 or Vulkan if you get stutter; turn forced MSAA off for speed.</sub></td>
<td valign="top">✓ <b>Nothing injected</b><br><sub>No DLLs, no memory editing, Hyperion is not touched. Only Roblox's own settings files change.</sub></td>
<td valign="top">✓ <b>Free, open source, private</b><br><sub>MIT license, no ads, no account, no telemetry. The only network call is the update check.</sub></td>
</tr>
</table>

## Screenshots

<div align="center">
<img src="assets/screenshots/roblox-lag-fix.png" alt="Roblox lag fix screen: texture quality, far-away detail, grass, skip shadows, graphics API and pause background apps" width="860">
<table>
<tr>
<td width="50%"><img src="assets/screenshots/roblox-fps-test-before-after.png" alt="Roblox FPS test: frame time chart before and after unlocking, average 60 to 212 FPS, 1% low 49 to 141" width="420"></td>
<td width="50%"><img src="assets/screenshots/roblox-update-keeps-fps-unlock.png" alt="Roblox installs screen: Roblox Player version folder, Bloxstrap detected, settings re-applied after Roblox update" width="420"></td>
</tr>
<tr>
<td align="center"><sub>FPS test: same 30 seconds, before and after</sub></td>
<td align="center"><sub>Roblox updated, your 240 stayed</sub></td>
</tr>
</table>
</div>

<details>
<summary><b>Two more screens: backups and settings</b></summary>
<br>
<img src="assets/screenshots/roblox-settings-backup-restore.png" alt="Roblox settings backup and restore screen with original settings kept forever" width="420">
<img src="assets/screenshots/roblox-fps-unlocker-settings.png" alt="FPS Unlocker for Roblox settings: detected 240 Hz monitor, frame cap follows refresh rate, start with Windows" width="420">
<br>
<img src="assets/gifs/roblox-update-reapply.gif" alt="Roblox update detected, new version folder found and 240 FPS re-applied automatically" width="420">
<img src="assets/gifs/roblox-fps-test.gif" alt="Roblox FPS test recording frame times for 30 seconds and showing the before and after result" width="420">
</details>

## In-game setting vs FPS Unlocker

Honest version: **the built-in Maximum Frame Rate option is good**, and if your monitor's refresh rate is one of its steps and you don't need lag fixes, you may not need this app at all. Here is where they differ, at time of writing:

| | Roblox in-game setting | FPS Unlocker for Roblox |
|---|---|---|
| Price | Free | Free, open source (MIT) |
| Frame cap choices | Fixed steps, up to 240 | Any value from your monitor (for example 165 or 175), up to 240, plus Max |
| Knows your monitor's refresh rate | No, you pick a step | Yes, reads it from Windows |
| After a Roblox update | The cap is kept | The cap is checked, lag fixes are copied into the new version folder |
| Lag fixes | One Graphics Quality slider | Texture quality, far-away detail, grass, shadows, graphics API, anti-aliasing |
| Pause background apps | No | Yes, while Roblox is open |
| Before and after FPS test | FPS counter (<kbd>Shift</kbd>+<kbd>F5</kbd>) | Frame-time recording, average, 1% low |
| Backups and restore | Not needed | Before every change, one click |
| Platforms | Windows, and Mac where Roblox offers it | Windows 10 and 11 only |

**Older tools, neutrally:** the well-known open-source `rbxfpsunlocker` was archived by its author in June 2024, after Roblox added the in-game option. Custom launchers (bootstrappers) such as Bloxstrap and Fishstrap have their own fast flag editors; since the allowlist, they can only apply allowlisted flags too. FPS Unlocker works next to them: when it finds Bloxstrap, it leaves fast flags to Bloxstrap and only sets the frame cap. All of this is at time of writing and may change.

## Myths, busted

| You may have read | What is actually true |
|---|---|
| "You need an injector to get past 60 FPS." | No. Roblox has its own Maximum Frame Rate setting, and the cap is saved in a normal settings file. |
| "Paste `DFIntTaskSchedulerTargetFps` into ClientAppSettings.json." | Since 29 September 2025 Roblox ignores flags that are not on its allowlist, and this one is not on it. |
| "More FPS means less ping." | FPS is how fast your PC draws. Ping is your connection to the server. Unlocking FPS makes the game smoother, not the network faster. |
| "Unlocking FPS will cook your PC." | Your GPU works harder at 240 than at 60, like in any other game. If you're on a laptop on battery, 60 or 120 is a fine choice. |
| "Any FPS unlocker is guaranteed safe from bans." | No tool can promise that. This one only changes settings files, which is the same thing the in-game menu does. |

## Download

| Package | File | Notes |
|---|---|---|
| Installer | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | Recommended. Adds the tray watcher that re-applies after Roblox updates |
| Portable | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | No install. Settings in the app folder |
| Checksums | [`SHA256SUMS.txt`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | Verify before running |
| winget / Scoop | `winget install FPSUnlockerRoblox` · `scoop install roblox-fps-unlocker` | Submitted after 1.0.0, availability may lag the release |

**System requirements:** Windows 10 (1909+) or Windows 11, x64, about 9 MB of disk space. Roblox Player installed from roblox.com (or via Bloxstrap). The Microsoft Store version of Roblox can only use the frame cap, not lag fixes.

Windows SmartScreen may warn about a new app with few downloads. Check the SHA-256 checksum and only download from this repository's Releases page.

## FAQ

<details>
<summary><b>How to get more than 60 FPS in Roblox?</b></summary>

Close Roblox, open FPS Unlocker, keep the suggested value (your monitor's refresh rate) and click **Unlock**. Without the app: in Roblox, open the menu (<kbd>Esc</kbd>) → Settings → **Maximum Frame Rate** and pick the highest step your monitor supports. In both cases check that Windows actually runs your monitor at its full refresh rate (Settings → Display → Advanced display).
</details>

<details>
<summary><b>Is Roblox FPS unlocker bannable? Can I get banned for using it?</b></summary>

No third-party tool can promise that on Roblox's behalf, but this one only changes Roblox's own settings files: the frame cap the in-game menu also saves, and fast flags that Roblox puts on its public allowlist. Nothing is injected, no memory is read or written, and the anti-cheat (Hyperion) is not touched. Roblox has said that flags outside the allowlist are simply ignored. This project never claims to be "ban-proof" or "undetectable".
</details>

<details>
<summary><b>Does it touch Hyperion / Byfron anti-cheat?</b></summary>

No. The app does not open the Roblox process at all. It writes files while Roblox is closed and, when you run an FPS test, reads frame timing from Windows with PresentMon (the same event tracing that overlays and capture tools use).
</details>

<details>
<summary><b>Roblox FPS cap 240: can I go above 240 FPS?</b></summary>

Not dependably. 240 is the highest value Roblox officially supports at time of writing. The **Max** button removes the cap in the settings file, but recent Roblox versions may still stop at 240, and Roblox staff have said that higher rates are not officially supported. For 360 Hz and 480 Hz monitors, 240 is the dependable choice.
</details>

<details>
<summary><b>I unlocked it, but Roblox is still stuck at 60 FPS. Why?</b></summary>

Usually one of these: Windows runs the monitor at 60 Hz; VSync or a frame limiter is on in the NVIDIA, AMD or Intel control panel; the laptop is on battery saver; Roblox was open while you applied (it overwrites the file when it closes); or you changed Maximum Frame Rate in game afterwards. The app warns about the last two.
</details>

<details>
<summary><b>Do fast flags still work in Roblox in 2026?</b></summary>

Only the ones on Roblox's allowlist (introduced on 29 September 2025). Texture quality, level-of-detail distances, grass distance, the graphics API and MSAA are on it at time of writing; the old FPS flag is not. Roblox says the list can change, so the app re-checks its flags with every release.
</details>

<details>
<summary><b>Will this fix lag in Roblox?</b></summary>

Yes, if the lag comes from your PC: low FPS in busy servers, video memory running out, stutter from background apps. It can't fix network lag (high ping, rubber-banding) or a slow game server.
</details>

<details>
<summary><b>Where are ClientAppSettings.json and GlobalBasicSettings_13.xml?</b></summary>

The frame cap is in `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` (`FramerateCap`). Fast flags go to `%LOCALAPPDATA%\Roblox\Versions\version-…\ClientSettings\ClientAppSettings.json`, inside the current version folder, which is why they disappear after updates unless something copies them over.
</details>

<details>
<summary><b>Why did my Roblox FPS reset after an update?</b></summary>

Roblox installs each update into a new `version-…` folder, and the old folder (with your `ClientAppSettings.json`) is removed. Keep **Keep after updates** on: the tray watcher sees the new folder and re-applies your lag fixes, usually before you join a game.
</details>

<details>
<summary><b>Is there a Roblox FPS unlocker for Mac, mobile or Xbox?</b></summary>

No, this app is Windows only. On Mac, look for Roblox's in-game Maximum Frame Rate option. On phones and consoles the frame rate is decided by Roblox and the device.
</details>

<details>
<summary><b>Is it a virus? Windows Defender or SmartScreen warned me.</b></summary>

No, not when it comes from this repository's Releases page. The source code is public and every release comes with SHA-256 checksums. SmartScreen warns about new apps with few downloads. Download only from this repository's Releases page; copies on other sites may be repackaged with malware.
</details>

<details>
<summary><b>How do I undo everything?</b></summary>

Open **Backups**, select **Original settings** and click **Restore this backup**, or click **Reset Roblox to its defaults**. With **Restore on uninstall** on, uninstalling puts your original settings back too.
</details>

## Roadmap

- [x] Frame cap matched to the monitor, kept after Roblox updates
- [x] Lag fixes using allowlisted flags only, pause background apps
- [x] Before and after FPS test with PresentMon
- [ ] Per-monitor profiles for laptops with an external screen
- [ ] Battery profile: 60 FPS on battery, full rate when plugged in
- [ ] Fishstrap and Voidstrap detection
- [ ] More languages (Portuguese, German, Filipino)

## Built with

<img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-222733?style=flat-square&labelColor=12151c"> <img alt="Rust" src="https://img.shields.io/badge/Rust-stable-222733?style=flat-square&labelColor=12151c"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-222733?style=flat-square&labelColor=12151c"> <img alt="PresentMon" src="https://img.shields.io/badge/PresentMon-frame_times-222733?style=flat-square&labelColor=12151c">

## Contributing

Bug reports, translations and lag fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: every change must touch only settings files or Windows options, and be reversible. Security issues: [SECURITY.md](SECURITY.md).

<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/graphs/contributors"><img src="https://contrib.rocks/image?repo=mysticlancerpace/roblox-fps-unlocker" alt="Contributors to FPS Unlocker for Roblox" width="400"></a>

<a href="https://star-history.com/#mysticlancerpace/roblox-fps-unlocker&Date"><img src="https://api.star-history.com/svg?repos=mysticlancerpace/roblox-fps-unlocker&type=Date&theme=dark" alt="FPS Unlocker for Roblox star history" width="600"></a>

## License and disclaimer

[MIT](LICENSE). FPS Unlocker for Roblox is an independent, community project. **It is not affiliated with, endorsed by or sponsored by Roblox Corporation.** Roblox is a trademark of Roblox Corporation; it is used here only to say which game the app works with. No Roblox logos, artwork or game footage are used. Use the app in line with the Roblox Terms of Use.

---

<div align="center">

If FPS Unlocker for Roblox made your game smoother, **⭐ star the repo** so other players can find it.

<sub>Keywords: roblox fps unlocker, roblox fps cap, unlock fps roblox, roblox 240 fps, roblox lag fix, roblox fps boost, how to get more than 60 fps in roblox, roblox 144 fps, roblox fast flags allowlist, ClientAppSettings.json, desbloquear fps roblox, aumentar fps roblox, quitar lag roblox</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
