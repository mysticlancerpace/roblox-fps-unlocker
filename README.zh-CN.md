<div align="center">

<img src="assets/banner.svg" alt="Roblox 帧数解锁：Roblox 默认锁在 60 FPS，而 240 Hz 显示器每秒能显示 240 帧" width="100%">

<h1>FPS Unlocker for Roblox：免费的 Roblox 帧数解锁与卡顿优化工具（Windows）</h1>

<p><b>FPS Unlocker for Roblox</b> 是一款适用于 Windows 10 和 11 的免费开源 <b>Roblox 帧数解锁</b>工具：一键把 <b>Roblox 帧数上限</b>设为显示器的刷新率，Roblox 更新后依然保留，还能缓解人多服务器里的卡顿。<br>
120、144、165 或 <b>Roblox 240 帧</b>，写入的是游戏内菜单所用的同一个设置文件。不注入任何东西。</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/stargazers"><img alt="GitHub Star 数" src="https://img.shields.io/github/stars/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="LICENSE"><img alt="MIT 许可证" src="https://img.shields.io/badge/license-MIT-4cb4ff?style=flat-square&labelColor=12151c"></a>
<img alt="Windows 10 和 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-4cb4ff?style=flat-square&labelColor=12151c">
<a href="https://github.com/DISCORD_INVITE"><img alt="Discord 社区" src="https://img.shields.io/badge/Discord-join-4cb4ff?style=flat-square&labelColor=12151c"></a>
</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="下载 Windows 版 FPS Unlocker for Roblox（安装包）" src="https://img.shields.io/badge/Download_for_Windows-installer-4cb4ff?style=for-the-badge&labelColor=04182b&logo=windows&logoColor=white"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="下载便携版 zip" src="https://img.shields.io/badge/Portable-zip-12151c?style=for-the-badge&labelColor=12151c&color=222733"></a>
</p>

<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a>

<p>
<a href="#why-is-roblox-capped-at-60-fps">为什么是 60？</a> ·
<a href="#quick-start-3-steps">快速上手</a> ·
<a href="#what-it-does">功能</a> ·
<a href="#in-game-setting-vs-fps-unlocker">游戏内设置 vs FPS Unlocker</a> ·
<a href="#faq">常见问题</a> ·
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest">下载发布版</a>
</p>

</div>

---

<a id="at-a-glance"></a>
## 一览

| | |
|---|---|
| **这是什么** | 电脑版 Roblox 帧数解锁与卡顿优化工具 |
| **价格 / 许可证** | 免费，MIT 开源。无广告，无需账号 |
| **支持平台** | Windows 10（1909 及以上）和 Windows 11，x64。Roblox Player（roblox.com 或 Bloxstrap）；Microsoft Store 版只能用帧数上限功能 |
| **数据** | 无遥测。唯一的联网请求是检查更新 |
| **主要功能** | 帧数上限匹配显示器（120 / 144 / 165 / 240 / Max），Roblox 更新后自动保留，用白名单内的 fast flags 缓解卡顿，暂停后台程序，优化前后 FPS 测试，备份与一键恢复 |
| **会改什么 / 绝不碰什么** | 帧数上限：`%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` 里的 `FramerateCap`，也就是游戏内“最大帧率”（Maximum Frame Rate）选项保存的那个文件。卡顿优化：当前版本文件夹中 `ClientAppSettings.json` 里的白名单 flags。从不打开 Roblox 进程，不注入 DLL，不修改内存 |
| **反作弊** | 完全不碰 Hyperion。任何第三方工具都无法代表 Roblox 做出任何承诺，本工具也从不声称自己“绝对不会封号” |
| **可替代** | `rbxfpsunlocker`（已于 2024 年 6 月归档）；可与游戏内“最大帧率”选项和 Bloxstrap 同时使用 |
| **版本** | 1.0.0 |

<a id="why-is-roblox-capped-at-60-fps"></a>
## 为什么 Roblox 锁 60 帧？

Roblox 默认的**帧数上限是 60 FPS**。大多数手机、笔记本和办公显示器每秒刷新 60 次，所以多年来 60 一直是合理的默认值。但 144、165 或 240 Hz 的电竞显示器能显示的帧数远不止这些。上限开着时，显示器会把同一画面连续显示好几次，游戏手感比实际更“沉”。

说白了：**你的电脑也许每秒能画 200 多帧，Roblox 却让它停在 60，显示器只能干等。**

最近有两项变化，网上大多数“Roblox 帧数解锁”教程都已经过时了：

