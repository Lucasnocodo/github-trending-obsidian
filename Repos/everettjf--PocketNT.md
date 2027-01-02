---
repo: everettjf/PocketNT
url: https://github.com/everettjf/PocketNT
owner: everettjf
owner_type: User
language: C++
license: GPL-3.0
description: "Run Windows programs on Android without a virtual machine: ARM64 natively, x64 and 32-bit x86 with Windows' own translator. A user-mode NT kernel."
homepage: "https://pocketnt.com"
stars: 5492
stars_per_day: 785
forks: 414
open_issues: 277
created: 2026-12-26
pushed_at: 2027-01-02
first_seen: 2026-12-29
week: "2026-W53"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.2.10"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-29
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 5
next_review: "2027-01-05"
contributor_count: 5
engagement: "low"
issue_close_rate: 47
repo_size_kb: 4527
readme_length: 9759
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-29"
star_history: "2026-12-29:1873,2026-12-30:2703,2026-12-31:3634,2027-01-01:4636,2027-01-02:5492"
tags:
  - github
  - "category/other"
  - "lang/c++"
  - "topic/android"
  - "topic/arm64"
  - "topic/compatibility_layer"
  - "topic/direct3d"
  - "topic/emulation"
aliases:
  - "PocketNT"
  - "everettjf/PocketNT"
---

# PocketNT

**1.9k** stars · **624** stars/天 · 建立 3 天前 · C++ · GPL-3.0

