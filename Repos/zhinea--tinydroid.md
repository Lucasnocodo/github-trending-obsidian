---
repo: zhinea/tinydroid
url: https://github.com/zhinea/tinydroid
owner: zhinea
owner_type: User
language: C
license: NOASSERTION
description: "An entire Android emulator in 50 MB of RAM. Runs Android 11 apps in one process, without a virtual machine, on Windows, Linux and in the browser."
homepage: "https://tinydroid.biome.id"
stars: 5688
stars_per_day: 1138
forks: 582
open_issues: 121
created: 2026-12-28
pushed_at: 2027-01-02
first_seen: 2026-12-30
week: "2026-W53"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.11.5"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-30
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 4
next_review: "2027-01-05"
contributor_count: 5
engagement: "medium"
issue_close_rate: 18
repo_size_kb: 6483
readme_length: 6542
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-30"
star_history: "2026-12-30:2794,2026-12-31:3952,2027-01-01:4656,2027-01-02:5688"
tags:
  - github
  - "category/other"
  - "lang/c"
  - "topic/adb"
  - "topic/android"
  - "topic/android_emulator"
  - "topic/arm64"
  - "topic/emulator"
aliases:
  - "tinydroid"
  - "zhinea/tinydroid"
---

# tinydroid

**2.8k** stars · **1.4k** stars/天 · 建立 2 天前 · C · NOASSERTION