1. **2024 年：** Roblox 在电脑版游戏内设置中加入了**最大帧率**（Maximum Frame Rate）选项，提供几个固定档位，最高 240。
2. **2025 年 9 月 29 日：** Roblox 开始只读取 `ClientAppSettings.json` 中**白名单**内的 fast flags。旧的帧率 flag 不在名单里，所以依赖它的改法现在都会被忽略。

FPS Unlocker for Roblox 顺应这两项变化，而不是绕过它们。它把帧数上限写在游戏内菜单保存的同一个位置，按你的显示器自动匹配，每次 Roblox 更新后都会检查一遍，而卡顿优化只使用 Roblox 仍然允许的 flags。

<a id="quick-start-3-steps"></a>
## 快速上手（3 步）

| 1. 下载 | 2. 关闭 Roblox | 3. 点击 **Unlock**（解锁） |
|---|---|---|
| 获取[安装包或便携版 zip](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest)。无需账号。 | Roblox 会在关闭时保存设置，所以必须先关掉它，新的上限才能保留下来。 | 程序会读取显示器的刷新率（这里是 240 Hz）并把上限设为该值。进入游戏后按 <kbd>Shift</kbd>+<kbd>F5</kbd> 即可查看 FPS。 |

<div align="center">
<img src="assets/gifs/unlock-roblox-fps.gif" alt="Roblox 帧数解锁演示：依次选择 120、144、240 FPS，然后点击 Unlock 240 FPS" width="860">
</div>

<a id="what-it-does"></a>
## 功能

<table>
<tr>
<td width="33%" valign="top">✓ <b>一键解锁帧数</b><br><sub>把 Roblox 帧数上限设为 120、144、165、240 或 Max。默认使用你显示器的刷新率。</sub></td>
<td width="33%" valign="top">✓ <b>Roblox 更新后依然有效</b><br><sub>每次更新都会装进新的 <code>version-…</code> 文件夹。程序会发现这一点，把卡顿优化重新应用到新文件夹，并检查帧数上限。</sub></td>
<td width="33%" valign="top">✓ <b>人多的服务器更流畅</b><br><sub>简化远处细节、缩短草地渲染距离，只用 Roblox 白名单内的 flags。</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>纹理质量</b><br><sub>低、自动或高。选“低”可为 4 GB 显卡和笔记本节省显存。</sub></td>
<td valign="top">✓ <b>跳过阴影</b><br><sub>暂停光照和阴影更新。在核显上通常提升最大。</sub></td>
<td valign="top">✓ <b>暂停后台程序</b><br><sub>Roblox 运行期间，OneDrive 同步、游戏启动器和更新程序先等一等，之后再恢复。</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>优化前后 FPS 测试</b><br><sub>30 或 60 秒，在 Roblox 外部用 PresentMon 记录帧时间：平均 FPS、1% low、帧时间。</sub></td>
<td valign="top">✓ <b>找到所有 Roblox 安装</b><br><sub>Roblox Player、Bloxstrap 和 Microsoft Store 版，确保改动写到正确的位置。</sub></td>
<td valign="top">✓ <b>备份与一键恢复</b><br><sub>每次改动前都会保存。你的原始设置永久保留，卸载时也能还原。</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>图形 API 与抗锯齿</b><br><sub>遇到卡顿可试试 DirectX 11 或 Vulkan；关闭强制 MSAA 换取速度。</sub></td>
<td valign="top">✓ <b>不注入任何东西</b><br><sub>不注入 DLL，不修改内存，不碰 Hyperion。只改 Roblox 自己的设置文件。</sub></td>
<td valign="top">✓ <b>免费、开源、保护隐私</b><br><sub>MIT 许可证，无广告，无需账号，无遥测。唯一的联网请求是检查更新。</sub></td>
</tr>
</table>

<a id="screenshots"></a>
## 截图

<div align="center">
<img src="assets/screenshots/roblox-lag-fix.png" alt="Roblox 卡顿优化界面：纹理质量、远处细节、草地、跳过阴影、图形 API 和暂停后台程序" width="860">
<table>
<tr>
<td width="50%"><img src="assets/screenshots/roblox-fps-test-before-after.png" alt="Roblox FPS 测试：解锁前后的帧时间图表，平均帧数从 60 提升到 212 FPS，1% low 从 49 提升到 141" width="420"></td>
<td width="50%"><img src="assets/screenshots/roblox-update-keeps-fps-unlock.png" alt="Roblox 安装界面：Roblox Player 版本文件夹、检测到 Bloxstrap、Roblox 更新后重新应用设置" width="420"></td>
</tr>
<tr>
<td align="center"><sub>FPS 测试：同样的 30 秒，优化前与优化后</sub></td>
<td align="center"><sub>Roblox 更新了，你的 240 还在</sub></td>
</tr>
</table>
</div>

