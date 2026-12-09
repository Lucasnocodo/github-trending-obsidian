---
repo: mxhm11cr/WSM
url: https://github.com/mxhm11cr/WSM
owner: mxhm11cr
owner_type: User
language: C++
license: N/A
description: "Run macOS applications on your Windows desktop, with a background runtime and integrated app windows."
homepage: ""
stars: 6228
stars_per_day: 890
forks: 405
open_issues: 65
created: 2026-12-02
pushed_at: 2026-12-06
first_seen: 2026-12-04
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.2.3"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-04
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 6
next_review: "2026-12-12"
contributor_count: 2
engagement: "low"
issue_close_rate: 74
repo_size_kb: 25181
readme_length: 5858
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-04"
star_history: "2026-12-04:2231,2026-12-05:3412,2026-12-06:3914,2026-12-07:4689,2026-12-08:5450,2026-12-09:6228"
tags:
  - github
  - "category/other"
  - "lang/c++"
aliases:
  - "WSM"
  - "mxhm11cr/WSM"
---

# WSM

**2.2k** stars · **2.2k** stars/天 · 建立 1 天前 · C++ · 未標註授權

```dataviewjs
const me = dv.page("Repos/mxhm11cr--WSM");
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

`v0.2.3`

> [!summary] 一句話摘要
> Run macOS applications on your Windows desktop, with a background runtime and integrated app windows.

## 專案簡介

Run macOS applications on your Windows desktop, with a background runtime and integrated app windows.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/mxhm11cr--WSM");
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
> const me = dv.page("Repos/mxhm11cr--WSM");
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
| Forks | 144 |
| Open Issues | 17 |
| Issue 解決率 | 74% (48 closed) |
| 最後推送 | 2026-12-03 |
| 建立日期 | 2026-12-02 |
| Repo 大小 | 24.6 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/mxhm11cr/WSM) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "C++" : 85
>     "JavaScript" : 4
>     "Shell" : 4
>     "CSS" : 3
>     "Objective-C" : 1
>     "PowerShell" : 1
>     "HTML" : 1
>     "Inno Setup" : 1
>     "CMake" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@mxhm11cr](https://github.com/mxhm11cr) | 11 |
> | [@ElectroUndead](https://github.com/ElectroUndead) | 1 |

**最新版本**：v0.2.3 — WSM 0.2.3 (2026-12-03)

> [!info]- Release Notes
> WSM 0.2.3 focuses on getting installation all the way to a working app library. After a full day of community testing, the reported setup blockers at **42%, 46%, 58%, 92% and 96%** have been addressed, with complete installations and working Mac app windows confirmed by testers.
> 
> ## Installation and recovery
> 
> - **42% / Recovery control:** more reliable keyboard and mouse input, cleared stale Terminal prompts, and recovery of installation checkpoints from earlier WSM builds. Retrying an already-started installation no longer unnecessarily sends it back through Recovery.
> - **46% / Disk preparation:** verify the mounted, writable installation volume using structured disk information and reuse an already prepared disk safely.
> - **50–58% / Installer preparation:** transfer setup scripts in short, verified chunks without depending on missing Recovery utilities. Failed package extraction or copying is no longer mistaken for success; incomplete installer files are detected and repaired before installation continues.
> - **58–92% / Installation and first boot:** preserve installation progress across retries, improve screen detection and display wake-up, and show the current phase and elapsed time while macOS installs and restarts.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-02 ~ 2026-12-03）
> **活躍天數** 2 天 · **最新 commit** Release WSM 0.2.3 setup reliability and fullscreen improvements

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#17](https://github.com/mxhm11cr/WSM/issues/17) | [FEATURE] Run Xcode to compile iOS or Mac apps from windows | 8 | 3 |
> | [#67](https://github.com/mxhm11cr/WSM/issues/67) | Bug: macOS Runtime Installation Gets Stuck at 92% | 2 | 2 |
> | [#46](https://github.com/mxhm11cr/WSM/issues/46) | Feat "Add winget installation" | 1 | 0 |
> | [#28](https://github.com/mxhm11cr/WSM/issues/28) | Discord sever | 1 | 2 |

## README 摘錄

> [!info]- 展開查看原文 README
> WSM
> Windows Subsystem for macOSLike WSL — but for macOS apps.
>   
> 
> WSM brings macOS applications to your Windows desktop. Inspired by the convenience of WSL, it manages a virtualized macOS runtime in the background and presents supported apps in their own windows alongside your Windows applications.
> 
> After setup, add an app through the WSM library or open a supported Mac installer from File Explorer. WSM integrates app windows with the Windows taskbar, offers Start menu and desktop shortcuts, and provides shared clipboard and Windows drive access. The runtime can pause when idle and resume when needed.
> 
> > **Compatibility:** Application support and functionality vary; some integrations are still being improved.
> 
> [Download](https://github.com/mxhm11cr/WSM/releases/latest) · [Getting started](#getting-started) · [Features](#features) · [Screenshots](#screenshots) · [Performance](#performance) · [How it works](#how-it-works) · [FAQ](#faq)
> 
> ## See it running
> 
> ### Safari on Windows
> 
> https://github.com/user-attachments/assets/e5e10dcc-f928-4ec8-910c-68377bc18349
> 
> [Watch the full Safari video](assets/videos/safari.mp4)
> 
> ### WSM App Library
> 
> https://github.com/user-attachments/assets/dc418428-faef-4d71-acfd-998a7267f0c0
> 
> [Watch the full library video](assets/videos/library.mp4)
> 
> ## Features
> 
> - **Individual app windows** — macOS applications appear alongside Windows applications, with their own taskbar icons.
> - **Fullscreen apps** — use the green window button, F11 or Alt+Enter; press Esc to return to the previous window size.
> - **App library and installation** — manage apps from WSM or open supported `.dmg`, `.pkg`, and `.app` files.
> - **GPU acceleration** — a virtual GPU exposes Metal support to the macOS runtime.
> - **Desktop integration** — shortcuts, keyboard mapping, clipboard sharing, and access to Windows drives.
> - **Background runtime** — WSM manages the runtime and can pause it when inactive.
> 
> ## Getting started
> 
> ### Requirements
> 
> - Windows 10 (21H2 or newer) or Windows 11 on x64.
> - Hardware virtualization enabled and Windows Hypervisor Platform available.
> - 6 GB RAM minimum; more memory is recommended for multitasking.
> - A Vulkan-capable GPU; an SSD and sufficient free disk space for macOS are recommended.
> - An internet connection for initial setup.
> 
> ### Installation
> 
> 1. Download [WSM-Setup-0.2.1.exe](https://github.com/mxhm11cr/WSM/releases/latest).
> 2. Run the installer and choose where to install WSM.
> 3. Open WSM and follow the setup wizard to prepare the macOS runtime.
> 4. Add a supported app or choose a built-in app from the library, then launch it from WSM or its shortcut.
> 
> The WSM package does not include a macOS disk image; setup downloads macOS from Apple. The first launch after a full shutdown takes longer than launching an app when the runtime is already running.
> 
> ## Screenshots
> 
> **Mac App Store on the Windows desktop**
> 
> **Safari on the Windows desktop**
> 
> ## Performance
> 
> Example measurements from a Windows 11 system with the WSM runtime on an SSD:
> 
> | Measurement | Result |
> | --- | --- |
> | Cold boot to ready | 47–49 seconds |
> | Resume from idle and open an app | Around 2.5 seconds |
> | Warm app launch to first paint | Around 1.4–2.4 seconds |
> | Compacted runtime disk | 18.7 GB |
> 
> Results depend on hardware, storage, app, and configuration. See [performance notes](docs/PERFORMANCE.md) for more context.
> 
> ## How it works
> 
> WSM uses a virtualized macOS environment with hardware acceleration. Its host service manages the runtime, tracks macOS windows and forwards their contents and input to individual Windows windows. The manager provides setup and the app library; guest-side services handle application integration and shared resources.
> 
> ```text
> Windows desktop & WSM Manager
>         ↓
> Host service & window compositor
>         ↓
> Virtualized macOS runtime & guest services
>         ↓
> macOS applications
> ```
> 
> ## Project structure
> 
> - `src/wsm-core` — host checks and runtime management.
> - `src/wsm-runtime` — background service, app management, setup and streaming.
> - `src/wsm-compositor` — Windows window composition.
> - `src/wsm-manager` — setup wizard and app library interface.
> - `src/wsm-guest` and `src/wsm-guest-agent` — guest-side scripts and integration.
> - `src/wsm-services` and `src/wsm-proto` — services and shared protocol definitions.
> - `tests` — core tests; `packaging` — release packaging.
> 
> ## FAQ
> 
> ### Is WSM a virtual machine?
> 
> WSM uses a virtualized macOS runtime behind the scenes. Its goal is to integrate individual applications into your Windows workflow, rather than require you to work inside a separate desktop.
> 
> ### Will every Mac app work?
> 
> Compatibility varies with the app, its architecture, and its requirements. Some applications or integrations may not work yet.
> 
> ### Can I access Windows files?
> 
> WSM exposes Windows drives inside macOS through `~/Windows`. An application may ask for permission to access a shared volume.
> 
> ### Why is the first launch slower?
> 
> The macOS runtime needs to start after a full shutdown. Opening an app while it is already running or resuming from idle is generally faster. An SSD is recommended.
> 
> ## Roadmap
> 
> - Mirror the macOS menu bar into app windows.
> - Improve application compatibility and desktop integration.
> - Explore a lighter runtime mode.
> 
> ## Building from source
> 
> The native components use C++20, CMake, MSVC and WebView2. The current build configuration also references development-machine paths and separately acquired dependencies; it needs adjustment before it is portable. The release packaging script expects a prepared runtime and build outputs.
> 
> ## Acknowledgments
> 
> WSM builds on work from QEMU, reims-vgpu, OpenCore, EDK2 and other upstream projects. macOS and related marks belong to Apple Inc.; Windows belongs to Microsoft Corporation. WSM is an independent project and is not affiliated with either company.

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/mxhm11cr/WSM)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "mxhm11cr--WSM"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "C++" AND file.name != "mxhm11cr--WSM" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "mxhm11cr--WSM"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/mxhm11cr--WSM");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "mxhm11cr--WSM" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "mxhm11cr" AND file.name != "mxhm11cr--WSM"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/mxhm11cr--WSM");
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
> const me = dv.page("Repos/mxhm11cr--WSM");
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
> const me = dv.page("Repos/mxhm11cr--WSM");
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
> const me = dv.page("Repos/mxhm11cr--WSM");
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
> const me = dv.page("Repos/mxhm11cr--WSM");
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

> **2026-12-04** — 首次收錄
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

- [[2026-12-09|2026-12-09]] — 再次上榜，6.2k stars
- [[2026-12-08|2026-12-08]] — 再次上榜，5.5k stars
- [[2026-12-07|2026-12-07]] — 再次上榜，4.7k stars
- [[2026-12-06|2026-12-06]] — 再次上榜，3.9k stars
- [[2026-12-05|2026-12-05]] — 再次上榜，3.4k stars
- [[2026-12-04|2026-12-04]] — 首次收錄，2.2k stars
