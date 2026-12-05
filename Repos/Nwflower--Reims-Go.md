---
repo: Nwflower/Reims-Go
url: https://github.com/Nwflower/Reims-Go
owner: Nwflower
owner_type: User
language: Go
license: Apache-2.0
description: "Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速的 macOS 虚拟机"
homepage: "reims.dev"
stars: 2400
stars_per_day: 400
forks: 210
open_issues: 42
created: 2026-11-28
pushed_at: 2026-12-05
first_seen: 2026-12-02
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.2.12"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-02
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2026-12-08"
contributor_count: 5
engagement: "low"
issue_close_rate: 49
repo_size_kb: 4688
readme_length: 5072
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-02"
star_history: "2026-12-02:1756,2026-12-04:2036,2026-12-05:2400"
tags:
  - github
  - "category/other"
  - "lang/go"
  - "topic/golang"
  - "topic/gpu_acceleration"
  - "topic/macos"
  - "topic/qemu"
  - "topic/reims_vgpu"
aliases:
  - "Reims-Go"
  - "Nwflower/Reims-Go"
---

# Reims-Go

**1.8k** stars · **439** stars/天 · 建立 4 天前 · Go · Apache-2.0

```dataviewjs
const me = dv.page("Repos/Nwflower--Reims-Go");
if (me && ((me.verdict && me.verdict !== "") || (me.my_rating || 0) > 0)) {
  const parts = [];
  if (me.my_rating > 0) parts.push("\u2605".repeat(me.my_rating) + "\u2606".repeat(5 - me.my_rating));
  if (me.ring && me.ring !== "assess") parts.push("Ring: **" + me.ring + "**");
  if (me.verdict) parts.push(me.verdict);
  dv.paragraph("> [!success] 你的結論\n> " + parts.join(" / "));
}
```

> [!warning] AI 摘要產生失敗
> 此筆記的中文翻譯和分析未能成功產生。以下為原始資料，你可以手動補充。

`v0.2.12`

`golang` `gpu-acceleration` `macos` `qemu` `reims-vgpu` `virtual-machine` `vulkan` `wails` `whpx` `windows`

> [!summary] 一句話摘要
> Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速的 macOS 虚拟机