<details>
<summary><b>另外两个界面：备份和设置</b></summary>
<br>
<img src="assets/screenshots/roblox-settings-backup-restore.png" alt="Roblox 设置备份与恢复界面，原始设置永久保留" width="420">
<img src="assets/screenshots/roblox-fps-unlocker-settings.png" alt="FPS Unlocker for Roblox 设置：检测到 240 Hz 显示器、帧数上限跟随刷新率、开机启动" width="420">
<br>
<img src="assets/gifs/roblox-update-reapply.gif" alt="检测到 Roblox 更新，找到新版本文件夹并自动重新应用 240 FPS" width="420">
<img src="assets/gifs/roblox-fps-test.gif" alt="Roblox FPS 测试记录 30 秒帧时间，并显示优化前后的结果" width="420">
</details>

<a id="in-game-setting-vs-fps-unlocker"></a>
## 游戏内设置 vs FPS Unlocker

实话实说：**游戏内置的“最大帧率”选项挺好用**，如果你显示器的刷新率正好是它的某个档位，而且你也不需要卡顿优化，那你可能根本用不着这个程序。截至撰写时，两者的区别如下：

| | Roblox 游戏内设置 | FPS Unlocker for Roblox |
|---|---|---|
| 价格 | 免费 | 免费，开源（MIT） |
| 帧数上限选项 | 固定档位，最高 240 | 按显示器取任意值（例如 165 或 175），最高 240，另有 Max |
| 是否识别显示器刷新率 | 否，需要自己选档位 | 是，从 Windows 读取 |
| Roblox 更新之后 | 上限保留 | 检查上限，并把卡顿优化复制到新的版本文件夹 |
| 卡顿优化 | 一个“图形质量”滑块 | 纹理质量、远处细节、草地、阴影、图形 API、抗锯齿 |
| 暂停后台程序 | 否 | 是，Roblox 运行期间 |
| 优化前后 FPS 测试 | FPS 计数器（<kbd>Shift</kbd>+<kbd>F5</kbd>） | 记录帧时间、平均值、1% low |
| 备份与恢复 | 不需要 | 每次改动前备份，一键恢复 |
| 支持平台 | Windows，以及 Roblox 提供该选项的 Mac | 仅 Windows 10 和 11 |

**客观说说老工具：** 知名的开源工具 `rbxfpsunlocker` 在 Roblox 加入游戏内选项后，已于 2024 年 6 月被作者归档。Bloxstrap、Fishstrap 等自定义启动器（bootstrapper）自带 fast flag 编辑器；白名单生效后，它们同样只能应用白名单内的 flags。FPS Unlocker 可以和它们一起用：检测到 Bloxstrap 时，它会把 fast flags 交给 Bloxstrap 处理，自己只设置帧数上限。以上均为撰写时的情况，今后可能变化。

<a id="myths-busted"></a>
## 常见误区

| 你可能看到过 | 真实情况 |
|---|---|
| “想超过 60 FPS 就得用注入器。” | 不需要。Roblox 自带“最大帧率”设置，上限就保存在一个普通的设置文件里。 |
| “把 `DFIntTaskSchedulerTargetFps` 粘贴到 ClientAppSettings.json 里。” | 自 2025 年 9 月 29 日起，Roblox 会忽略不在白名单内的 flags，而这个 flag 就不在名单里。 |
| “帧数越高，延迟（ping）越低。” | FPS 是电脑画画面的速度，ping 是你和服务器之间的连接。解锁帧数能让游戏更流畅，但不会让网络变快。 |
| “解锁帧数会把电脑烧坏。” | 显卡跑 240 帧确实比 60 帧更累，跟其他游戏一样。如果是笔记本用电池玩，选 60 或 120 就很好。 |
| “任何帧数解锁工具都保证不会封号。” | 没有任何工具能做出这种保证。本工具只修改设置文件，和游戏内菜单做的事情完全一样。 |

<a id="download"></a>
## 下载

