---
repo: tiann/iDroid
url: https://github.com/tiann/iDroid
owner: tiann
owner_type: User
language: C++
license: GPL-3.0
description: "Open an app. You're in iOS."
homepage: "https://idroid.run/"
stars: 14411
stars_per_day: 2402
forks: 1598
open_issues: 362
created: 2026-12-09
pushed_at: 2026-12-16
first_seen: 2026-12-10
week: "2026-W50"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.3"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-10
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 7
next_review: "2026-12-19"
contributor_count: 5
engagement: "medium"
issue_close_rate: 54
repo_size_kb: 759
readme_length: 8036
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-10"
star_history: "2026-12-10:3890,2026-12-11:7310,2026-12-12:9543,2026-12-13:11005,2026-12-14:12632,2026-12-15:13869,2026-12-16:14411"
tags:
  - github
  - "category/other"
  - "lang/c++"
  - "topic/android"
  - "topic/ios"
  - "topic/virtual_machine"
aliases:
  - "iDroid"
  - "tiann/iDroid"
---

# iDroid

**3.9k** stars · **3.9k** stars/天 · 建立 1 天前 · C++ · GPL-3.0

```dataviewjs
const me = dv.page("Repos/tiann--iDroid");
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

`v0.3`

`android` `ios` `virtual-machine`

> [!summary] 一句話摘要
> Open an app. You're in iOS.

## 專案簡介

Open an app. You're in iOS.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/tiann--iDroid");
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
> const me = dv.page("Repos/tiann--iDroid");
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
| Forks | 506 |
| Open Issues | 44 |
| Issue 解決率 | 54% (51 closed) |
| 最後推送 | 2026-12-10 |
| 建立日期 | 2026-12-09 |
| 官方網站 | [Link](https://idroid.run/) |
| Repo 大小 | 759 KB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/tiann/iDroid) |
| Topics | `android` `ios` `virtual-machine` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "C++" : 51
>     "C" : 11
>     "Java" : 11
>     "Go" : 8
>     "Shell" : 4
>     "Objective-C" : 4
>     "JavaScript" : 3
>     "HTML" : 3
>     "Python" : 2
>     "CSS" : 2
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@tiann](https://github.com/tiann) | 114 |
> | [@everettjf](https://github.com/everettjf) | 7 |
> | [@fengnanrui](https://github.com/fengnanrui) | 3 |
> | [@iso2kx](https://github.com/iso2kx) | 2 |
> | [@zmxnpquryet-gif](https://github.com/zmxnpquryet-gif) | 2 |

**最新版本**：v0.3 — iDroid 0.3 (2026-12-10)

> [!info]- Release Notes
> > [!NOTE]
> > **v0.3 installs over v0.2**: the iOS system and its firmware are kept. If you still have v0.1, uninstall it first (see v0.2's notes).
> 
> ### New
> 
> - **Internet access** (#96): iOS apps and daemons use the Android device's network connection, with DNS. Services iOS listens for stay on the loopback interface, so they are not put on your network.
> - **Safari loads and draws pages** on Adreno GPUs (#97, #128, #113).
> - **More processors**: ones without PAuth (`paca`/`pacg`), RCpc or JSCVT now run iOS, such as the Pixel 6's Tensor G1 and the Dimensity 9500 (#68, #98, #20). Without PAuth, Linux 5.10 is enough. A Pixel 6 (drawing on the CPU) takes about 95 seconds for its first boot to the Home Screen and about 21 seconds for later ones. LSE atomics are still required.
> - **Install from an IPSW file on the phone** (#58, #69): the first-run guide can take a local IPSW instead of downloading it, and then needs about 39 GB free rather than 50 GB.
> - **Settings**: long-press iDroid's icon → Settings to check for a new version, share the logs as a ZIP file for a bug report, and read the licenses. The app also checks for a new release when it starts.
> 
> ### Fixed
> 
> - **Black screen for good after changing the language** (#63): SpringBoard was not started again after iOS ended it.
> - **Swiping up from the bottom edge did not go Home** (#19).
> - **Coloured speckle** on widget corners and App Library folders on Adreno GPUs.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-10 ~ 2026-12-10）
> **活躍天數** 1 天 · **最新 commit** fix(fwprep): dispatch LZVN segments correctly (#32)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#87](https://github.com/tiann/iDroid/issues/87) | Edge swipe gestures never reach iOS, and Settings → General  `bug` | 3 | 2 |
> | [#28](https://github.com/tiann/iDroid/issues/28) | Mali GPU support | 2 | 7 |
> | [#108](https://github.com/tiann/iDroid/issues/108) | Adreno 735 (POCO F6): GPU refused due to missing VK_EXT_cali `bug` | 1 | 3 |
> | [#95](https://github.com/tiann/iDroid/issues/95) | The render is not displayed correctly. `bug` `needs-logs` | 1 | 1 |

## README 摘錄

> [!info]- 展開查看原文 README
> iDroid
> 
>   Run unmodified iOS natively on Android, inside an ordinary app.
>   No flashing. No root. No CPU emulation.
> 
>   Website ·
>   Download APK ·
>   Demo Video ·
>   Known Issues ·
>   Discussions
> 
> ---
> 
> iDroid runs an unmodified iOS system on Android — up to the Home Screen and apps — natively
> on your phone's arm64 CPU, inside an ordinary app, without root or flashing. There is no CPU
> emulation and no hypervisor: a small program, `ikernel`, stands in for Apple's XNU kernel.
> 
> > **Work in progress.** Expect rough edges and missing features. iDroid contains no Apple
> > software: the app downloads the firmware directly from Apple's servers onto your device.
> 
> ## Demo
> 
>   
>     
>   
> 
>   Watch on YouTube Shorts: iOS 27.2 running on Android in an ordinary app
>   · Interactive preview at idroid.run
> 
> ## What it can do
> 
> - **Ordinary app, no flashing or root.** Your Android system and data stay untouched.
>   Switching away keeps iOS running in the background; force-stopping or uninstalling the app
>   shuts it down cleanly.
> - **Native speed.** iOS code runs directly on your phone's CPU with no instruction
>   translation. After initial setup, iOS boots to the Home Screen in under a minute.
> - **Hardware-accelerated graphics (up to 120 FPS).** On supported GPUs, Metal runs on your
>   phone's GPU via Vulkan at up to your screen's refresh rate; otherwise iOS falls back to
>   CPU rendering.
> - **Full-screen touch, gestures, keys, and sound.** Displays edge-to-edge around camera
>   cutouts, supports iOS edge swipes (Home, Control Center) and Android volume keys, and
>   plays iOS audio through your speaker.
> - **Internet access.** iOS apps share your Android device's outbound network connection,
>   while internal listening services stay confined to loopback.
> - **Install `.ipa` apps.** Share an `.ipa` file to iDroid or open it with *"Install in
>   iOS"* to install unencrypted builds onto the Home Screen. (App Store downloads are
>   encrypted and will not run.)
> 
> ## How it works
> 
> Android phones and iPhones share the arm64 architecture, so iDroid replaces only the kernel:
> 
> - **`ikernel` plays XNU.** Every system call iOS makes is intercepted via `seccomp` and
>   answered by `ikernel` (BSD calls, Mach IPC, IOKit, and more).
> - **Real processes.** Each iOS process runs as a Linux process inside the app's sandbox,
>   sharing kernel state through shared memory.
> - **Metal on your GPU.** On supported GPUs, Metal is translated to Vulkan through
>   [reims-vgpu](https://github.com/steelbrain/reims-vgpu) and `metal2vulkan`, with CPU
>   rendering as fallback.
> - **Hardware described, not emulated.** The display, touch, volume keys, and speaker are
>   exposed directly to iOS as its own devices.
> 
> For technical details, see [docs/architecture.md](docs/architecture.md) and
> [gpu/README.md](gpu/README.md).
> 
> ## Requirements
> 
> The in-app setup guide checks your device automatically. See
> [KNOWN-ISSUES.md](KNOWN-ISSUES.md) for current device and GPU compatibility.
> 
> | Requirement | Details |
> | --- | --- |
> | **Processor** | arm64 with LSE atomics |
> | **Kernel** | Linux 5.13 or later (5.10 on some devices) |
> | **Memory** | 8 GB RAM |
> | **Free storage** | 50 GB free (less when using a local IPSW file) |
> | **GPU** | Optional — Vulkan hardware rendering on supported GPUs (Qualcomm Adreno); falls back to CPU rendering otherwise |
> | **Firmware** | iOS 27.2.1 for iPhone 14, downloaded from Apple's servers during setup (Apple's software, under Apple's license; complying with that license is up to you) |
> 
> ## Getting started
> 
> 1. Download the latest `iDroid-*.apk` from
>    [Releases](https://github.com/tiann/iDroid/releases/latest), install it, and open it.
> 2. Follow the first-run setup guide:
>    - **Check device:** checks processor, kernel, memory, storage, and GPU.
>    - **Allow processes:** lifts Android's child-process ("phantom process") limit
>      (Developer options on Android 13+, ADB on Android 12) and allows background running.
>    - **Get firmware:** downloads the required firmware (~11 GB, resumable) from Apple's
>      servers, or lets you pick a local IPSW file already on your phone.
>    - **Prepare:** unpacks and prepares the firmware on the phone (about two minutes).
> 3. **Boot iOS.** The first boot takes a few minutes at the Apple logo, like setting up a
>    newly restored iPhone. Later boots take under a minute and go straight to the Home Screen
>    (there is no lock screen, and the side button does not lock).
> 
> ### Troubleshooting & bug reports
> 
> Read [KNOWN-ISSUES.md](KNOWN-ISSUES.md) before opening an issue. To share logs for a bug
> report, long-press iDroid's icon → **Settings** → **Share logs** right after the problem
> (before reopening the app, as each boot overwrites the log) and attach the ZIP to a
> [bug report](https://github.com/tiann/iDroid/issues/new/choose).
> 
> ## Documentation
> 
> Want to build iDroid from source, inspect how it works, or contribute?
> 
> | Document | Contents |
> | --- | --- |
> | [docs/building.md](docs/building.md) | Building from source, deploying from a computer, and host-side firmware setup |
> | [docs/development.md](docs/development.md) | Running tests, `ikernel` options, remote panel/audio tools, and debugging |
> | [docs/architecture.md](docs/architecture.md) | System internals, Android app details, host links, and repository layout |
> | [gpu/README.md](gpu/README.md) | Hardware rendering, GPU build, tests, and frame-rate benchmarks |
> | [docs/gpu/README.md](docs/gpu/README.md) | GPU engineering notes and driver workarounds |
> | [KNOWN-ISSUES.md](KNOWN-ISSUES.md) | Known issues, device requirements, and GPU support status |
> | [CONTRIBUTING.md](CONTRIBUTING.md) | Licensing rules, DCO sign-off, and clean-room policy |
> 
> ## Legal
> 
> iDroid is an independent project, not affiliated with or endorsed by Apple or Google.
> iOS and iPhone are trademarks of Apple Inc.; Android is a trademark of Google LLC.
> 
> This repository contains no firmware and no code of Apple's. `kernel/gen/` holds names of
> system calls and MIG routines taken from the tables in Apple's open-source XNU;
> `gpu/bundle/compat/` declares a few calls and records as those sources give them, and names
> one class of the firmware's IOGPU framework, for the link.
> 
> The Android robot in the app's icon and boot picture is reproduced or modified from work
> created and shared by Google and used according to terms described in the
> [Creative Commons 3.0 Attribution License](https://creativecommons.org/licenses/by/3.0/).
> The apple is the project's own drawing.
> 
> ## License
> 
> Copyright (C) 2026 the iDroid authors (each commit's author, in the git history).
> 
> iDroid is free software: you can redistribute it and/or modify it under the terms of the
> GNU General Public License as published by the Free Software Foundation, either version 3
> of the License, or (at your option) any later version ([LICENSE](LICENSE)). It is
> distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the
> implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. Each source file
> names its license on its first line (`SPDX-License-Identifier`).
> 
> As section 7(e) of the GPL allows, the license grants no rights under trademark law to the
> name "iDroid" or to the project's picture: a changed version takes a name and an icon of its
> own ([TRADEMARKS.md](TRADEMARKS.md)).
> 
> Other people's work in the repository and in the app stays under its own license:
> 
> - `gpu/patches/` holds changes to `reims-vgpu` and `metal2vulkan`, which are their authors'
>   under the GNU GPL (version 2 or later) or LGPL (version 3 or later); the patches, and
>   `gpu/bundle/compat/` that the bundle's build uses, carry those licenses
>   (`GPL-2.0-or-later OR LGPL-3.0-or-later`). The app carries the two built from their
>   sources at the commits `scripts/gpu-sources.sh` pins, with these patches.
> - `tools/fwprep/aea/` is blacktop's, under the MIT license
>   ([its LICENSE](tools/fwprep/aea/LICENSE)).
> 
> Contributions are under the license of the files they change, signed off under the
> Developer Certificate of Origin:

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]]

[GitHub](https://github.com/tiann/iDroid) · [官方網站](https://idroid.run/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "tiann--iDroid"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "C++" AND file.name != "tiann--iDroid" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "tiann--iDroid"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/tiann--iDroid");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "tiann--iDroid" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "tiann" AND file.name != "tiann--iDroid"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/tiann--iDroid");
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
> const me = dv.page("Repos/tiann--iDroid");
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
> const me = dv.page("Repos/tiann--iDroid");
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
> const me = dv.page("Repos/tiann--iDroid");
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
> const me = dv.page("Repos/tiann--iDroid");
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

> **2026-12-10** — 首次收錄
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

- [[2026-12-16|2026-12-16]] — 再次上榜，14.4k stars
- [[2026-12-15|2026-12-15]] — 再次上榜，13.9k stars
- [[2026-12-14|2026-12-14]] — 再次上榜，12.6k stars
- [[2026-12-13|2026-12-13]] — 再次上榜，11.0k stars
- [[2026-12-12|2026-12-12]] — 再次上榜，9.5k stars
- [[2026-12-11|2026-12-11]] — 再次上榜，7.3k stars
- [[2026-12-10|2026-12-10]] — 首次收錄，3.9k stars
