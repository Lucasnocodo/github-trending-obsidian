---
repo: NarYuki/Droidmony
url: https://github.com/NarYuki/Droidmony
owner: NarYuki
owner_type: User
language: Kotlin
license: AGPL-3.0
description: "HarmonyOS as an ordinary app on arm64 Android phones: no VM, no root"
homepage: ""
stars: 3707
stars_per_day: 927
forks: 345
open_issues: 152
created: 2026-12-28
pushed_at: 2027-01-02
first_seen: 2026-12-31
week: "2026-W53"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.2.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-31
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2027-01-05"
contributor_count: 5
engagement: "low"
issue_close_rate: 45
repo_size_kb: 3409
readme_length: 6272
bus_factor: 1
last_release_days: 2
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-31"
star_history: "2026-12-31:2912,2027-01-01:3419,2027-01-02:3707"
tags:
  - github
  - "category/other"
  - "lang/kotlin"
aliases:
  - "Droidmony"
  - "NarYuki/Droidmony"
---

# Droidmony

**2.9k** stars · **1.5k** stars/天 · 建立 2 天前 · Kotlin · AGPL-3.0

```dataviewjs
const me = dv.page("Repos/NarYuki--Droidmony");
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

`v0.2.0`

> [!summary] 一句話摘要
> HarmonyOS as an ordinary app on arm64 Android phones: no VM, no root

## 專案簡介

HarmonyOS as an ordinary app on arm64 Android phones: no VM, no root

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/NarYuki--Droidmony");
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
> const me = dv.page("Repos/NarYuki--Droidmony");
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
| Forks | 269 |
| Open Issues | 90 |
| Issue 解決率 | 45% (75 closed) |
| 最後推送 | 2026-12-31 |
| 建立日期 | 2026-12-28 |
| Repo 大小 | 3.3 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/NarYuki/Droidmony) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Kotlin" : 41
>     "C++" : 31
>     "C" : 8
>     "Java" : 8
>     "ArkTS" : 6
>     "Shell" : 3
>     "Python" : 3
>     "GLSL" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@NarYuki](https://github.com/NarYuki) | 63 |
> | [@HSSkyBoy](https://github.com/HSSkyBoy) | 26 |
> | [@Linxy330](https://github.com/Linxy330) | 5 |
> | [@3046465294](https://github.com/3046465294) | 2 |
> | [@yingchao6622](https://github.com/yingchao6622) | 2 |

**最新版本**：v0.2.0 — Droidmony 0.2.0 (2026-12-29)

> [!info]- Release Notes
> ## English
> 
> HarmonyOS starts faster, turns with the phone and vibrates, and it can stay in a small window over other apps. Flutter apps are no longer black on Adreno GPUs, and HarmonyOS runs on a Mali phone for the first time.
> 
> ### Before updating
> - **0.2.0 installs over 0.1.0.** Containers and their data are kept, and the firmware is not downloaded again.
> - **The first start takes longer, once.** Droidmony replaces its own files in each container.
> - **The brightness follows Android now** (#18). The slider in HarmonyOS changes only HarmonyOS' picture, not Android's setting.
> - **The desktop may look smaller on a large tablet** (#52). It follows the size of the screen, unless you have chosen a size yourself.
> 
> ### New
> - **Mali GPUs, on trial** (#19): HarmonyOS runs on a Xiaomi 15T Pro with an Immortalis-G925. No other Mali phone has been tried, and older GPUs such as the G57, G77 and G78 do not work yet.
> - **Adreno 845 and 850** (#57): HarmonyOS now has a graphics driver for both. The 845 has been tried on a Xiaomi 18 Pro, the 850 not yet.
> - **A faster start**: on a Xiaomi 14 Ultra, the first picture comes after 12 seconds instead of 31. The start shows what it is doing, and if it fails, why and what you can do.
> - **The screen turns with the phone** (#9), in apps that support it. HarmonyOS' own orientation lock stops it; Android's auto-rotate setting has no effect.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-31 ~ 2026-12-31）
> **活躍天數** 1 天 · **最新 commit** Folders keep the owner HarmonyOS gives them (#292)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#111](https://github.com/NarYuki/Droidmony/issues/111) | vivo V2035, SM4250, kernel 4.19.136, Android 13. The app say `enhancement` `needs triage` | 1 | 4 |
> | [#110](https://github.com/NarYuki/Droidmony/issues/110) | [phone report] OPPO Find X10 Pro Max (Dimensity 9600 Pro / M `phone report` | 1 | 0 |
> | [#82](https://github.com/NarYuki/Droidmony/issues/82) | 卓易通 `bug` `needs triage` | 1 | 1 |

## README 摘錄

> [!info]- 展開查看原文 README
> An app that runs HarmonyOS on Android phones, without root or a virtual machine.
> 
>   Getting started ·
>   How it works ·
>   Build ·
>   日本語 ·
>   简体中文
> 
> ---
> 
> Droidmony starts HUAWEI's own HarmonyOS 7 on your Android phone. Its programs run directly on the phone's CPU, and Droidmony's runtime takes the kernel's place. Besides the HarmonyOS of the Pura 70 Pro+, it also runs the desktop one of the MateBook Pro.
> 
> > **Work in progress.** Expect rough edges. Snapdragon phones are supported; Mali and Immortalis GPUs are on trial: on a Xiaomi 15T Pro (Dimensity 9400+, Immortalis-G925) it starts, and the lock screen, the home screen and the settings are drawn right, and an Honor 30 Pro (Kirin 990 5G, Mali-G76 MP16) reaches the home screen and runs apps on HarmonyOS 4.2 (Linux 5.10). Other Mali phones are untested: [which Mali GPUs may work, and pictures](docs/mali.md).
> 
> ## What it can do
> 
> - **Several containers.** Keep the phone's and the desktop's HarmonyOS side by side, each with its own apps and data.
> - **GPU graphics.** The interface, its glass effects and WebGL are drawn by the phone's GPU, on 120 Hz screens too.
> - **Sound, cameras, sensors and location.** HarmonyOS uses the phone's speaker, microphone, cameras, flashlight, vibration, motion sensors and GNSS location.
> - **In step with your phone.** Network, SIM status, battery, screen brightness, clock and time zone follow Android.
> - **Install `.hap` apps.** Unsigned ones too: Droidmony signs them on the phone.
> - **Change what is inside.** Edit the model and serial number, open a root shell, read the logs, or start HUAWEI's own recovery.
> - **Three-finger menu.** Swipe down for the on-screen PC keyboard, the performance overlay and power options. A button on the screen can open it too.
> 
> ## Not supported yet
> 
> These are the next things to work on, in no fixed order. Help is welcome.
> 
> - **GPUs other than Adreno and Mali.** Phones with Xclipse or PowerVR cannot run HarmonyOS yet, nor can older Mali GPUs such as G57, G68, G77 and G78 ([the list](docs/mali.md)).
> - **Downloads from AppGallery, Petal Maps, and DroiTong.** AppGallery and Petal Maps' online tiles/search ask for a hardware attestation certificate that only HUAWEI's own devices carry ([why](docs/appgallery.md)). Signing in with a HUAWEI ID works, `.hap` files can be installed from Droidmony, and web or third-party map apps can be used instead. **DroiTong** hits the same attestation check and also relies on Huawei's kernel-level Android compatibility container (`anco_hmos`), so nesting Android inside a rootless HarmonyOS-on-Android container is not supported (Droidmony has already tried its best to optimize the experience — please install APKs directly on your Android host).
> - **Calls and SMS.** The SIM's status is shown, but HarmonyOS cannot use it to call or text.
> - **Bluetooth and NFC.**
> - **Fingerprint.**
> - **USB.** HarmonyOS does not see devices on the USB port; only keyboards and mice are passed on by Android. Debugging works over Wi-Fi only, and has not been tried in full.
> - **Alarms while the phone sleeps.** HarmonyOS cannot wake Android.
> - **System updates from inside HarmonyOS.** They have not been confirmed to work.
> - **Camera modes.** Portrait, night and pro mode take the same picture as photo mode.
> - **HDR.** It can be switched on, but is still on trial.
> - **Several containers running at once.** You can keep many, but only one runs at a time.
> - **Other models.** Only the firmware of the Pura 70 Pro+ and the MateBook Pro has been tried.
> 
> ## How it works
> 
> Each HarmonyOS process is an ordinary Linux process inside the app. What Android's kernel lacks, and the system calls an app may not make, are handled by Droidmony's runtime.
> 
> Graphics go to the phone's GPU through Mesa's Turnip driver (Adreno) or PanVK (Mali), with a layer added for HarmonyOS. Drivers of Droidmony's own connect the display, touch, sound, video, cameras, sensors, vibration, Wi-Fi and SIM to Android.
> 
> More in [docs/how-it-works.md](docs/how-it-works.md).
> 
> ## Getting started
> 
> 1. Download the APK from the [releases](https://github.com/NarYuki/Droidmony/releases/latest) and install it, or [build it yourself](docs/building.md).
> 2. Open Droidmony and lift the limits on battery and processes in its setup. HarmonyOS runs more than 100 processes.
> 3. Create a container. The app downloads the firmware from HUAWEI's server (7 GB, or 12 GB for the desktop), or takes an update package you already have.
> 4. Start it, and go through the setup guide.
> 
> Android 12 and Linux 4.19 or newer are needed. Making a container needs 13 GB of free storage, or 22 GB for the desktop.
> 
> ## Taking part
> 
> Faults, requests and reports on phones are welcome as [issues](https://github.com/NarYuki/Droidmony/issues/new/choose), questions in the [discussions](https://github.com/NarYuki/Droidmony/discussions). [CONTRIBUTING.md](CONTRIBUTING.md) says how, also for pull requests. Translations into your language are welcome: [how to translate](docs/translating.md). Please report security problems [in private](SECURITY.md).
> 
> ## Legal
> 
> Droidmony is an independent project, not affiliated with or endorsed by Huawei or Google. HarmonyOS, HUAWEI, Pura, MateBook and AppGallery are trademarks of Huawei; Android is a trademark of Google LLC. This repository contains no HUAWEI firmware.
> 
> The Android robot is reproduced or modified from work created and shared by Google and used according to terms described in the [Creative Commons 3.0 Attribution License](https://creativecommons.org/licenses/by/3.0/).
> 
> ## License
> 
> [AGPL-3.0](LICENSE). Other people's work stays under its own license: [THIRD_PARTY.md](THIRD_PARTY.md).
> 
> ## Acknowledgements
> 
> Droidmony was inspired by [iDroid](https://github.com/tiann/iDroid). Our heartfelt thanks to its authors.
> 
> The port to Mali GPUs is by [adamk324](https://github.com/adamk324). It builds on Mesa's PanVK and on the patches of [panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android) for Arm's kernel driver.
> 
> Optional privileged bridging (such as system-level WLAN scanning and switching) uses RikkaApps' [Shizuku-API](https://github.com/RikkaApps/Shizuku-API), with [HSSkyBoy/Shizuku](https://github.com/HSSkyBoy/Shizuku) as the design reference and recommended Shizuku version.
> 
> ## Star history

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/NarYuki/Droidmony)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "NarYuki--Droidmony"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Kotlin" AND file.name != "NarYuki--Droidmony" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "NarYuki--Droidmony"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/NarYuki--Droidmony");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "NarYuki--Droidmony" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "NarYuki" AND file.name != "NarYuki--Droidmony"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/NarYuki--Droidmony");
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
> const me = dv.page("Repos/NarYuki--Droidmony");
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
> const me = dv.page("Repos/NarYuki--Droidmony");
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
> const me = dv.page("Repos/NarYuki--Droidmony");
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
> const me = dv.page("Repos/NarYuki--Droidmony");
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

> **2026-12-31** — 首次收錄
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

- [[2027-01-02|2027-01-02]] — 再次上榜，3.7k stars
- [[2027-01-01|2027-01-01]] — 再次上榜，3.4k stars
- [[2026-12-31|2026-12-31]] — 首次收錄，2.9k stars