| 类型 | 文件 | 说明 |
|---|---|---|
| 安装包 | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | 推荐。附带托盘监控程序，Roblox 更新后会自动重新应用 |
| 便携版 | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | 免安装。设置保存在程序文件夹里 |
| 校验和 | [`SHA256SUMS.txt`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | 运行前先校验 |
| winget / Scoop | `winget install FPSUnlockerRoblox` · `scoop install roblox-fps-unlocker` | 1.0.0 发布后提交，上架时间可能晚于发布 |

**系统要求：** Windows 10（1909 及以上）或 Windows 11，x64，约 9 MB 磁盘空间。从 roblox.com 安装（或通过 Bloxstrap 安装）的 Roblox Player。Microsoft Store 版 Roblox 只能使用帧数上限功能，无法使用卡顿优化。

Windows SmartScreen 可能会对下载量少的新程序发出警告。请核对 SHA-256 校验和，并且只从本仓库的 Releases 页面下载。

<a id="faq"></a>
## 常见问题

<details>
<summary><b>Roblox 怎么解除 60 帧限制？</b></summary>

关闭 Roblox，打开 FPS Unlocker，保留推荐值（你显示器的刷新率），然后点击 **Unlock**。不用本程序的话：在 Roblox 中打开菜单（<kbd>Esc</kbd>）→ 设置 → **最大帧率**（Maximum Frame Rate），选择显示器支持的最高档位。无论哪种方式，都要确认 Windows 确实以满刷新率运行你的显示器（设置 → 显示 → 高级显示）。
</details>

<details>
<summary><b>用 Roblox 帧数解锁工具会封号吗？</b></summary>

任何第三方工具都无法代表 Roblox 做出这种承诺，但本工具只修改 Roblox 自己的设置文件：一是游戏内菜单同样会保存的帧数上限，二是 Roblox 公开白名单里的 fast flags。不注入任何东西，不读写内存，也不碰反作弊（Hyperion）。Roblox 已表示，白名单之外的 flags 会被直接忽略。本项目从不声称自己“绝对不会封号”或“无法被检测”。
</details>

<details>
<summary><b>它会碰 Hyperion / Byfron 反作弊吗？</b></summary>

不会。程序根本不会打开 Roblox 进程。它在 Roblox 关闭时写入文件；运行 FPS 测试时，则通过 PresentMon 从 Windows 读取帧时间（和游戏叠加层、录屏工具用的是同一种事件跟踪）。
</details>

<details>
<summary><b>Roblox 帧数上限 240：能超过 240 FPS 吗？</b></summary>

不太靠谱。截至撰写时，240 是 Roblox 官方支持的最高值。**Max** 按钮会在设置文件里取消上限，但较新的 Roblox 版本可能仍会停在 240，而且 Roblox 工作人员也表示更高的帧率不受官方支持。对于 360 Hz 和 480 Hz 显示器，240 才是稳妥的选择。
</details>

<details>
<summary><b>已经解锁了，Roblox 还是卡在 60 帧，为什么？</b></summary>

通常是以下原因之一：Windows 把显示器设成了 60 Hz；NVIDIA、AMD 或 Intel 控制面板里开了垂直同步（VSync）或帧数限制；笔记本处于省电模式；应用设置时 Roblox 还开着（它关闭时会覆盖这个文件）；或者你之后又在游戏里改了“最大帧率”。后两种情况程序会给出提醒。
</details>

<details>
<summary><b>2026 年 fast flags 在 Roblox 里还有用吗？</b></summary>

只有 Roblox 白名单里的有用（白名单于 2025 年 9 月 29 日推出）。截至撰写时，纹理质量、细节层次（LOD）距离、草地距离、图形 API 和 MSAA 都在名单里，旧的 FPS flag 不在。Roblox 表示名单可能会变，所以程序每次发布新版本都会重新核对它使用的 flags。
</details>

<details>
<summary><b>能解决 Roblox 卡顿吗？</b></summary>

能，前提是卡顿来自你的电脑：人多的服务器里帧数低、显存不够用、后台程序导致的掉帧。它解决不了网络卡顿（ping 高、人物来回瞬移）或游戏服务器本身慢的问题。
</details>

<details>
<summary><b>ClientAppSettings.json 和 GlobalBasicSettings_13.xml 在哪里？</b></summary>

帧数上限在 `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml`（`FramerateCap`）里。Fast flags 写在当前版本文件夹内的 `%LOCALAPPDATA%\Roblox\Versions\version-…\ClientSettings\ClientAppSettings.json`，所以每次更新后它们都会消失，除非有程序把它们复制过去。
</details>

<details>
<summary><b>为什么 Roblox 更新后帧数又被重置了？</b></summary>

Roblox 每次更新都会装进一个新的 `version-…` 文件夹，旧文件夹（连同你的 `ClientAppSettings.json`）会被删除。保持 **Keep after updates**（更新后保留）开启：托盘监控程序会发现新文件夹并重新应用你的卡顿优化，通常在你进入游戏之前就完成了。
</details>

<details>
<summary><b>有 Mac、手机或 Xbox 版的 Roblox 帧数解锁工具吗？</b></summary>

没有，本程序仅支持 Windows。Mac 上可以找找 Roblox 游戏内的“最大帧率”选项。手机和主机上的帧率由 Roblox 和设备本身决定。
</details>

<details>
<summary><b>这是病毒吗？Windows Defender 或 SmartScreen 弹出了警告。</b></summary>

不是，只要是从本仓库的 Releases 页面下载的。源代码完全公开，每个版本都附带 SHA-256 校验和。SmartScreen 会对下载量少的新程序发出警告。请只从本仓库的 Releases 页面下载；其他网站上的副本可能被重新打包并夹带恶意软件。
</details>

<details>
<summary><b>怎么撤销所有改动？</b></summary>

打开 **Backups**（备份），选择 **Original settings**（原始设置），点击 **Restore this backup**（恢复此备份）；或者点击 **Reset Roblox to its defaults**（将 Roblox 重置为默认值）。如果开启了 **Restore on uninstall**（卸载时恢复），卸载时也会把你的原始设置还原回去。
</details>

<a id="roadmap"></a>
## 路线图

- [x] 帧数上限匹配显示器，Roblox 更新后自动保留
- [x] 只用白名单 flags 的卡顿优化，暂停后台程序
- [x] 基于 PresentMon 的优化前后 FPS 测试
- [ ] 为外接显示器的笔记本提供按显示器区分的配置
- [ ] 电池配置：用电池时 60 FPS，插电时满帧
- [ ] 识别 Fishstrap 和 Voidstrap
- [ ] 更多语言（葡萄牙语、德语、菲律宾语）

<a id="built-with"></a>
## 技术栈

<img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-222733?style=flat-square&labelColor=12151c"> <img alt="Rust" src="https://img.shields.io/badge/Rust-stable-222733?style=flat-square&labelColor=12151c"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-222733?style=flat-square&labelColor=12151c"> <img alt="PresentMon" src="https://img.shields.io/badge/PresentMon-frame_times-222733?style=flat-square&labelColor=12151c">

<a id="contributing"></a>
## 参与贡献

欢迎提交 bug 报告、翻译和卡顿优化方案。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)：每项改动都只能涉及设置文件或 Windows 选项，并且必须可以撤销。安全问题请见 [SECURITY.md](SECURITY.md)。