```dataviewjs
const me = dv.page("Repos/zhinea--tinydroid");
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

`v0.11.5`

`adb` `android` `android-emulator` `arm64` `emulator` `jit` `lightweight` `low-memory` `rust` `webassembly`

> [!summary] 一句話摘要
> An entire Android emulator in 50 MB of RAM. Runs Android 11 apps in one process, without a virtual machine, on Windows, Linux and in the browser.

## 專案簡介

An entire Android emulator in 50 MB of RAM. Runs Android 11 apps in one process, without a virtual machine, on Windows, Linux and in the browser.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/zhinea--tinydroid");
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
> const me = dv.page("Repos/zhinea--tinydroid");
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
| Forks | 330 |
| Open Issues | 62 |
| Issue 解決率 | 18% (14 closed) |
| 最後推送 | 2026-12-30 |
| 建立日期 | 2026-12-28 |
| 官方網站 | [Link](https://tinydroid.biome.id) |
| Repo 大小 | 6.3 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/zhinea/tinydroid) |
| Topics | `adb` `android` `android-emulator` `arm64` `emulator` `jit` `lightweight` `low-memory` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "C" : 50
>     "Rust" : 35
>     "Java" : 12
>     "Python" : 1
>     "Shell" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@zhinea](https://github.com/zhinea) | 173 |
> | [@KanekiCraynet](https://github.com/KanekiCraynet) | 5 |
> | [@lukmannurh](https://github.com/lukmannurh) | 4 |
> | [@BedMan95](https://github.com/BedMan95) | 3 |
> | [@Sarverott](https://github.com/Sarverott) | 3 |

**最新版本**：v0.11.5 — Tinydroid 0.11.5 (2026-12-29)

> [!info]- Release Notes
> Tinydroid is free for noncommercial use. If you use it for a business, please buy a license: fadla@biome.id. [Why that is so](https://github.com/zhinea/tinydroid/releases/tag/v0.11.4)
> 
> ## What is new
> 
> - Firefox shows web pages and plays films.
> - Terminal apps: shells, pipes and signals behave as on a phone, and package tools can install Python, git and other large packages.
> - 368 free apps from F-Droid were tried under Linux. 169 do what they are for, 179 start but mostly want an account, a server or a second device before they show more, and 20 do not work. [The list](https://github.com/zhinea/tinydroid/blob/main/docs/apps.md)
> - Games that are made for fingers can be played with the keyboard: Ctrl+Shift+F9 in a game sets which key touches which place, swipes, moves a stick or is another key.
> - A device at rest notices a finger or a key at once. Before, it could take up to a second.
> - A page in a WebView always shows its last state, and none stays empty when another one is painted at the same moment.
> - Linux: with the newest Chrome (158) a web page in an app could stay empty after its size had changed.
> - An app that sets something up right after it has started a thread no longer crashes because that thread was faster.
> - Databases sort words as the language of the device does, and their dates always follow its time zone.
> - What an app has planned for later comes in time, even if the clock of the computer is changed meanwhile.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-30 ~ 2026-12-30）
> **活躍天數** 1 天 · **最新 commit** Merge pull request #139 from odlanyer666/apk-plus

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#71](https://github.com/zhinea/tinydroid/issues/71) | problems with understanding the licensing  `question` | 2 | 3 |
> | [#19](https://github.com/zhinea/tinydroid/issues/19) | windows解压zip报病毒 Windows reports a virus when extracting a zi | 1 | 6 |
> | [#173](https://github.com/zhinea/tinydroid/issues/173) | Hill Climb Racing 2 1.77.2 exits on startup after child epol | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> > [!WARNING]
> > Tinydroid is not affiliated with any token, coin or crypto community. If anyone uses the name Tinydroid for one, it is not us. That includes the token on Solana.
> 
> **The same app on the same Android™ 11: 2,962 MB of RAM in Android Studio's emulator, 6 MB in Tinydroid.**
> 
> Tinydroid runs Android apps without running a phone. There is no emulated computer, no kernel to boot and nothing to switch on in the BIOS. Start it, drag an APK into the window, and use the app.
> 
> So it is not an emulator. It is a compatibility layer, like [Wine](https://www.winehq.org), but for Android apps.
> 
> | [Markor](https://f-droid.org/packages/net.gsantner.markor/) open on Android 11 | Android Studio's emulator | Tinydroid |
> |---|---|---|
> | Memory | 2,962 MB | 6 MB |
> | On the disk | 3.2 GB | 120 MB |
> | Virtualization | needed to be fast | not needed |
> 
> An app that somebody is using takes more than one that waits: 25 MB on average over 84 open-source apps, Android included. [How this was measured](docs/usage.md#measurements)
> 
> It is experimental. Most of the open-source apps we tried work, some do not: see [what works](#what-works).
> 
> **Tinydroid must not be used for botting, mass account creation, cheating or any other kind of abuse.** That is why it runs [one device per computer](#one-device-per-computer), and no setting changes that.
> 
> ## Get it
> 
> Tinydroid is free for personal use and for developers who work alone, also for apps that they sell. Companies need a [paid license](#license).
> 
> **Windows** (64-bit, Windows 10 1803 or newer): download the ZIP from [Releases](https://github.com/zhinea/tinydroid/releases), unpack it, run `tinydroid-v.exe` and drag an APK into the window. The program is not signed, so Windows may warn that the publisher is unknown, and Windows Defender may flag the download. [Why, and how to check](docs/usage.md#a-virus-warning).
> 
> **Linux** (x86-64): unpack the `.tar.xz` from the same place or [build it](docs/building.md), then
> 
>     ./tinydroid --serve 8080 --net
> 
> and open http://localhost:8080. Versions after 0.11.5 also have a window: run `./tinydroid` and drag an APK into it. [More about it](docs/usage.md#linux)
> 
> **Browser**: the same runtime as WebAssembly, slower, without a JIT. See [building.md](docs/building.md).
> 
> Once a day the packages report how well Tinydroid ran, which apps crashed, and what kind of computer it runs on. The home screen says so before anything is sent. [What is sent, and how to turn it off](docs/privacy.md)
> 
> ## For app developers
> 
>     adb connect localhost:5555
>     adb install app-debug.apk
>     adb logcat
> 
> Android Studio, Gradle, Flutter and React Native find the device like any other. On Linux, start it with `--adb` for that. `logcat`, `am instrument`, `run-as`, `forward` and `reverse` work, and your app reaches the computer as `10.0.2.2`, as in the official emulator. Only a debugger (JDWP) is missing so far. [More about adb](docs/usage.md#developing-with-adb)
> 
> ## How it fits into 50 MB
> 
> Emulators run a whole phone: a kernel, its drivers, some hundred processes. Tinydroid leaves the phone away and keeps what apps see of it.
> 
> - **One process.** The framework of AOSP 11 runs on an own virtual machine for DEX code with a JIT, next to the app.
> - **ARM64 libraries** are translated to x86-64 while they run. There is no guest kernel: their system calls are answered by Tinydroid.
> - **System services**, windows, text, OpenGL ES and video decoders are written anew in Rust and Java, and take memory only when an app uses them.
> - **Memory that nobody touches** is packed after a moment and unpacked when it is needed again.
> 
> The details are in [an architecture document](docs/architecture.md).
> 
> ## One device per computer
> 
> Tinydroid is made for trying and developing apps, so it cannot be used to run a farm of phones. This is part of the source code, not a setting:
> 
> - A computer runs one Tinydroid. Starting it again shows the window that is already open.
> - `adb` and scripts can tap, type and read the views only in apps that you are developing (debuggable ones).
> - It has no replacement for Google's services, no root, and says honestly that it is Tinydroid. Apps that insist on a certified phone will not run.
> 
> ## What works
> 
> Apps made with Android's own views, Jetpack Compose, Flutter, React Native, web pages inside, or C and C++. OpenGL ES 3, video in H.264 and H.265, sound, files, the clipboard, split APKs, and the network.
> 
> 368 free apps from F-Droid were tried with it: 169 do what they are for, 179 start but mostly want an account, a server or a second device before they show more, and 20 do not work. [The list](docs/apps.md)
> 
> Not there: camera, Bluetooth, Google Play and everything that needs it, 32-bit libraries. Heavy 3D games stutter without a graphics card. Web pages inside apps need Chrome or Chromium on the computer. [All limitations](docs/usage.md#limitations)
> 
> ## Contributing
> 
> An app that does not work is the most useful report there is: its name, where to get it, and the log. [CONTRIBUTING.md](CONTRIBUTING.md) says how to build, test and send a change. Tinydroid speaks English, Indonesian and Simplified Chinese so far, and [another language is one text file](CONTRIBUTING.md#translating). [Documentation](docs/)
> 
> ## Support
> 
> If you want to support the development of Tinydroid, you can do that through [GitHub Sponsors](https://github.com/sponsors/zhinea).
> 
> A report about an app that fails, or a repair, helps just as much.
> 
> ## License
> 
> Tinydroid is under the [PolyForm Noncommercial License 1.0.0](LICENSE), with one more permission for developers who work alone.
> 
> **Free:**
> 
> - Personal and other noncommercial use.
> - Individual developers who work alone may use Tinydroid to develop and test their own apps, also if those apps cost money or earn some. The license itself does not say this, so it is given here and in [NOTICE](NOTICE) in addition.
> - Charities, schools, universities, public research and the other organizations that the [license](LICENSE) names under "Noncommercial Organizations".
> 
> **A paid license is needed** if
> 
> - a company uses Tinydroid, whether the app that it works on is free or paid, or
> - Tinydroid becomes a part or a feature of another product.
> 
> For a paid license, or if you are not sure what holds for you, write to [fadla@biome.id](mailto:fadla@biome.id).
> 
> Android's system files and some libraries belong to others and have their own licenses, listed in [NOTICE](NOTICE).
> 
> Android is a trademark of Google LLC. Tinydroid is an independent project and has no connection with Google.

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/zhinea/tinydroid) · [官方網站](https://tinydroid.biome.id)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "zhinea--tinydroid"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "C" AND file.name != "zhinea--tinydroid" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "zhinea--tinydroid"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/zhinea--tinydroid");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "zhinea--tinydroid" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "zhinea" AND file.name != "zhinea--tinydroid"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/zhinea--tinydroid");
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
> const me = dv.page("Repos/zhinea--tinydroid");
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
> const me = dv.page("Repos/zhinea--tinydroid");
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
> const me = dv.page("Repos/zhinea--tinydroid");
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
> const me = dv.page("Repos/zhinea--tinydroid");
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

> **2026-12-30** — 首次收錄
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

- [[2027-01-02|2027-01-02]] — 再次上榜，5.7k stars
- [[2027-01-01|2027-01-01]] — 再次上榜，4.7k stars
- [[2026-12-31|2026-12-31]] — 再次上榜，4.0k stars
- [[2026-12-30|2026-12-30]] — 首次收錄，2.8k stars
