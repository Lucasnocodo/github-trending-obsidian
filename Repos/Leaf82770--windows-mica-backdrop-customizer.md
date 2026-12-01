---
repo: Leaf82770/windows-mica-backdrop-customizer
url: https://github.com/Leaf82770/windows-mica-backdrop-customizer
owner: Leaf82770
owner_type: User
language: C#
license: MIT
description: "Free Windows 11 desktop app to customize Mica, Acrylic, and system backdrop effects for Win32 applications."
homepage: ""
stars: 2132
stars_per_day: 533
forks: 1
open_issues: 0
created: 2026-11-27
pushed_at: 2026-11-27
first_seen: 2026-11-30
week: "2026-W49"
month: "2026-11"
category: "Other"
subcategory: ""
release_tag: "v4.0.5"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-11-30
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 2
next_review: "2026-12-04"
contributor_count: 4
engagement: "low"
issue_close_rate: -1
repo_size_kb: 6079
readme_length: 8945
bus_factor: 2
last_release_days: 3
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-11-30"
star_history: "2026-11-30:1900,2026-12-01:2132"
tags:
  - github
  - "category/other"
  - "lang/c#"
  - "topic/acrylic"
  - "topic/backdrop"
  - "topic/customization"
  - "topic/desktop"
  - "topic/desktop_app"
aliases:
  - "windows-mica-backdrop-customizer"
  - "Leaf82770/windows-mica-backdrop-customizer"
---

# windows-mica-backdrop-customizer

**1.9k** stars · **950** stars/天 · 建立 2 天前 · C# · MIT

