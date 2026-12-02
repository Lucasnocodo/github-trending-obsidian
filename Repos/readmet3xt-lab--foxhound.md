---
repo: readmet3xt-lab/foxhound
url: https://github.com/readmet3xt-lab/foxhound
owner: readmet3xt-lab
owner_type: User
language: Rust
license: GPL-3.0
description: "Xbox Series compatibility-layer fork tuned for NVIDIA RTX: DLSS Super Resolution and Frame Generation, native 1440p on the Series X profile, fewer stalls. Bring your own copy of the title."
homepage: ""
stars: 3238
stars_per_day: 540
forks: 486
open_issues: 322
created: 2026-11-26
pushed_at: 2026-12-02
first_seen: 2026-12-01
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.8.2"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-01
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 2
next_review: "2026-12-05"
contributor_count: 5
engagement: "medium"
issue_close_rate: 10
repo_size_kb: 2161
readme_length: 9956
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-01"
star_history: "2026-12-01:2496,2026-12-02:3238"
tags:
  - github
  - "category/other"
  - "lang/rust"
aliases:
  - "foxhound"
  - "readmet3xt-lab/foxhound"
---

# foxhound

**2.5k** stars · **624** stars/天 · 建立 4 天前 · Rust · GPL-3.0

```dataviewjs
const me = dv.page("Repos/readmet3xt-lab--foxhound");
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

`v0.8.2`

> [!summary] 一句話摘要
> Xbox Series compatibility-layer fork tuned for NVIDIA RTX: DLSS Super Resolution and Frame Generation, native 1440p on the Series X profile, fewer stalls. Bring your own copy of the title.

## 專案簡介

Xbox Series compatibility-layer fork tuned for NVIDIA RTX: DLSS Super Resolution and Frame Generation, native 1440p on the Series X profile, fewer stalls. Bring your own copy of the title.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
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
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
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
| Forks | 362 |
| Open Issues | 244 |
| Issue 解決率 | 10% (28 closed) |
| 最後推送 | 2026-12-01 |
| 建立日期 | 2026-11-26 |
| Repo 大小 | 2.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/readmet3xt-lab/foxhound) |

> [!info]- 主要依賴
> `Cargo.toml` 中的核心套件：
> `resolver` `members` `exclude` `version` `edition` `rust-version` `license` `publish` `victory-core` `victory-pe` `victory-loader` `victory-hle` `victory-gpu` `victory-shader` `victory-formats`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Rust" : 98
>     "C#" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@readmet3xt-lab](https://github.com/readmet3xt-lab) | 54 |
> | [@Yoshi-233](https://github.com/Yoshi-233) | 5 |
> | [@mgrein](https://github.com/mgrein) | 2 |
> | [@kibagami-nc](https://github.com/kibagami-nc) | 2 |
> | [@davidvalorwork](https://github.com/davidvalorwork) | 1 |

**最新版本**：v0.8.2 — FoxHound v0.8.2 (2026-11-30)

> [!info]- Release Notes
> Unzip `foxhound-windows-x64.zip` over v0.8.1 (or anywhere new) and start `Foxhound.exe`. Nothing of the game or of NVIDIA is in it.
> 
> **The first start translates the shaders once more** (a few minutes on the loading screen): the translator changed.
> 
> ## What is new since v0.8.1
> 
> - **Heavy lighting runs much faster on NVIDIA cards.** Four kinds of the console's float instructions (max, min, median of three, and its "0 times anything is 0" multiply) are now written as the card's own instructions where they give the console's results to the bit (checked on the card, underflows and NaNs included). In replays of a night city frame the game's GPU work took 8 to 10 ms less when the card was near its memory limit, as 8 and 12 GB cards are: the volumetric light pass 5.0 to 1.2 ms, the tiled lighting 4.1 to 0.2 ms. `VICTORY_HOST_FLOAT=0` turns it off.
> - **Water without dark blocks** on NVIDIA cards: every tile of the water's lighting is lit.
> - **Ground next to water** drawn from the right terrain pages (the terrain's page table now reaches the card).
> - **GPU particle emitters** that were dropped now translate.
> - **Less GPU time for our own change checks:** one pass per resource instead of one per range (port of VIctory-NVIDIA 330d1c27, by Ethan Anderson).
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-01 ~ 2026-12-01）
> **活躍天數** 1 天 · **最新 commit** Ray-tracing notes and four comments name programs by role and no place

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#144](https://github.com/readmet3xt-lab/foxhound/issues/144) | [v0.8.2] (false) positive on virus scanner(s) | 12 | 1 |
> | [#82](https://github.com/readmet3xt-lab/foxhound/issues/82) | MFG unlocker would be nice | 6 | 7 |
> | [#330](https://github.com/readmet3xt-lab/foxhound/issues/330) | its bad | 5 | 1 |
> | [#170](https://github.com/readmet3xt-lab/foxhound/issues/170) | Add an option to show FPS and other statistics | 5 | 0 |
> | [#186](https://github.com/readmet3xt-lab/foxhound/issues/186) | Wont go into game with DLSSS enabled | 4 | 2 |

## README 摘錄

> [!info]- 展開查看原文 README
> # foxhound
> 
> A fork of an open-source compatibility layer (see *Credits*) that runs an Xbox Series title
> natively on Windows from files **you** supply. foxhound is tuned for **NVIDIA RTX** GPUs: DLSS Super Resolution and
> DLSS Frame Generation in place of the title's own upscaling, the Series X profile at a native 2560x1440, and fewer
> stalls at scene cuts.
> 
> > **This repository contains no game files, code or assets.** You need your own legally obtained copy of the
> > title. foxhound is not affiliated with or endorsed by the title's developer or publisher, Microsoft/Xbox,
> > NVIDIA or AMD. Official downloads come only from this repository's
> > [Releases](https://github.com/readmet3xt-lab/foxhound/releases); bundles elsewhere that include game files are
> > not ours. See [What is and is not here](#what-is-and-is-not-here) and [docs/asset-policy.md](docs/asset-policy.md).
> 
> 
> ## Quick start: the ready-made program
> 
> No tools, no build, no AI assistant. You need your own copy of the title and about 10 minutes.
> 
> 1. Download `foxhound-windows-x64.zip` from the [latest release](https://github.com/readmet3xt-lab/foxhound/releases)
>    and unpack it anywhere. It holds `Foxhound.exe` (the launcher), `victory.exe` (the layer), a README and the
>    licence. Nothing of the title and nothing of NVIDIA's is in it.
> 2. Start `Foxhound.exe`. Windows may warn about an unknown publisher (the programs are not signed): "More info",
>    then "Run anyway". The release notes give each file's SHA-256, and you can build both programs yourself
>    (below).
> 3. The first start asks once for **the folder that holds your copy of the title** (the folder with its `.exe`;
>    the folder above it is found too) and puts a shortcut "Foxhound" on the desktop.
> 4. Choose your settings and press **Play**:
> 
>    | Setting | Choices |
>    |---|---|
>    | Resolution | 1080p class (Series S profile: lightest), 1440p (Series X profile, the tested one), 3440x1440 ultrawide (Series X profile, one display), 4K (Series X profile) |
>    | DLSS | Off, DLAA, Quality, Balanced, Performance (NVIDIA; needs the Streamline folder, see *Set up*) |
>    | Frame Generation | Off / On (RTX 40 or later, with DLSS) |
>    | Display | Fullscreen (borderless), borderless window, window with a title bar |
>    | VRAM limit | Auto (what Windows reports for your card), 6 to 24 GB |
>    | Texture loading | Auto, all detail loaded (12 GB or more), detail on demand (less VRAM, can blur) |
>    | Dark areas | how much of the indirect-light estimate is used (ray tracing is off) |
>    | Frame rate | 30 fps (the title's own), 40, 60 (see *What frame rate will I get?*) |
>    | Process priority, Log, further switches | as named |
>    | Layer build | Release, or Diagnostics if you built `victory-diag.exe` and put it beside the launcher: F2 then saves the frame being drawn for a bug hunt |
> 
>    **DLSS and Frame Generation are greyed out** until the launcher knows where NVIDIA's Streamline SDK is.
>    NVIDIA's licence does not let us ship it, so you download it once: `streamline-sdk-v2.14.16.zip` from
>    , unpack it anywhere, then in the launcher window press the
>    button in the **Streamline folder** row and choose the unpacked folder (or its `bin\x64`, which holds
>    `sl.interposer.dll`). A folder named `streamline` beside `Foxhound.exe` is found without asking. No other
>    DLL is needed.
> 
> 5. Behind a loading screen the launcher translates the title's shaders (2 to 5 minutes, once per version of
>    foxhound) and compiles the pipelines earlier runs asked for (seconds; minutes after an update of foxhound or
>    of the graphics driver). Then the game starts.
> 6. While playing, **F1** opens the settings. Each one says whether it takes effect "at once" or "after restart";
>    "Restart the game" and "Quit the game" are in the same menu.
> 
> **The very first run is slow, once.** A scene shown for the first time on your PC compiles its pipelines while
> you play: for about a minute each the picture runs at a few frames a second and objects (faces too) are missing.
> Every pipeline is written down; from the second start on the launcher compiles them all on the loading screen.
> The list cannot be shipped: it is made from your copy of the title.
> 
> 
> ### Build it yourself instead
> 
> You need about 30 minutes and 10 GB of free disk space.
> 
> 1. **Install the tools** (once). In a PowerShell window:
> 
>    ```powershell
>    winget install Git.Git
>    winget install Rustlang.Rustup
>    winget install Microsoft.VisualStudio.2022.BuildTools --override "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive"
>    ```
> 
>    Close the window and open a new one, so that `git` and `cargo` are found.
> 
> 2. **Get foxhound and build the release folder** (10-15 minutes the first time):
> 
>    ```powershell
>    git clone https://github.com/readmet3xt-lab/foxhound
>    cd foxhound
>    .\scripts\build-launcher.ps1 -Package
>    ```
> 
>    If PowerShell answers that running scripts is disabled, allow your own scripts once with
>    `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` and start again. The folder
>    `target\foxhound-windows-x64` is what the release's .zip holds: start `Foxhound.exe` in it.
> 
> Without the launcher: `cargo build --release --locked -p victory`, then `scripts\play-foxhound.ps1 -Exe ` (see *Run*).
> 
> 
> ## What you need
> 
> - **Windows 11 or Windows 10** (x64), a CPU with AVX2, 32 GB of RAM or more, an SSD. Windows 10's own Direct3D 12
>   lacks the Shader Model 6.6 descriptor heaps that every translated shader uses. There `victory.exe` loads
>   Microsoft's newer runtime (the D3D12 Agility SDK) from a `D3D12` folder beside it: `scripts\get-d3d12.ps1 -Dir
>   ` fetches it from nuget.org and keeps it only when Microsoft signed it
>   (`build-launcher.ps1 -Package` puts `agility\D3D12` into the release folder). On Windows 10 without it the
>   launcher offers to fetch it before the first start; without the folder the program says so and stops. Tested on
>   Windows 10 22H2.
> - **RAM and page file together at least 52 GB**, or a page file whose size Windows manages (the default). While
>   the game runs the test PC commits about 48 GB in all; past Windows' limit the title stops ("Failed to
>   allocate ..."). The launcher warns before Play when the page file is off or too small, and says how to fix it.
> - An NVIDIA GeForce RTX GPU with a recent driver for DLSS (RTX 40 or later for Frame Generation, with
>   hardware-accelerated GPU scheduling on). Any Direct3D 12 GPU with shader model 6.6 and mesh shaders runs the
>   layer without DLSS.
> - **Your own copy** of the title's supported Xbox Series build (its folder).
>   Other builds may start, but the image patches (1440p output, FidelityFX path, frame rate) check every byte
>   they change and leave a differing build alone.
> - [Rust](https://rustup.rs) (the toolchain is pinned in `rust-toolchain.toml`; rustup fetches it), and the
>   **Visual Studio Build Tools** with "Desktop development with C++" (MSVC and a Windows SDK).
> - For DLSS: NVIDIA's **Streamline SDK** (below). You download it yourself; nothing of NVIDIA's is in this
>   repository.
> 
> 
> ## Build
> 
> ```powershell
> git clone https://github.com/readmet3xt-lab/foxhound
> cd foxhound
> cargo build --release --locked -p victory
> ```
> 
> The diagnostics build (frame timelines, captures, GPU timing) is optional:
> `cargo build --locked --profile diag -p victory --features diagnostics`.
> 
> 
> ## Set up
> 
> 1. **Point it at your copy.** Copy `victory.example.toml` to `victory.toml` (git-ignored) and set `game_dir` to
>    your copy's folder. Keep your files **outside** this repository; the tools refuse otherwise.
> 
>    ```toml
>    [paths]
>    game_dir = 'D:\Games\MyCopy'
>    ```
> 
> 2. **DLSS (optional, recommended on RTX).** Download the Streamline SDK release from
>     (tested: `streamline-sdk-v2.14.16.zip`; it comes under
>    NVIDIA's RTX SDK license, which you accept yourself), unpack it **outside** the repository, and point foxhound
>    at its `bin\x64` folder:
> 
>    ```powershell
>    [Environment]::SetEnvironmentVariable('VICTORY_STREAMLINE_DIR', 'D:\sdk\str

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/readmet3xt-lab/foxhound)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "readmet3xt-lab--foxhound"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "readmet3xt-lab--foxhound" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "readmet3xt-lab--foxhound"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "readmet3xt-lab--foxhound" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "readmet3xt-lab" AND file.name != "readmet3xt-lab--foxhound"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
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
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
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
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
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
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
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
> const me = dv.page("Repos/readmet3xt-lab--foxhound");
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

> **2026-12-01** — 首次收錄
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

- [[2026-12-02|2026-12-02]] — 再次上榜，3.2k stars
- [[2026-12-01|2026-12-01]] — 首次收錄，2.5k stars
