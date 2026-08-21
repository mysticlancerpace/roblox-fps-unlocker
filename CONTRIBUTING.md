# Contributing to FPS Unlocker for Roblox

Thanks for helping. Bug reports, lag fixes, translations and design work are all welcome.

## Ways to contribute

| You are… | You can… |
|---|---|
| A player | Report bugs, share FPS test results, vote in [Discussions](https://github.com/mysticlancerpace/roblox-fps-unlocker/discussions) |
| Someone who follows Roblox fast flags | Propose or improve a lag fix (see *Rules for lag fixes*), report allowlist changes |
| A translator | Add a locale in `locales/` and translate `README.<lang>.md` |
| A developer | Pick a [`good first issue`](https://github.com/mysticlancerpace/roblox-fps-unlocker/labels/good%20first%20issue) |
| A designer | Improve the UI; sources are in [``](design notes) |

## Rules for lag fixes

Every fix must:

1. Change only things a player could change by hand: `GlobalBasicSettings_13.xml`, `ClientAppSettings.json`, or a Windows option.
2. Use only fast flags that are on **Roblox's current allowlist**. Link the source when you add or change one. Flags that Roblox ignores are not added "just in case".
3. Never inject code, read or write Roblox's memory, hook graphics APIs, modify Roblox program files, or interact with the anti-cheat (Hyperion).
4. Be reversible and covered by backups and restore.
5. Explain in one plain sentence what it does and what it costs in image quality.
6. Come with a before and after FPS test (30 s, same spot, same server) on at least one PC.

## Development setup

```bash
git clone https://github.com/mysticlancerpace/roblox-fps-unlocker.git
cd roblox-fps-unlocker
# toolchain: Rust stable, Node 20+, pnpm
pnpm install
pnpm tauri dev
```

## Pull request checklist

- [ ] One logical change per PR, linked to an issue (`Closes #123`)
- [ ] `pnpm lint` and `cargo test` pass
- [ ] UI changes include re-rendered screenshots (`python render.py .`, see `design notes`)
- [ ] User-facing changes are added to `CHANGELOG.md` under **Unreleased**
- [ ] README.md and README.es.md stay in sync
- [ ] Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:` …)

## Code of conduct

Be kind and constructive. Requests for exploits, injectors, executors or anything that touches the Roblox process will be closed.