## 專案簡介

Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速的 macOS 虚拟机

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> if (me) {
>   const pushed = me.pushed_at ? new Date(me.pushed_at.toString()) : null;
>   const daysSincePush = pushed ? Math.floor((Date.now() - pushed.getTime()) / 86400000) : null;
>   const created = me.created ? new Date(me.created.toString()) : null;
>   const age = created ? Math.floor((Date.now() - created.getTime()) / 86400000) : null;
>   const forkRatio = me.stars > 0 ? ((me.forks || 0) / me.stars * 100).toFixed(1) : 0;
>   const issueRatio = me.stars > 0 ? ((me.open_issues || 0) / me.stars * 100).toFixed(1) : 0;
>   const maint = daysSincePush === null ? "?" : daysSincePush <= 7 ? "Active" : daysSincePush <= 30 ? "Moderate" : "Stale";
>   const busFactor = (me.forks || 0) > 50 ? "Good" : (me.forks || 0) > 10 ? "OK" : "Risk";
>   // v29: README 品質和 Issue 解決率
>   const readmeLen = me.readme_length || 0;
>   const readmeQ = readmeLen > 5000 ? "Excellent" : readmeLen > 2000 ? "Good" : readmeLen > 500 ? "Basic" : readmeLen > 0 ? "Minimal" : "None";
>   const icr = me.issue_close_rate;
>   const icrLabel = icr === undefined || icr < 0 ? "N/A" : icr + "%";
>   const icrEval = icr === undefined || icr < 0 ? "?" : icr >= 80 ? "Excellent" : icr >= 50 ? "Good" : icr >= 20 ? "Fair" : "Poor";
>   const repoKB = me.repo_size_kb || 0;
>   const sizeLabel = repoKB > 102400 ? (repoKB/1024).toFixed(0) + " MB" : repoKB + " KB";
>   dv.table(["指標", "值", "評估"], [
>     ["維護狀態", daysSincePush + " 天前推送", maint],
>     ["專案年齡", age + " 天", age > 180 ? "Established" : age > 30 ? "Growing" : "Brand New"],
>     ["Fork 比率", forkRatio + "%", parseFloat(forkRatio) > 20 ? "High adoption" : parseFloat(forkRatio) > 5 ? "Normal" : "Low"],
>     ["Issue 密度", issueRatio + "%", parseFloat(issueRatio) > 5 ? "High" : "Normal"],
>     ["Issue 解決率", icrLabel, icrEval],
>     ["Bus Factor", (me.bus_factor || 0) + " 人", (me.bus_factor || 0) >= 3 ? "Good" : (me.bus_factor || 0) >= 2 ? "OK" : "Risk"],
>     ["README 品質", readmeLen.toLocaleString() + " 字元", readmeQ],
>     ["Repo 大小", sizeLabel, repoKB > 102400 ? "Large" : repoKB > 10240 ? "Medium" : "Small"],
>     ["發版節奏", me.release_cadence || "unknown", me.release_cadence === "weekly" || me.release_cadence === "monthly" ? "Active" : me.release_cadence === "never" ? "No releases" : "Check"],
>     ["距上次發版", (me.last_release_days || 0) >= 0 ? (me.last_release_days + " 天") : "N/A", (me.last_release_days || -1) < 0 ? "?" : (me.last_release_days || 0) <= 30 ? "Fresh" : (me.last_release_days || 0) <= 90 ? "OK" : "Stale"],
>   ]);
> }
> ```

> [!abstract]- CHAOSS 社群健康度雷達
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> if (me) {
>   const pushed = me.pushed_at ? new Date(me.pushed_at.toString()) : null;
>   const daysSincePush = pushed ? Math.floor((Date.now() - pushed.getTime()) / 86400000) : 999;
>   const dims = [
>     ["維護活躍度", Math.max(0, 5 - Math.floor(daysSincePush / 14))],
>     ["貢獻者多樣性", Math.min(5, Math.floor((me.bus_factor || 0) * 1.5 + (me.contributor_count || 0) / 3))],
>     ["Issue 回應力", (me.issue_close_rate || 0) >= 80 ? 5 : (me.issue_close_rate || 0) >= 50 ? 4 : (me.issue_close_rate || 0) >= 20 ? 2 : 1],
>     ["發版節奏", me.release_cadence === "weekly" ? 5 : me.release_cadence === "monthly" ? 4 : me.release_cadence === "quarterly" ? 3 : me.release_cadence === "irregular" ? 2 : 1],
>     ["社群規模", Math.min(5, Math.floor(Math.log10(Math.max(me.stars || 1, 1)) * 1.2))],
>     ["Fork 活躍度", (me.forks || 0) > 100 ? 5 : (me.forks || 0) > 30 ? 4 : (me.forks || 0) > 10 ? 3 : (me.forks || 0) > 3 ? 2 : 1],
>   ];
>   dv.table(["維度", "分數", "視覺化"], dims.map(([name, score]) => [
>     name, score + "/5", "\u2588".repeat(score) + "\u2591".repeat(5 - score)
>   ]));
>   const avg = (dims.reduce((a, b) => a + b[1], 0) / dims.length).toFixed(1);
>   dv.paragraph("**綜合健康度：" + avg + "/5**");
> }
> ```

## 技術細節

| 欄位 | 值 |
| --- | --- |
| Forks | 160 |
| Open Issues | 33 |
| Issue 解決率 | 49% (32 closed) |
| 最後推送 | 2026-12-02 |
| 建立日期 | 2026-11-28 |
| 官方網站 | [Link](reims.dev) |
| Repo 大小 | 4.6 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/Nwflower/Reims-Go) |
| Topics | `golang` `gpu-acceleration` `macos` `qemu` `reims-vgpu` `virtual-machine` `vulkan` `wails` |