```dataviewjs
const me = dv.page("Repos/everettjf--PocketNT");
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

`v0.2.10`

`android` `arm64` `compatibility-layer` `direct3d` `emulation` `kernel` `nt-kernel` `vulkan` `windows` `windows-11` `windows-on-arm` `x64` `x86`

> [!summary] 一句話摘要
> Run Windows programs on Android without a virtual machine: ARM64 natively, x64 and 32-bit x86 with Windows' own translator. A user-mode NT kernel.

## 專案簡介

Run Windows programs on Android without a virtual machine: ARM64 natively, x64 and 32-bit x86 with Windows' own translator. A user-mode NT kernel.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/everettjf--PocketNT");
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
> const me = dv.page("Repos/everettjf--PocketNT");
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
| Forks | 133 |
| Open Issues | 171 |
| Issue 解決率 | 47% (154 closed) |
| 最後推送 | 2026-12-29 |
| 建立日期 | 2026-12-26 |
| 官方網站 | [Link](https://pocketnt.com) |
| Repo 大小 | 4.4 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/everettjf/PocketNT) |
| Topics | `android` `arm64` `compatibility-layer` `direct3d` `emulation` `kernel` `nt-kernel` `vulkan` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "C++" : 85
>     "Java" : 11
>     "Python" : 1
>     "Shell" : 1
>     "TypeScript" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@everettjf](https://github.com/everettjf) | 390 |
> | [@BaranBey1331](https://github.com/BaranBey1331) | 69 |
> | [@Alihkhawaher](https://github.com/Alihkhawaher) | 54 |
> | [@claude](https://github.com/claude) | 30 |
> | [@juliogiraldo](https://github.com/juliogiraldo) | 19 |

**最新版本**：v0.2.10 — PocketNT 0.2.10 (2026-12-29)

> [!info]- Release Notes
> Fixes for what 0.2.9 left over, before the work on games.
> 
> - **About PocketNT**, at the end of the menu's *More* and in *Help and feedback*: which version this is, the website, the source code and the license.
> - **A new version stays in the menu** until you have it, also after *Later* or *Skip this version*, where it was not seen any more. *More* → *Check for a new version* looks at once.
> - **A wish for a star on GitHub**, in the menu once the desktop has started three times. Closed, it is one line at the end of *More*, and it is gone for good once you have given one.
> - **Better reports.** *Report a problem* asks in a few words what goes wrong, for the title on GitHub, and fills in the language of Windows too, beside the version and the phone.
> - **Phones with a Linux older than 4.7**, as the Moto G5S Plus ([#287](https://github.com/everettjf/PocketNT/issues/287)): Windows stopped with "sigaltstack: Invalid argument" now that 0.2.9 brought it past "Illegal instruction". Here, the tests of windows pass with that part of Linux taken away. We have no such phone, so please tell us how far it gets.
> - **Older programs written with Delphi**, and others that build their own controls from Windows' with text that is not Unicode, showed garbled text or crashed. **Dev-C++** opens now ([#396](https://github.com/everettjf/PocketNT/issues/396)).
> - **Programs that use DDE** crashed at their start, also Dev-C++.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-29 ~ 2026-12-29）
> **活躍天數** 1 天 · **最新 commit** PocketNT 0.2.10

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#416](https://github.com/everettjf/PocketNT/issues/416) | DeepSeek Harness no longer opens on 0.2.9: process appears i | 1 | 1 |
> | [#132](https://github.com/everettjf/PocketNT/issues/132) | Games and emulators: what people ask for, and what is missin `enhancement` `game` | 1 | 0 |
> | [#446](https://github.com/everettjf/PocketNT/issues/446) | Mount WebDAV as a Windows drive without root or folder sync `enhancement` | 0 | 1 |
> | [#445](https://github.com/everettjf/PocketNT/issues/445) | The app is still not working and stuck on login. `enhancement` | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # PocketNT
> 
> **Run Windows programs on Android: ARM64 natively, x64 and 32-bit x86 with Windows' own translator.**
> 
> PocketNT is a user-mode NT kernel. It loads unmodified Windows programs and Microsoft's own DLLs
> into ordinary Android processes, where ARM64 code runs directly on the phone's CPU, and it answers the
> system calls they make. There is no virtual machine. Programs for Intel and AMD (x64 and 32-bit x86) run too: Windows 11 for Arm brings
> a translator for them, Prism, and PocketNT runs it.
> 
> [](https://youtu.be/5ws9RY33JBY)
> 
> **New in 0.2.10**: Visual Studio 2026 with C++ and MFC, Discord up to its sign-in, installers that hung, and letters that were missing. 0.2.9 brought a quick Start, less memory, portrait or landscape, single keys on the screen for games, and the GPU on more phones. 0.2.8 made the download of Windows go on over a bad connection, and 0.2.7 brought a clearer menu, programs that follow a dark Android, and help when Android ends Windows. The video above shows x64 programs, new in 0.2.0 (1:40). The first video shows the way
> [from the download of Windows to its desktop](https://youtu.be/SWrLO1bKi5s) (1:49):
> 
> [](https://youtu.be/SWrLO1bKi5s)
> 
> | Start | Window switcher |
> | --- | --- |
> |  |  |
> 
> | LibreOffice Calc, x64 | Audacity 4, x64 |
> | --- | --- |
> |  |  |
> 
> [Website](https://pocketnt.com) · [Software that runs](https://pocketnt.com/software) · [Discord](https://discord.gg/GJquA7AbEs) · [Telegram](https://t.me/pocketnt) · [Report a problem](https://github.com/everettjf/PocketNT/issues)
> 
> These pictures are from the app on a Pixel 10 Pro, with an English Windows.
> 
> 
> ## Install
> 
> You need an arm64 phone or tablet with Android 10 or later, about 14 GB of free space, and a license for Windows 11. No computer, no root.
> 
> 1. Download the APK from the [releases](https://github.com/everettjf/PocketNT/releases) and open it on the phone. [If Google Play Protect warns](docs/use.md#when-google-play-protect-warns).
> 2. Choose the language of Windows, one of 19, and accept Microsoft's terms.
> 3. Tap *Download and install*. The app contains no Windows files; it downloads Windows from Microsoft's server, 6.4 GB, checks it and installs it.
> 
> [Install](docs/install.md) has the details, and what to do if it does not work.
> 
> 
> ## Status
> 
> PocketNT is young: 0.1.0 was its first public version, and many programs will not start yet.
> 
> It has been tested on one device, a Pixel 10 Pro, with Windows 11 Pro 26H2 (build 26300.10251),
> in English, Chinese, Japanese, German and Arabic. We have no other phones to try it on, so this is where
> [your report](https://github.com/everettjf/PocketNT/issues) helps most.
> 
> | Area | Works today |
> | --- | --- |
> | Phone | Setup on the phone alone, with the download of Windows, in 19 languages; the app in 25, touch, programs as Android windows, the phone's files as a drive |
> | Desktop | Icons, wallpaper, Recycle Bin, drag and drop, and a clipboard shared with Android |
> | Shell | PocketNT's own Start menu with search, taskbar, window switcher, notification area and notifications |
> | Folders | Explorer's windows: browse, copy, move, rename, delete, undo, properties, Control Panel |
> | Programs | Microsoft Edge, Firefox, Visual Studio Code, LibreOffice, Paint.NET, VLC, 7-Zip, Notepad++, Git, Node.js, Python and [more](docs/programs.md); Windows' own Notepad, Registry Editor and Task Manager |
> | x64 programs | Through Prism, with Direct3D 11 on the GPU and sound: LibreOffice, Audacity, Obsidian, qBittorrent, RetroArch, ScummVM, Chocolate Doom, MPC-HC, Notepad++, Node.js, Python and [more](docs/programs.md#for-x64) |
> | 32-bit programs (x86) | Through Prism too, with the 32-bit part of Windows: Firefox, 7-Zip, Notepad++, WinMerge, VLC, SumatraPDF and [more](docs/programs.md#for-x86-32-bit), and the many installers that are 32-bit programs |
> | Frameworks | .NET 10 and .NET Framework 4.8, with WinForms and WPF; PowerShell 5 and 7; Electron; web pages in programs (WebView2); management consoles such as Services and Event Viewer |
> | Installers | Windows Installer packages (MSI), with their entries in Start and in the list of programs |
> | Command line | `cmd.exe` and many of the System32 console tools, in a console window or over adb |
> | System | A user account that logs on, services, `lsass`, local RPC and COM, the phone's time zone |
> | Network | Sockets, DNS, HTTPS and `ping` |
> | Graphics | Direct3D 11 on the phone's GPU through Vulkan; Direct2D, DirectWrite and DirectComposition; Direct3D 9 and 12 on the processor |
> | Sound | Programs play and record through Android's audio |
> 
> PocketNT runs ARM64 programs, since 0.2.0 also x64 ones, and since 0.2.5 32-bit ones (x86), with them the installers of many
> 64-bit programs. Where a program has an ARM64 version, take that: it starts faster. [Programs that work](docs/programs.md) says more.
> 
> Not supported yet: Store and other packaged apps (the Windows 11 Start menu, taskbar and Settings are
> such apps), printing, AAC sound, and Windows' own firewall and task scheduler. The
> [roadmap](docs/roadmap.md) says what comes next and lists the known limits.
> 
> **On security.** Programs run with the rights of the Android app that hosts them, and nothing more.
> Inside, PocketNT does not enforce Windows' own boundaries: file permissions, restricted tokens and app
> containers are kept but not checked. A browser's sandbox starts, but protects less than it does on
> Windows. Do not use PocketNT to open what you do not trust.
> 
> 
> ## Use
> 
> A tap is a click, a long press a right click. One finger scrolls, two zoom. *Mouse* in the bar turns touches into a
> trackpad for a pointer drawn on the desktop, with a dock for its buttons and wheel. The keyboard appears when you tap
> where text goes. The button with three lines in the taskbar opens a menu with everything else: a window of its own for a program, the
> phone's storage as a drive, a report to copy when something fails.
> 
> [Use](docs/use.md) goes through it, with files, displays, keyboards, and what the app asks of the network.
> 
> 
> ## How it works
> 
> - **Loading.** PocketNT maps `ntdll.dll` and the program, sets up what Windows would, and lets
>   Microsoft's own loader do the rest.
> - **x64 programs.** Windows' DLLs have a second view for them, still ARM64 code, and only the program's own code goes through
>   Prism. PocketNT does for Prism what Windows' kernel does.
> - **System calls.** Each `svc` instruction in Windows code raises a signal, and PocketNT serves the
>   call. It reads the call numbers from the DLLs at start, so it is not tied to one Windows build.
> - **Processes.** Every Windows process is an Android process. Windows, registry changes and shared
>   kernel objects live in memory that all of them map.
> - **Memory.** The DLLs that programs have in common are in the phone's memory once.
> - **Shell.** The desktop's icons and folder windows are Microsoft's code. Start, the taskbar and
>   notifications are a small program of PocketNT's own.
> - **Graphics.** Microsoft's Direct3D runtime loads PocketNT's display driver, which draws with the
>   phone's Vulkan driver. Without a GPU, Microsoft's software renderer (WARP) takes over.
> 
> [docs/architecture.md](docs/architecture.md) goes through each part.
> 
> 
> ## Documentation
> 
> Also on [pocketnt.com](https://pocketnt.com/docs/install), with a [blog](https://pocketnt.com/blog).
> 
> - [Install](docs/install.md) and [use](docs/use.md)
> - [Programs that work](docs/programs.md): what was tried, where to get it, how to install it; also as [a list to search](https://pocketnt.com/software)
> - [The Windows image](docs/windows-image.md): where to get it, which files work
> - [Architecture](docs/architecture.md): how each part works
> - [Hardware reporting](docs/hardware.md): what Windows programs are told about the phone's CPU, GPU and memory
> - [Development](docs/development.md): build, run from a shell, debug, test
> - [Roadmap](docs/roadmap.md): what is done, what comes next, known limits
> - [Changelog](CHANGELOG.md)
> - [Contributing](CONTRIBUTING.md) and [security](SECURITY.md

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/everettjf/PocketNT) · [官方網站](https://pocketnt.com)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "everettjf--PocketNT"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "C++" AND file.name != "everettjf--PocketNT" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "everettjf--PocketNT"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/everettjf--PocketNT");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "everettjf--PocketNT" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "everettjf" AND file.name != "everettjf--PocketNT"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/everettjf--PocketNT");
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
> const me = dv.page("Repos/everettjf--PocketNT");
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
> const me = dv.page("Repos/everettjf--PocketNT");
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
> const me = dv.page("Repos/everettjf--PocketNT");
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
> const me = dv.page("Repos/everettjf--PocketNT");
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

> **2026-12-29** — 首次收錄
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

- [[2027-01-02|2027-01-02]] — 再次上榜，5.5k stars
- [[2027-01-01|2027-01-01]] — 再次上榜，4.6k stars
- [[2026-12-31|2026-12-31]] — 再次上榜，3.6k stars
- [[2026-12-30|2026-12-30]] — 再次上榜，2.7k stars
- [[2026-12-29|2026-12-29]] — 首次收錄，1.9k stars