<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/graphs/contributors"><img src="https://contrib.rocks/image?repo=mysticlancerpace/roblox-fps-unlocker" alt="FPS Unlocker for Roblox 的贡献者" width="400"></a>

<a href="https://star-history.com/#mysticlancerpace/roblox-fps-unlocker&Date"><img src="https://api.star-history.com/svg?repos=mysticlancerpace/roblox-fps-unlocker&type=Date&theme=dark" alt="FPS Unlocker for Roblox 的 Star 历史" width="600"></a>

<a id="license-and-disclaimer"></a>
## 许可证与免责声明

[MIT](LICENSE)。FPS Unlocker for Roblox 是一个独立的社区项目。**本项目与 Roblox Corporation 无任何关联，也未获得其认可或赞助。** Roblox 是 Roblox Corporation 的商标；此处使用该名称仅为说明本程序适用于哪款游戏。本项目未使用任何 Roblox 标志、美术素材或游戏画面。请在遵守 Roblox 使用条款的前提下使用本程序。

---

<div align="center">

如果 FPS Unlocker for Roblox 让你的游戏更流畅了，请<b>⭐ 给仓库点个 Star</b>，让更多玩家找到它。

<sub>关键词：Roblox 帧数解锁, Roblox 解除 60 帧, Roblox 卡顿, Roblox 掉帧怎么办, Roblox 提高帧数, Roblox 帧数上限, Roblox 240 帧, Roblox 144 帧, Roblox 怎么超过 60 帧, Roblox 卡顿优化, Roblox fast flags 白名单, 罗布乐思 帧数, roblox fps unlocker, roblox fps cap, roblox 240 fps, roblox lag fix, ClientAppSettings.json</sub>

</div>
