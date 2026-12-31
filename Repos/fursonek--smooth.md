---
repo: fursonek/smooth
url: https://github.com/fursonek/smooth
owner: fursonek
owner_type: User
language: Rust
license: GPL-3.0
description: "A bar, home panel, Start and window switcher for Windows 11, written in Rust"
homepage: ""
stars: 13584
stars_per_day: 2264
forks: 1479
open_issues: 895
created: 2026-12-24
pushed_at: 2026-12-29
first_seen: 2026-12-26
week: "2026-W52"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.5.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-26
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 6
next_review: "2027-01-03"
contributor_count: 5
engagement: "medium"
issue_close_rate: 9
repo_size_kb: 4794
readme_length: 9975
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-26"
star_history: "2026-12-26:3591,2026-12-27:6829,2026-12-28:9482,2026-12-29:11140,2026-12-30:12450,2026-12-31:13584"
tags:
  - github
  - "category/other"
  - "lang/rust"
aliases:
  - "smooth"
  - "fursonek/smooth"
---

# smooth

**3.6k** stars · **3.6k** stars/天 · 建立 1 天前 · Rust · GPL-3.0

```dataviewjs
const me = dv.page("Repos/fursonek--smooth");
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

`v0.5.0`

> [!summary] 一句話摘要
> A bar, home panel, Start and window switcher for Windows 11, written in Rust

## 專案簡介

A bar, home panel, Start and window switcher for Windows 11, written in Rust

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/fursonek--smooth");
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
> const me = dv.page("Repos/fursonek--smooth");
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
| Forks | 309 |
| Open Issues | 322 |
| Issue 解決率 | 9% (30 closed) |
| 最後推送 | 2026-12-25 |
| 建立日期 | 2026-12-24 |
| Repo 大小 | 4.7 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/fursonek/smooth) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Rust" : 91
>     "Python" : 8
>     "HTML" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@fursonek](https://github.com/fursonek) | 38 |
> | [@till-tus](https://github.com/till-tus) | 3 |
> | [@desmonub](https://github.com/desmonub) | 3 |
> | [@ardakrt](https://github.com/ardakrt) | 2 |
> | [@MihCWats](https://github.com/MihCWats) | 2 |

**最新版本**：v0.5.0 — Smooth 0.5.0 (2026-12-25)

> [!info]- Release Notes
> ### New
> 
> - Icons of programs in the background can be pinned to the bar. Choose "Pin icons" in quick settings, or go to Settings → Bar → Tray
>   icons.
> - With a bar on every screen, each can show only the apps that have a window there. It is "Open apps" under Settings → Bar.
> - Panels can float beside the bar, so nothing on it moves when they open. Turn on "Floating panels" under Settings → Bar.
> - The preview of a player has buttons for previous, pause and next, and they reach that player and no other.
> - The volume of each app is one click away: the arrow next to the volume in quick settings.
> - The size of the app icons on the bar can be chosen, from 16 to 32 pixels.
> - A middle click can close an app instead of opening a new window. There is a switch for it under Settings → Bar.
> - The disk island can show how busy the disk is instead of the free space.
> - The accent can be the one of Windows. That also follows programs with moving wallpapers when they set it.
> - The brightness of a screen that shows HDR can be changed.
> 
> ### Better
> 
> - Search finds files on all disks when Windows is set to index them.
> - New programs show up in Start within seconds, and uninstalled ones leave it.
> - A click on a notification opens what it is about when the program says where that is.
> - The bar steps aside for more games, not only those from Steam.
> - Another tab or another page of the settings changes only what is new, and the rest no longer blinks. Changing a colour or a size no
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-25 ~ 2026-12-25）
> **活躍天數** 1 天 · **最新 commit** Wait for the last update to settle before the next one

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#326](https://github.com/fursonek/smooth/issues/326) | Security Concerns Regarding Smooth v0.5.0 | 4 | 1 |
> | [#103](https://github.com/fursonek/smooth/issues/103) | Allow reordering islands on the taskbar | 4 | 0 |
> | [#338](https://github.com/fursonek/smooth/issues/338) | virus | 3 | 1 |
> | [#274](https://github.com/fursonek/smooth/issues/274) | Defender flags smooth.exe as Trojan:Script/Wacatac.B!ml | 3 | 6 |
> | [#63](https://github.com/fursonek/smooth/issues/63) | Can't drag the pill island to reorder it | 3 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> Smooth
> A shell for Windows 11: a floating bar of glass islands, and one pill that grows into whatever you need.
> 
> Smooth takes the place of the taskbar, the Start menu, Alt+Tab and the quick settings. It is one native program
> written in Rust, drawn by the compositor that Windows itself uses. No browser engine, no background service, no account.
> 
> > **State: 0.5, early.** It runs, and it is careful with your taskbar, but it is young, so expect
> > rough edges. `smooth --try` starts it next to the normal taskbar and changes nothing.
> 
> 
> ## What it does
> 
> **The bar** has one island per thing: apps, date and weather, memory, processor, disks, network, AI plan limits, GitHub
> activity, screen time, wallpaper. Drag islands and apps to reorder them. Icons grow under the pointer, windows show live
> previews that can be dragged to where the window should go, a program that wants you turns amber. It appears on every
> screen, at the bottom or at the top, and always in the middle, whatever is on it. It can hide by itself, always or only
> while a window reaches it: touch the edge of the screen and it comes out from under the pointer, spreading to both
> sides.
> 
> Hover over a player on the bar to play, pause or skip tracks from its window preview. Smooth shows the controls the
> player offers to Windows when it can match the app to a single media session. Turn off *Settings → Home panel → Music*
> to hide these controls.
> 
> **It answers to the touch.** Icons give way when pressed and hop when they open something, until its window is there. Buttons
> light up from the point of the click, islands rise to meet the pointer. There is a calm style without the bounces, and
> three speeds.
> 
> **The pill** in the middle shows what matters now: the music with a live sound wave, a running timer, the next event, a
> notification, a volume change, a microphone or camera in use, a login code to copy. Click it and it becomes the home panel:
> 
> - player with seeking, timer and focus mode;
> - stash: the last things you copied, and files you dropped on the pill, ready to be dragged out again into any program;
> - to-do list, notifications, calendar. “Dentist at 3 pm tomorrow” is enough to add an event.
> 
> **What you copied** opens with Win+V: texts, links, colours, files, and pictures you can actually see.
> Type to search, arrows to choose, and Enter puts it right where you were typing. What you use often can be kept for good.
> 
> **A screenshot** flies into the pill and waits there for a few seconds. Drag it straight into a chat or a folder, or point at it for a
> closer look and draw on it. If you do nothing, it goes away by itself, and is in the list if you need it later.
> 
> **Start and search** open with the Windows key: apps, Steam games, settings, files, sums, a few words with a meaning
> of their own (`timer 10`, `yt lo-fi`, `gh rust`), and the web. A right click on an app pins it, runs it as administrator, shows where
> its file is, or uninstalls it.
> 
> **Alt+Tab** shows live windows. Type to filter, press a number to jump, Delete to close.
> 
> **AI plan limits** of all your accounts are one small mark on the bar, a ring for each that empties as the plan is used,
> quiet until little is left. A click shows how much of every limit is left, when it starts over, and whether it will last at
> this pace. The numbers come from what other programs keep on your computer: [T3 Code](https://github.com/pingdotgg/t3code)
> (every account you use in it), Claude Code, Codex, or [any file or address of your own](#limits-from-anywhere).
> 
> **Agents.** If you let several of them work in T3 Code, the pill can tell you when one is done, has a question or needs your
> permission, and a click opens that thread. Off until you switch it on under *Notifications*.
> 
> **Quick settings** hold Wi-Fi, Bluetooth, sound output, a volume for every app, brightness (external monitors too), power
> mode, colour picker, night light, and the icons other programs keep in the notification area.
> 
> Colours follow the wallpaper. There is a dark and a light theme, English and Polish, keyboard control everywhere, names
> and values for screen readers, and no movement when Windows is told to show no animations.
> 
> | Keys | |
> |---|---|
> | Win | Start and search |
> | Win+1…9 | that app on the bar; with Shift a new window |
> | Win+A | quick settings |
> | Win+B | focus the first notification-area icon in quick settings. Use the arrows to choose one and Shift+F10 or the Menu key to open its menu |
> | Win+V | what you copied; Ctrl+Enter copies it without pasting, Ctrl+P keeps it, Ctrl+Tab shows only pictures, texts or files |
> | Alt+Tab | windows |
> | middle click on an app | new window by default. Turn on *Settings → Bar → Apps → Middle-click to close an app* to close all its windows instead |
> | drag a window's preview | move the window there, also to another screen; Esc puts it back |
> | right click | menu; Shift+right click on a notification-area icon to pin it, unpin it or end its program |
> 
> Each of these can be handed back to Windows in the settings.
> 
> Turn on *Settings → Bar → Floating panels* to open Start, search, quick settings and other panels above the bar without moving its icons.
> If the bar is at the top, panels open below it. Turn the switch off to let the islands expand again.
> 
> To show the bar on the main monitor alone, turn off *Settings → Bar → On every screen*. With a bar on every screen, *Open apps* below it chooses
> whether each shows all open apps or only those with a window on that screen.
> 
> To keep a notification-area icon on the bar, open quick settings and choose *Pin icons* beside *In the background*.
> You can also use *Settings → Bar → Tray icons*. Pinned icons appear together while their apps are running.
> Drag the group to move it. When space runs out, select the count to see the rest in quick settings.
> 
> 
> ## What it costs
> 
> Release build, Ryzen 7 9800X3D, Radeon RX 7900 XTX, Windows 11 build 26300, December 2026:
> 
> | | |
> |---|---|
> | Program file | 3.6 MB, nothing beside it |
> | From starting it to seeing the bar | 120–150 ms |
> | Private memory, one 1080p screen | 25 MB; 36 MB after Start has shown its apps |
> | Private memory, three screens | 37 MB |
> | Processor while nothing is touched | 0.4–0.9 % of one core (of sixteen), with the memory, processor and disk islands on |
> | The guard process | under 1 MB |
> 
> The interface sleeps between events, and the compositor moves things at the refresh rate of each screen without it. Processor
> time at rest comes from reading the load for the islands every two seconds, and from the sound wave while music plays.
> 
> 
> ## Your taskbar always comes back
> 
> Replacing a part of the system is only acceptable if it can never leave you without one.
> 
> - What the taskbar was like is written down **before** it is hidden.
> - A second, tiny process waits for the first. When Smooth quits, crashes or is killed, even together with its process tree, that one
>   puts the taskbar back. After a crash it also starts Smooth again, unless it had been running for less than a minute.
> - No system file is touched, nothing is injected into other programs, no administrator rights are needed.
> - If all else fails: `smooth --restore`.
> 
> 
> ## Getting it
> 
> Download `smooth.exe` from the [latest release](https://github.com/fursonek/smooth/releases/latest). It is one file:
> 
> ```
> smooth.exe --try        beside the Windows taskbar, no keys taken
> smooth.exe              the real thing
> smooth.exe --install    copies it to your programs, with a shortcut
> ```
> 
> The file is not signed, so Windows may warn about it the first time. To build it yourself, get [Rust](https://rustup.rs) and the
> Visual Studio C++ build tools, and run `cargo build --release`; the program is then in `target\release`.
> 
> `--quit` ends it, and `--uninstall` (or *Installed apps* in Windows) removes it. Settings, to-dos and the rest live in
> `%LOCALAPPDATA%\Smooth`; `config.toml` can be edited by hand.
> 
> Needs Windows 11 on x64. So far it has run on one build of Windows, 26300.
> 
> **Updates** come from inside. When there is a new versi

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/fursonek/smooth)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "fursonek--smooth"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "fursonek--smooth" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W52" AND file.name != "fursonek--smooth"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/fursonek--smooth");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "fursonek--smooth" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "fursonek" AND file.name != "fursonek--smooth"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/fursonek--smooth");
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
> const me = dv.page("Repos/fursonek--smooth");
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
> const me = dv.page("Repos/fursonek--smooth");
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
> const me = dv.page("Repos/fursonek--smooth");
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
> const me = dv.page("Repos/fursonek--smooth");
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

> **2026-12-26** — 首次收錄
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

- [[2026-12-31|2026-12-31]] — 再次上榜，13.6k stars
- [[2026-12-30|2026-12-30]] — 再次上榜，12.4k stars
- [[2026-12-29|2026-12-29]] — 再次上榜，11.1k stars
- [[2026-12-28|2026-12-28]] — 再次上榜，9.5k stars
- [[2026-12-27|2026-12-27]] — 再次上榜，6.8k stars
- [[2026-12-26|2026-12-26]] — 首次收錄，3.6k stars