> [!info]- 主要依賴
> `go.mod` 中的核心套件：
> `module` `github.com/Microsoft/go-winio` `github.com/klauspost/compress` `github.com/pelletier/go-toml/v2` `github.com/ulikunitz/xz` `github.com/wailsapp/wails/v2` `golang.org/x/net` `golang.org/x/sys` `git.sr.ht/~jackmordaunt/go-toast/v2` `github.com/bep/debounce` `github.com/gabriel-vasile/mimetype` `github.com/go-ole/go-ole` `github.com/godbus/dbus/v5` `github.com/google/uuid` `github.com/gorilla/websocket`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Go" : 71
>     "TypeScript" : 20
>     "JavaScript" : 4
>     "CSS" : 3
>     "PowerShell" : 1
>     "Shell" : 1
>     "Python" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@Nwflower](https://github.com/Nwflower) | 205 |
> | [@yxc0915](https://github.com/yxc0915) | 62 |
> | [@Dnyo666](https://github.com/Dnyo666) | 18 |
> | [@reiasu2](https://github.com/reiasu2) | 14 |
> | [@bvzrays](https://github.com/bvzrays) | 7 |

**最新版本**：v0.2.12 — Reims-Go v0.2.12 (2026-12-02)

> [!info]- Release Notes
> [中文](#cn-v0.2.12) | [English](#en-v0.2.12)
> 
> ### 下载
> 
> - `reims-go-v0.2.12-windows-amd64.exe`：单文件，免安装。双击打开界面，带子命令即在终端运行（如 `reims-go vm list`）；
> - `reims-go-v0.2.12-windows-amd64.zip`：较小的下载，解压后得到相同的 EXE。
> - `SHA256SUMS.txt` 包含 EXE 和 ZIP 的 SHA256。
> 
> 首次安装与使用说明见官网的 [快速开始](https://reims.dev/docs/quick-start)。
> 
> 当前稳定版运行时为 [Portable Runtime 2df30ff (stable)](https://github.com/reims-go/reims-vgpu/releases/tag/runtime-2df30ff)，已经装过的不用重装。
> 
> <h3 id="cn-v0.2.12">重点更新</h3>
> 
> - 支持将 Windows 文件、图片和文本直接拖入 macOS 虚拟机窗口。修复重复复制或从挂起恢复后，宿主机到虚拟机的剪贴板同步失效问题。可在客体内重新安装 Guest Tools 升级至 `v14`。 [#84](https://github.com/Nwflower/Reims-Go/pull/84)
> - Npcap 桥接支持为每台虚拟机选择有线或无线网卡，并在运行中切换出口。 [#54](https://github.com/Nwflower/Reims-Go/pull/54)
> - 新增虚拟机交互扩展，支持按虚拟机授权截图、鼠标、键盘和文本输入，并提供 MCP 服务。 [#92](https://github.com/Nwflower/Reims-Go/pull/92)
> - 稳定版运行时升级至 `2df30ff`，修复部分 AMD 驱动下的启动黑屏与渲染错误，并在 RX 6500M 和 RTX A5000 上通过冷启动、同版本挂起恢复和正常关机验证。 [运行时公告](https://github.com/reims-go/reims-vgpu/releases/tag/runtime-2df30ff)
> - VirtIO 系统盘使用独立 I/O 线程并传递 TRIM。修复 Windows 用户态 NAT 在大量套接字活跃时丢失 UDP 回包的问题。 [QEMU #1](https://github.com/reims-go/qemu-reims-vgpu/pull/1)
> 
> ### 新增功能
> 
> - 新增默认启用的「虚拟机交互」扩展，统一处理虚拟机截图、鼠标、键盘与文本输入；新增按虚拟机授权的插件控制通道和 MCP 服务。 — [@bvzrays](https://github.com/bvzrays)
> - 「帮助」菜单和「关于」页新增官方网站与使用文档入口，按界面语言打开 [reims.dev](https://reims.dev/) 的中文或英文页面。 — [@Nwflower](https://github.com/Nwflower)
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-02 ~ 2026-12-02）
> **活躍天數** 1 天 · **最新 commit** Merge PR #108: add bidirectional file clipboard sync

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#69](https://github.com/Nwflower/Reims-Go/issues/69) | AMD Radeon 在 macOS Tahoe 启动或登录时黑屏 解决方案 `documentation` `compatibility` | 1 | 4 |
> | [#114](https://github.com/Nwflower/Reims-Go/issues/114) | [Bug]: Ice Lake iGPU (10th Gen Intel Core, 8086:8A56) lacks  `bug` | 0 | 3 |
> | [#111](https://github.com/Nwflower/Reims-Go/issues/111) | [Feature]: Windows 宿主机 USB / iOS 真机透传实测根因与驱动边界（UsbDk 多配置 116 | 0 | 0 |
> | [#107](https://github.com/Nwflower/Reims-Go/issues/107) | 进入界面（已过欢迎界面）一段时间后会重启并弹出报错信息 `compatibility` | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> English · 简体中文
> 
>   
>     
>       
>       
>     
>   
> 
>   A macOS virtual machine for Windows. GPU-accelerated, ready out of the box.
> 
>   
>   
>   
>   
>   
>   
> 
>   
> 
>   Download ·
>   Website ·
>   Docs ·
>   Quick Start ·
>   FAQ ·
>   Changelog ·
>   Community
> 
>   
> 
> Reims-Go is a community-built Windows desktop app for [reims-vgpu](https://github.com/steelbrain/reims-vgpu). Installing the runtime, downloading macOS, creating VMs and using them day to day all happen in one window.
> 
> > [!NOTE]
> > Early development. Testing so far has focused on NVIDIA RTX GPUs and macOS Tahoe 26; please report other setups to the [community](#community).
> 
>   
> 
> ## Features
> 
> ### GPU acceleration
> 
> macOS Metal graphics run on your Windows discrete GPU through Vulkan.
> 
>   
>     
>     
>   
> 
> ### No typing during install
> 
> Installers come straight from Apple, and one click in Recovery starts the install.
> 
>   
>     
>     
>   
> 
> ### Works with Windows
> 
> Clipboard, shared folders, drag-and-drop file transfer and Windows IMEs just work, plus SSH and VS Code Remote-SSH.
> 
>   
>     
>     
>   
> 
> There are also one-click restore points, instant VM clones, a tray mode and a command line; see the [changelog](./CHANGELOG.md) for more.
> 
> ## Quick Start
> 
> Reims-Go requires 64-bit Windows 10 or 11 with virtualization enabled in BIOS, a Vulkan-capable discrete GPU (NVIDIA RTX recommended), at least 16 GB of RAM, and at least 150 GB of free disk space outside the system drive.
> 
> Download the executable from [Releases](https://github.com/Nwflower/Reims-Go/releases/latest) and double-click it.
> 
> 1. Pick a data folder, check your PC, and install the runtime on first launch; if Windows virtualization is off, turn it on in one click and restart Windows.
> 2. Click **+** in the sidebar and choose **Offline installer** as the source.
> 3. Start the VM, click the keyboard icon in Recovery Terminal to start installing, and click **Exit recovery mode** once Setup Assistant appears.
> 4. Click **Install…** on the Guest Tools row of the VM page, then run the displayed command in macOS Terminal.
> 
> Command line
> 
> ```powershell
> reims-go doctor | Out-Host                    # Check your PC
> reims-go runtime fetch | Out-Host             # Install the runtime
> reims-go installer download tahoe | Out-Host  # Download an installer
> reims-go vm create macos-tahoe | Out-Host     # Create a VM
> reims-go vm start macos-tahoe | Out-Host      # Start the VM
> ```
> 
> `| Out-Host` (or `| more` in cmd) makes the terminal wait for the command to finish; `reims-go help` lists every subcommand.
> 
> Build from source
> 
> With Go 1.26+, Node.js 22, pnpm 10 and the [Wails CLI](https://wails.io/docs/gettingstarted/installation) v2.17.1, run `wails build` in the repository root; the binary is written to `build\bin\reims-go.exe`. The runtime is built separately by the [Reims vGPU fork](https://github.com/yxc0915/reims-vgpu).
> 
> ## FAQ
> 
> Is it legal to run macOS on a non-Apple PC?
> 
> The macOS license only permits virtualization on Apple hardware; do not use it beyond personal study and research. Reims-Go distributes no Apple files, and installers are downloaded directly from Apple by your own machine.
> 
> Does it work with AMD GPUs or integrated graphics?
> 
> Not yet verified. If acceleration fails, switch graphics to VMware SVGA in the VM settings to boot without GPU acceleration.
> 
> Windows blocked the exe. What now?
> 
> The exe isn't code-signed yet. Click **More info** → **Run anyway**, or verify it against `SHA256SUMS.txt` from Releases.
> 
> Does it need admin rights or upload my data?
> 
> Admin approval is only needed to turn on WHPX. The app only talks to Apple, GitHub and the plugin market, and collects no usage statistics.
> 
> How do I uninstall it?
> 
> Quit from the tray, then delete the exe and the data folder you chose.
> 
> ## Plugins
> 
> Install themes, language packs, VM templates and more from the app's **Plugins** page, or browse them on the [website](https://reims.dev/en/plugins); if a plugin breaks startup, launch with `reims-go --safe-mode` to skip it. To write plugins, see [`docs/plugin-architecture.md`](./docs/plugin-architecture.md).
> 
> ## Community
> 
> - Join the [Discord server](https://discord.gg/Tj682rW5rS) for English and Chinese discussion, troubleshooting, and hardware reports.
> - Join QQ Group [1136042744](https://qm.qq.com/q/TBmRJlVbSo) for Chinese community chat.
> - Browse the [`reims-go`](https://github.com/reims-go) GitHub organization for the official plugin market.
> 
> Report bugs in [Issues](https://github.com/Nwflower/Reims-Go/issues) with the output of `reims-go doctor`.
> 
> ## License and Acknowledgements
> 
> Reims-Go is licensed under [Apache-2.0](./LICENSE) and provided "as is". Runtime component licenses are listed in [`NOTICE.md`](./NOTICE.md). Thanks to [reims-vgpu](https://github.com/steelbrain/reims-vgpu), [QEMU](https://www.qemu.org/), [OpenCore](https://github.com/acidanthera/OpenCorePkg), and [Wails](https://wails.io/).
> 
> Community link to [LINUX DO](https://linux.do/).
> 
> ## Star History
> 
>   
>     
>     
>     
>   
> 
> Reims-Go is not affiliated with Apple Inc. or the upstream reims-vgpu project. macOS is a registered trademark of Apple Inc.

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/Nwflower/Reims-Go) · [官方網站](reims.dev)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "Nwflower--Reims-Go"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Go" AND file.name != "Nwflower--Reims-Go" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "Nwflower--Reims-Go"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "Nwflower--Reims-Go" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
>     .sort(p => p.stars_per_day || 0, "desc").limit(5);
>   if (better.length > 0) {
>     dv.table(["專案", "Ring", "Stars/天", "安裝", "用途"], better.map(p => [
>       p.file.link, p.ring, p.stars_per_day || 0, p.install_complexity || "?", (p.use_case || "").toString().slice(0, 40)
>     ]));
>   } else { dv.paragraph("_此分類中沒有 Ring 更高的專案（你可能已經在用最好的了）_"); }
> }
> ```

## 同 Owner 專案

> [!note]- 這位開發者的其他收錄專案
> ```dataview
> TABLE stars AS "Stars", category AS "分類", status AS "狀態"
> FROM "Repos"
> WHERE owner = "Nwflower" AND file.name != "Nwflower--Reims-Go"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> const all = dv.pages('"Repos"').where(p => p.status !== "archived").sort(p => p.stars_per_day || 0, "desc");
> const rank = all.array().findIndex(p => p.file.name === me?.file?.name) + 1;
> const catAll = all.where(p => p.category === me?.category);
> const catRank = catAll.array().findIndex(p => p.file.name === me?.file?.name) + 1;
> const totalStarsAll = dv.pages('"Repos"').where(p => p.status !== "archived").sort(p => p.stars || 0, "desc");
> const starsRank = totalStarsAll.array().findIndex(p => p.file.name === me?.file?.name) + 1;
> if (rank > 0) {
>   const pct = Math.round((1 - rank / all.length) * 100);
>   dv.paragraph(`Stars/天排名：**全 vault 第 ${rank}**/${all.length}（前 ${100 - pct}%）· **${me.category} 第 ${catRank}**/${catAll.length}\nStars 總量排名：**第 ${starsRank}**/${totalStarsAll.length}`);
> }
> ```

## Star 趨勢

> [!abstract]- Stars 成長追蹤
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> if (me?.star_history) {
>   const raw = me.star_history.toString();
>   const points = raw.split(",").map(p => { const [d, s] = p.split(":"); return { date: d, stars: parseInt(s) }; }).filter(p => !isNaN(p.stars));
>   if (points.length >= 2) {
>     const max = Math.max(...points.map(p => p.stars));
>     const lines = points.map(p => {
>       const w = Math.round(p.stars / max * 25);
>       return `${p.date} ${"\u2588".repeat(w)}${"\u2591".repeat(25-w)} ${p.stars.toLocaleString()}`;
>     });
>     const first = points[0].stars;
>     const last = points[points.length-1].stars;
>     const growth = first > 0 ? Math.round((last - first) / first * 100) : 0;
>     lines.push(`\n**成長** +${(last-first).toLocaleString()} stars（${growth}%）in ${points.length} snapshots`);
>     // 趨勢方向偵測
>     if (points.length >= 3) {
>       const mid = Math.floor(points.length / 2);
>       const fh = points.slice(0, mid), sh = points.slice(mid);
>       const rateF = fh.length > 1 ? (fh[fh.length-1].stars - fh[0].stars) / Math.max(1, (new Date(fh[fh.length-1].date) - new Date(fh[0].date)) / 86400000) : 0;
>       const rateS = sh.length > 1 ? (sh[sh.length-1].stars - sh[0].stars) / Math.max(1, (new Date(sh[sh.length-1].date) - new Date(sh[0].date)) / 86400000) : 0;
>       const ratio = rateF > 0 ? rateS / rateF : rateS > 0 ? 2 : 1;
>       const dir = ratio > 1.3 ? "Rising（加速中）" : ratio < 0.7 ? "Cooling（降溫中）" : "Stable（穩定）";
>       lines.push(`**趨勢方向** ${dir}（加速比 ${Math.round(ratio * 100) / 100}x）`);
>     }
>     dv.paragraph(lines.join("\n"));
>   } else { dv.paragraph("需要 2+ 次快照才能顯示趨勢"); }
> } else { dv.paragraph("尚無 star_history 資料（下次出現在 trending 時會開始追蹤）"); }
> ```

## 相對成長速度

> [!abstract]- 跟 vault 中同類專案比較
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> if (me) {
>   const all = dv.pages('"Repos"').where(p => p.status !== "archived");
>   const sameCat = all.where(p => p.category === me.category);
>   const avgAll = all.length > 0 ? Math.round(all.map(p => p.stars_per_day || 0).array().reduce((a,b) => a+b, 0) / all.length) : 0;
>   const avgCat = sameCat.length > 0 ? Math.round(sameCat.map(p => p.stars_per_day || 0).array().reduce((a,b) => a+b, 0) / sameCat.length) : 0;
>   const mySpd = me.stars_per_day || 0;
>   const vsAll = avgAll > 0 ? Math.round(mySpd / avgAll * 100) : 0;
>   const vsCat = avgCat > 0 ? Math.round(mySpd / avgCat * 100) : 0;
>   dv.table(["比較對象", "平均 Stars/天", "本專案", "倍數"], [
>     ["全 Vault", avgAll, mySpd, vsAll + "%"],
>     ["同分類 (" + me.category + ")", avgCat, mySpd, vsCat + "%"],
>   ]);
>   if (vsAll >= 300) dv.paragraph("**極速成長** — 成長速度是 vault 平均的 3 倍以上");
>   else if (vsAll >= 150) dv.paragraph("**高速成長** — 成長速度高於 vault 平均");
>   else if (vsAll >= 50) dv.paragraph("**正常速度** — 接近 vault 平均水平");
>   else dv.paragraph("**低速成長** — 低於 vault 平均，可能已過熱度高峰");
> }
> ```

## 決策分數

> [!abstract]- 綜合評估（自動計算）
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> if (me) {
>   let score = 0;
>   let breakdown = [];
>   // 熱度 (0-25)
>   const spd = me.stars_per_day || 0;
>   const heat = Math.min(25, Math.round(spd / 40 * 25));
>   score += heat; breakdown.push(`熱度: ${heat}/25`);
>   // 安裝難度 (0-20)
>   const inst = me.install_complexity === "easy" ? 20 : me.install_complexity === "medium" ? 12 : 5;
>   score += inst; breakdown.push(`易用性: ${inst}/20`);
>   // 成熟度 (0-20)
>   const created = me.created ? new Date(me.created.toString()) : null;
>   const age = created ? Math.floor((Date.now() - created.getTime()) / 86400000) : 0;
>   const mat = age > 365 ? 20 : age > 180 ? 16 : age > 30 ? 10 : 5;
>   score += mat; breakdown.push(`成熟度: ${mat}/20`);
>   // 社群 (0-20)
>   const forks = me.forks || 0;
>   const comm = forks > 200 ? 20 : forks > 50 ? 15 : forks > 10 ? 10 : 5;
>   score += comm; breakdown.push(`社群: ${comm}/20`);
>   // 授權 (0-15)
>   const lic = me.license || "";
>   const friendly = ["MIT","Apache-2.0","BSD-2-Clause","BSD-3-Clause","ISC","Unlicense"].includes(lic);
>   const licScore = friendly ? 15 : lic && lic !== "N/A" ? 8 : 0;
>   score += licScore; breakdown.push(`授權: ${licScore}/15`);
>   const grade = score >= 80 ? "A" : score >= 60 ? "B" : score >= 40 ? "C" : "D";
>   const bar = "\u2588".repeat(Math.round(score/5)) + "\u2591".repeat(20 - Math.round(score/5));
>   dv.paragraph(`## ${grade} (${score}/100)\n${bar}\n\n${breakdown.join(" | ")}`);
> }
> ```

---

## 個人筆記

> [!abstract]- 評估進度
> ```dataviewjs
> const me = dv.page("Repos/Nwflower--Reims-Go");
> if (me) {
>   const steps = [
>     { name: "已讀", done: me.status && me.status !== "to-review" },
>     { name: "已評分", done: (me.my_rating || 0) > 0 },
>     { name: "有結論", done: me.verdict && me.verdict !== "" },
>     { name: "Ring 決策", done: me.ring && me.ring !== "" && me.ring !== "assess" },
>     { name: "試用記錄", done: me.status === "tried" || me.status === "integrated" },
>   ];
>   const done = steps.filter(s => s.done).length;
>   const pct = Math.round((done / steps.length) * 100);
>   const bar = "\u2588".repeat(Math.round(pct / 5)) + "\u2591".repeat(20 - Math.round(pct / 5));
>   dv.paragraph(`${bar} **${done}/${steps.length}** (${pct}%)`);
>   const todo = steps.filter(s => !s.done).map(s => s.name);
>   if (todo.length > 0) dv.paragraph("待完成：" + todo.join(" / "));
> }
> ```

> [!question]+ 快速評估（30 秒填完）
> 
> 相關性:: 未評估
> 印象:: _一句話_
> 行動:: 不需要
> 
> | 維度 | 分數 (1-5) | 說明 |
> | --- | :---: | --- |
> | 信心 | /5 | _我對這工具的了解程度_ |
> | 興趣 | /5 | _想投入時間研究的程度_ |
> | 風險 | /5 | _導入風險，5=極低風險_ |
> 
> _填完後更新 frontmatter：`score_confidence` / `score_interest` / `score_risk`_
> 
> _相關性選項：直接相關 / 間接相關 / 不相關 / 未評估_
> _行動選項：立刻試用 / 加入待辦 / 持續觀察 / 不需要_

### 試用記錄

> [!example]- 試用 #1
> 試用日期 :: 
> 試用版本 :: 
> 測試環境 :: _OS / Node / Python 版本_
> 安裝過程 :: _順利 / 遇到問題（描述）_
> 花費時間 :: _從零到可用_
> 實際效果 :: _達到預期 / 不如預期（原因）_
> 踩到的坑 :: _描述 + 解法_
> 決定 :: _繼續使用 / 暫時擱置 / 放棄（原因）_

> [!question]- 待研究的問題
> _記下看完後還沒有答案的問題，未來回來補充_
> 
> - [ ] 

### 採用判斷

> [!tip]- 什麼時候該用 / 不該用
> **該用的情況**：
> - 
> 
> **不該用的情況**：
> - 

> [!warning]- 替換成本
> 若半年後要換掉，難度多高？資料格式是標準的嗎？
> 
> 侵入性:: _低 / 中 / 高_
> 遷移路徑:: _描述_

### 決策記錄

> [!abstract]- 為什麼評估這個工具？
> **當時的痛點**：_遇到什麼問題才開始找工具？_
> **觸發來源**：_GitHub Trending / HN / 同事推薦 / 其他_
> **當時的約束**：_時間 / 團隊 / 語言 / 部署環境_

> [!note]- 最終決策
> decision:: _選了什麼（或為何還在觀望）_
> why:: _當時的理由（越具體越好）_
> outcome:: _後來實際發生了什麼_

### 探索日誌

_按時間記錄，每次接觸時追加一段（最新在上）_

> **2026-12-02** — 首次收錄
> _第一印象：_

**狀態追蹤**：`to-review` → `reading` → `tried` → `integrated` / `archived`
**Tech Radar**：`assess` → `trial` → `adopt` / `hold`

> [!info]- 評估完成後
> 更新 frontmatter：
> - `ring`: adopt / trial / assess / hold
> - `ring_history`: 追加新狀態（格式：`assess@2026-03-10, trial@2026-03-15`）
> - `verdict`: 一句話結論
> - `my_rating`: 1-5 分
> - `status`: reading / tried / integrated / archived

## 出現記錄

- [[2026-12-05|2026-12-05]] — 再次上榜，2.4k stars
- [[2026-12-04|2026-12-04]] — 再次上榜，2.0k stars
- [[2026-12-02|2026-12-02]] — 首次收錄，1.8k stars