```dataviewjs
const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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

`v4.0.5`

`acrylic` `backdrop` `customization` `desktop` `desktop-app` `dotnet` `fluent-design` `mica` `transparency` `win32` `windows` `windows-11` `windows-customization` `winui` `xaml-islands`

> [!summary] 一句話摘要
> Free Windows 11 desktop app to customize Mica, Acrylic, and system backdrop effects for Win32 applications.

## 專案簡介

Free Windows 11 desktop app to customize Mica, Acrylic, and system backdrop effects for Win32 applications.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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
| Forks | 1 |
| Open Issues | 0 |
| 最後推送 | 2026-11-27 |
| 建立日期 | 2026-11-27 |
| Repo 大小 | 5.9 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/Leaf82770/windows-mica-backdrop-customizer) |
| Topics | `acrylic` `backdrop` `customization` `desktop` `desktop-app` `dotnet` `fluent-design` `mica` |

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@Leaf82770](https://github.com/Leaf82770) | 1 |
> | [@coderabbitai[bot]](https://github.com/coderabbitai[bot]) | 1 |
> | [@gitpod-io[bot]](https://github.com/gitpod-io[bot]) | 1 |
> | [@step-security-bot](https://github.com/step-security-bot) | 1 |

**最新版本**：v4.0.5 (2026-11-27)

> [!info]- Release Notes
> ## Polish and Performance
> 
> - Refined the overall Windows 11 desktop interface and configuration workflow.
> - Improved responsiveness when managing multiple application rules.
> - Optimized backdrop configuration updates and background processing.
> - Fixed edge cases involving window state changes and application restarts.
> - Improved reliability when switching between backdrop materials.
> - Updated compatibility handling for supported Windows desktop environments.
> - Polished settings presentation and general usability.

## 開發動態

> [!abstract] 最近 10 次 commit（2026-11-27 ~ 2026-11-27）
> **活躍天數** 1 天 · **最新 commit** Add contributing guide

## README 摘錄

> [!info]- 展開查看原文 README
> **Windows Mica Backdrop Customizer** is a free, open-source Windows 11 desktop customization tool that brings modern Mica, Acrylic, and translucent backdrop effects to traditional Win32 application windows. Personalize your desktop appearance through a straightforward graphical interface without writing commands or modifying application source code.
> 
> ## ⬇️ Installation
> 
> **Download the Windows application**
> 
> 1. Open the repository's [Releases](https://github.com/Leaf82770/windows-mica-backdrop-customizer/releases) page.
> 2. Download the latest release archive **`Windows Mica Backdrop Customizer 4.0.5.zip`**.
> 3. Extract the archive into a folder of your choice.
> 4. Keep **`Windows Mica Backdrop Customizer 4.0.5.exe`** and `libvlc.dll` together in that folder.
> 5. Double-click **`Windows Mica Backdrop Customizer 4.0.5.exe`** to launch the application.
> 
> ## ✨ Features
> 
> - 🎨 **Mica Window Backdrops** — Apply the modern Windows 11 Mica material to supported traditional Win32 application windows.
> - 🪟 **Acrylic Transparency Effects** — Customize window backgrounds with translucent Acrylic-style visual effects for a more cohesive desktop.
> - ⚙️ **Per-App Appearance Rules** — Configure individual applications independently instead of applying one appearance setting everywhere.
> - 🖥️ **Win32 Application Customization** — Extend modern Windows visual styling to compatible legacy desktop applications.
> - 🎛️ **Graphical Configuration Interface** — Manage appearance preferences and application-specific settings through an accessible desktop GUI.
> - 🌈 **Multiple Backdrop Options** — Experiment with available system backdrop materials and find the visual style that works best for your desktop.
> - 🚀 **Native Windows Integration** — Work with Windows Desktop Window Manager capabilities to request supported system-level backdrop effects.
> 
> ## 🖼️ Overview
> 
> Customize the appearance of traditional Windows applications and create a more consistent Windows 11 desktop experience.
> 
> ### Modern Windows 11 Visual Effects
> 
> Windows 11 introduces materials such as Mica and Acrylic to give application interfaces depth, transparency, and visual consistency. However, many traditional Win32 programs do not automatically adopt these modern appearance features.
> 
> This utility helps bridge that gap by requesting supported backdrop effects through Windows desktop composition APIs.
> 
> ### Application-Specific Customization
> 
> Different applications can have different appearance requirements. Use individual configuration rules to tailor the visual experience rather than relying on a single global preference.
> 
> | Capability | Description |
> |---|---|
> | Mica | Modern desktop backdrop material |
> | Acrylic | Translucent background styling |
> | Win32 support | Customization for compatible desktop windows |
> | App rules | Independent application configurations |
> | GUI settings | Visual configuration without command-line tools |
> 
> **Compatibility note:** Actual rendering depends on Windows version, application window implementation, Desktop Window Manager behavior, and the backdrop APIs supported by the target application. Not every application or window can display every effect.
> 
> ## 🚀 Usage
> 
> 1. **Launch the application** — Open Windows Mica Backdrop Customizer after installation.
> 2. **Explore backdrop options** — Review the available Mica, Acrylic, and other supported appearance settings.
> 3. **Configure application rules** — Select compatible desktop applications and define their preferred window appearance.
> 4. **Apply your preferences** — Save your configuration and allow the utility to request the selected effects.
> 5. **Check the results** — Inspect the affected application windows and adjust individual rules if necessary.
> 
> ### 💡 Customization Tips
> 
> - Start with Mica for a subtle, integrated Windows 11 appearance.
> - Try Acrylic when you prefer a more translucent visual style.
> - Configure individual application rules when a global setting does not produce the desired result.
> - Restart an affected application if its window does not immediately reflect a changed setting.
> - Remember that the utility requests backdrop effects; Windows and the target application determine how those effects are ultimately rendered.
> 
> ## 🪟 How It Works
> 
> Windows provides desktop composition functionality through the Desktop Window Manager (DWM). This includes APIs that allow compatible applications and utilities to request specific window attributes and visual treatments.
> 
> Windows Mica Backdrop Customizer uses supported Windows mechanisms, including `DwmSetWindowAttribute`, to configure backdrop-related properties for compatible Win32 windows.
> 
> The application focuses on configuration and integration rather than implementing its own transparency renderer.
> 
> **Important:** Backdrop rendering is ultimately controlled by Windows. Results can vary between applications, Windows builds, graphics configurations, and window implementations.
> 
> ## 🔒 Security & Privacy
> 
> Your desktop customization settings should remain under your control.
> 
> - **No telemetry or tracking** — Designed without behavioral analytics or usage-tracking functionality.
> - **Open-source code** — Review the source code and inspect how application configuration and Windows integration work.
> - **Local customization** — Backdrop preferences are intended for local desktop configuration.
> - **No command-line requirement** — Ordinary configuration can be managed through the graphical interface.
> - **Transparent development** — Bugs and compatibility problems can be reported through the project's issue tracker.
> 
> ### Reporting Bugs and Compatibility Issues
> 
> If an application does not display the expected backdrop:
> 
> 1. Open an issue with the affected application's name.
> 2. Include your Windows version and build number.
> 3. Describe the selected backdrop and configuration rules.
> 4. Explain the behavior you expected and what actually happened.
> 5. Include screenshots or relevant diagnostic information when appropriate.
> 
> Please distinguish application-specific rendering limitations from configuration problems. The utility requests Windows effects but cannot guarantee that every third-party application will render them correctly.
> 
> ## ❓ Frequently Asked Questions
> 
> ### Does this work with traditional Win32 applications?
> 
> Yes. The application is designed to request modern Windows backdrop effects for compatible Win32 desktop application windows.
> 
> ### Can I enable Mica on every Windows application?
> 
> Not necessarily. Compatibility depends on the target application's window implementation and how it handles Windows composition and non-client areas.
> 
> ### What is the difference between Mica and Acrylic?
> 
> - **Mica** is a subtle backdrop material designed to create a layered, integrated Windows appearance.
> - **Acrylic** provides a more translucent visual treatment.
> 
> Both are Windows visual materials, but their rendering and availability depend on the Windows environment.
> 
> ### Does this replace the Windows theme?
> 
> No. It complements Windows personalization by configuring supported backdrop effects for individual desktop application windows.
> 
> ### Does the application draw transparency effects itself?
> 
> No. It requests supported visual attributes from Windows. Desktop Window Manager and the target application are responsible for the actual rendering.
> 
> ### Is programming knowledge required?
> 
> No. The graphical interface is intended for users who want to customize their Windows desktop without writing scripts or application code.
> 
> ### Is it free?
> 
> Yes. This is a free, open-source Windows desktop customization project distributed under the MIT License.
> 
> ## 🛠️ Technology
> 
> The project focuses on Windows desktop integration and modern Windows visual design.
> 
> - **Operating system:** Windows 11
> - **Application compatibility:** Supported Win32 desktop applications
> - **Backdrop integration:** Windows Desktop Window Manager
> - **Windows API:** `DwmSetWindowAttribute`
> - **Configuration:** Graphical interface and appl

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/Leaf82770/windows-mica-backdrop-customizer)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "Leaf82770--windows-mica-backdrop-customizer"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "C#" AND file.name != "Leaf82770--windows-mica-backdrop-customizer" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "Leaf82770--windows-mica-backdrop-customizer"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "Leaf82770--windows-mica-backdrop-customizer" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "Leaf82770" AND file.name != "Leaf82770--windows-mica-backdrop-customizer"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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
> const me = dv.page("Repos/Leaf82770--windows-mica-backdrop-customizer");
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

> **2026-11-30** — 首次收錄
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

- [[2026-12-01|2026-12-01]] — 再次上榜，2.1k stars
- [[2026-11-30|2026-11-30]] — 首次收錄，1.9k stars
