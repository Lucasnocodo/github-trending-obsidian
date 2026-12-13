---
repo: skuza-oss/vodka
url: https://github.com/skuza-oss/vodka
owner: skuza-oss
owner_type: User
language: HLSL
license: GPL-3.0
description: "VODKA — high-performance Windows D3D12 Xbox Series compatibility layer and desktop launcher by skuza. Community: https://fluxer.gg/KWtkSeP9"
homepage: ""
stars: 7133
stars_per_day: 1189
forks: 723
open_issues: 1047
created: 2026-12-06
pushed_at: 2026-12-12
first_seen: 2026-12-11
week: "2026-W50"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.5.5"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-11
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2026-12-16"
contributor_count: 4
engagement: "medium"
issue_close_rate: 28
repo_size_kb: 19077
readme_length: 9665
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-11"
star_history: "2026-12-11:2793,2026-12-12:4848,2026-12-13:7133"
tags:
  - github
  - "category/other"
  - "lang/hlsl"
aliases:
  - "vodka"
  - "skuza-oss/vodka"
---

# vodka

**2.8k** stars · **698** stars/天 · 建立 4 天前 · HLSL · GPL-3.0

```dataviewjs
const me = dv.page("Repos/skuza-oss--vodka");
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

`v0.5.5`

> [!summary] 一句話摘要
> VODKA — high-performance Windows D3D12 Xbox Series compatibility layer and desktop launcher by skuza. Community: https://fluxer.gg/KWtkSeP9

## 專案簡介

VODKA — high-performance Windows D3D12 Xbox Series compatibility layer and desktop launcher by skuza. Community: https://fluxer.gg/KWtkSeP9

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/skuza-oss--vodka");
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
> const me = dv.page("Repos/skuza-oss--vodka");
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
| Forks | 236 |
| Open Issues | 324 |
| Issue 解決率 | 28% (128 closed) |
| 最後推送 | 2026-12-11 |
| 建立日期 | 2026-12-06 |
| Repo 大小 | 18.6 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/skuza-oss/vodka) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "HLSL" : 78
>     "Rust" : 21
>     "C++" : 1
>     "TypeScript" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@skuza-oss](https://github.com/skuza-oss) | 99 |
> | [@endcerro](https://github.com/endcerro) | 3 |
> | [@SixEyedVixen](https://github.com/SixEyedVixen) | 2 |
> | [@troyhayes](https://github.com/troyhayes) | 1 |

**最新版本**：v0.5.5 — VODKA v0.5.5 — Warm Pipeline Manifest, Red Smoke Fix, RR Moiré Fix, 16:10 & Languages (2026-12-11)

> [!info]- Release Notes
> > **First launch after upgrading (~5–7 min one-time, >92% cache preserved):** Fixing the `narrow_guarded_selects` shader compiler bug triggers a one-time CPU DXIL re-translation and recompiles only the ~5% of pipelines (`~5,520` of `107,356`) whose DXIL actually changed — **over 92% of your existing D3D12 pipeline blobs remain cached on disk**. Every launch after that uses the new **Warm Pipeline Manifest** (`warm-manifest-v1.bin`) and completes startup in **~10 seconds**.  ### Startup Speed & Pipeline Caching - **Near-instant warm launches via `warm-manifest-v1.bin` (ported from `larpcity/larp`):**   - Persists a validated mapping from title pipeline keys to on-disk blob hashes, skipping ~97% of already-cached graphics pipelines (`~104,665` of `107,356` in ~70 ms) without re-translating shaders or rebuilding host descriptions (`LARP_WARM_MANIFEST=0|1|verify`, default on). - **Hide "Compiling pipelines" banner option (#223):**   - Added **Hide Compiling Pipelines Banner** in **Settings → Graphics** (`LARP_HIDE_PIPELINE_BANNER=1`) to hide the top-of-screen progress bar while background compilation continues.  ### Visual & Shader Fixes - **Fixed red/orange smoke & explosions at night and indoors (#222 — huge credit to Heyguys34 for isolating `6a17862db2c70793` and the `FOLD` pass):**   - Fixed a live-arm corruption bug in `narrow_guarded_selects()` (`opt.rs`) where dead `select` instructions (`uses == 0`) mutated operands shared with live arms during the backward pass, strippin
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-10 ~ 2026-12-11）
> **活躍天數** 2 天 · **最新 commit** v0.5.5: warm pipeline manifest, red smoke fix, RR moire fix, XeSS ini fix, 16:10, languages & launch

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#97](https://github.com/skuza-oss/vodka/issues/97) | WARNING: Don't run PowerShell commands from issue comments ( `bug` | 7 | 1 |
> | [#147](https://github.com/skuza-oss/vodka/issues/147) | Linux/Proton version? `enhancement` | 5 | 0 |
> | [#243](https://github.com/skuza-oss/vodka/issues/243) | [Feature]: GTX 16 / DXR 1.0 preset + streaming memory lend d | 4 | 4 |
> | [#224](https://github.com/skuza-oss/vodka/issues/224) | v0.5.2: smooth for ~5 min, then massive stutter and keeps gr `bug` | 3 | 4 |
> | [#104](https://github.com/skuza-oss/vodka/issues/104) | Request: Simplified Chinese localization across launcher, F1 `enhancement` | 3 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # VODKA
> 
> **[💬 Join VODKA on Fluxer](https://fluxer.gg/KWtkSeP9)** · **[☕ Support on Ko-fi](https://ko-fi.com/skuza)**
> 
> VODKA (by **skuza**) is a high-performance standalone Windows x64 fork of `larp`, an Xbox Series compatibility layer. It runs the title from a copy you supply and focuses on pushing rendered frame rates, VRAM stability, and effortless PC setup.
> 
> **This repository and its release ZIP contain no original game files, game code, game assets, saves, caches, or proprietary SDK binaries.** Supply your own copy of the Xbox Series title. The project is independent of the game's developer and publisher. The layer uses replacement HLSL written by hand or adapted from the layer's own shader translation output. See `shaders/replace/README.md` in the source tree.
> 
> 
> ## Quick start
> 
> Download `vodka-win64.zip` and `SHA256SUMS.txt` from the same release. Compare the listed hash with the output of `Get-FileHash -Algorithm SHA256 .\vodka-win64.zip`, then extract the ZIP to a writable folder outside your game directory.
> 
> 
> ### PC Setup
> 
> The launcher's **PC Setup** page (opened once on first start) checks the usual causes of crashes and low frame rates: pagefile, NVIDIA shader cache profile, which GPU runs `vodka.exe` on PCs with two GPUs, hardware-accelerated GPU scheduling, driver version, game files, controller remappers, overlays, RAM and disk space, plus settings for your card's VRAM. **Apply all recommended** fixes them in one go (pagefile and GPU scheduling ask for administrator approval and a restart). Coming from LarpCity? The same page finds your LarpCity saves and imports them, backing up VODKA's own saves first.
> 
> 
> ### VODKA v0.4.0 vs LarpCity `v1.2.6-rc.2` (Back-to-Back Warm Runs, `-NoCardTimes`)
> 
> | Benchmark | **VODKA v0.4.0** | LarpCity `v1.2.6-rc.2` (`06c7b857`) | Gain |
> | --- | ---: | ---: | ---: |
> | **City — Median (120 s open world)** | **`30.4 fps`** (`33.0 ms`) | `25.4 fps` (`39.4 ms`) | **+19.7%** (`+5.0 fps` / `-6.4 ms`) |
> | **City — Matched Draws (`8.4k–9.1k`)** | **`29.8 fps`** | `26.0 fps` | **+14.6%** (`+3.8 fps`) |
> | **City — 1% Low (p99 frametime)** | **`23.4 fps`** (`42.8 ms`) | `20.4 fps` (`49.1 ms`) | **+14.7%** (`+3.0 fps`) |
> | **City — CPU Frame Prep** | **`3.9 ms`** | `6.3 ms` | **-38.1%** (`-2.4 ms`) |
> | **Prologue — Median (best of 2 `rc.2`)** | **`47.0 fps`** | `43.2 fps` | **+8.8%** (`+3.8 fps`) |
> | **Prologue — 1% Low (p99 frametime)** | **`36.2 fps`** | `33.0 fps` | **+9.7%** (`+3.2 fps`) |
> | **Prologue — Peak VRAM** | **`6,122 MB`** | `6,414 MB` | **-292 MB** |
> 
> 
> ## Community & support
> 
> - Chat, help and news: [VODKA on Fluxer](https://fluxer.gg/KWtkSeP9)
> - Support development: [Ko-fi](https://ko-fi.com/skuza)
> - Mirror (code and releases, used by the launcher when GitHub is down): [git.gtahub.st/skuza/vodka](https://git.gtahub.st/skuza/vodka)
> 
> 
> ## Requirements
> 
> - **An NVIDIA GeForce RTX card.** VODKA is built and tested on NVIDIA only. AMD and Intel cards are not supported: AMD cards often crash in the driver's shader compiler. On AMD, use [LarpCity's AMD build](https://github.com/larpcity/larp/releases).
> - Windows 10 or 11 x64 and an x86-64-v3 CPU with AVX2.
> - A Direct3D 12 GPU and driver with Shader Model 6.6, Resource Binding Tier 3 for direct descriptor indexing, and support for 32-lane waves. Hardware ray tracing requires DXR. The benchmark below used an RTX 3070 and the Series S preset. Other GPUs, drivers, and the Series X preset may behave differently. [Direct3D 12 descriptor indexing requirements](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_6_DynamicResources.html#device-capability).
> - Microsoft Direct3D 12 Agility SDK 1.620.2 beside the executable. The downloader also offers DLSS, FidelityFX, Streamline, and SDL3 for the features you use.
> 
> 
> ### GUI launcher
> 
> Keep `vodka-launcher.exe` beside `vodka.exe` and open it. Point it to your game folder, install the verified runtimes (including NVIDIA Streamline and built-in **MFG-Unlocker** for RTX 20/30/40 DLSS Frame Generation), customize your theme in **Settings → Game & Paths** (synced live to the in-game `F9` performance HUD, `F10` menu, and Compiling Pipelines banner via `LARP_OVERLAY_THEME`), remap controls in **Settings → Keybinds**, adjust your quick graphics settings on the Play screen, and hit **Play**. Settings auto-save directly to `settings.ini` and the launcher config, and the launcher automatically checks GitHub Releases for SHA-256-verified updates. The launcher uses Microsoft Edge WebView2.
> 
> 
> ### Command line
> 
> Open PowerShell in the extracted folder. This example downloads the Direct3D runtime, DLSS, Streamline, MFG-Unlocker (for RTX 20/30/40 DLSS Frame Generation), FidelityFX, and SDL3. Use `-Components D3D12` for the Direct3D runtime alone. The downloader verifies pinned SHA-256 digests and saves upstream license terms beside them.
> 
> ```powershell
> .\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
> $env:LARP_DLSS_PATH = Join-Path $PWD.Path 'dlss'
> $env:LARP_STREAMLINE_DIR = Join-Path $PWD.Path 'streamline'
> $env:LARP_MFG_UNLOCKER = Join-Path $PWD.Path 'mfg\MFGUnlocker.dll'
> $env:LARP_FSR_PATH = Join-Path $PWD.Path 'fsr'
> $env:LARP_RESOLUTION = '1920x1080'
> $env:LARP_FRAME_RATE = '60'
> .\vodka.exe run 'F:\Games\Xbox Series Title\game_scarlett_master.exe' --execute --console series-s
> ```
> 
> Run `.\vodka.exe config` to see the active data and cache paths. On Windows they default to `%LOCALAPPDATA%\larp\data` and `%LOCALAPPDATA%\larp\cache`. Set `LARP_DATA_DIR` and `LARP_CACHE_DIR` to use other locations outside the source checkout.
> 
> 
> ### Native DLSS Frame Generation on RTX 20/30/40/50 (Built-in MFG-Unlocker)
> 
> On NVIDIA RTX GPUs (including RTX 20/30/40 series), the launcher integrates [Universal MFG-Unlocker v1.7.3](https://github.com/dashdogy/MFG-Unlocker) directly alongside NVIDIA Streamline so you get **native DLSS Frame Generation (2×–4×) + NVIDIA Reflex** with much higher visual quality than FSR Frame Generation:
> 
> ```ini
> upscaler = dlss
> upscaler_mode = quality
> frame_generator = dlss
> frame_generation = 2x
> reflex = on
> ```
> 
> `upscaler_mode` takes `native` (DLAA: full resolution, Series X only), `ultra quality`, `quality`, `balanced`, `performance` or `ultra performance`.
> 
> FSR is also available for both upscaler and frame generator (`frame_generator = fsr`, `frame_generation = 2x`). The benchmark figures below count native rendered frames with frame generation disabled.
> 
> 
> ### Mods
> 
> `.dll` and `.asi` mods in a `mods` folder beside `vodka.exe` load before the game starts (ported from LarpCity). `.asi` files beside ViceHook (`vicehook.dll`) are left to it. `LARP_MODS_DIR` adds another folder, `LARP_NO_MODS=1` turns loading off. Mods run with full access to your PC: only use ones you trust.
> 
> 
> ### Ultrawide (built-in VI-Ultrawide)
> 
> Turn on **Ultrawide** in the launcher's Graphics page (or set `LARP_ULTRAWIDE=1`) to play at your monitor's own resolution: 21:9, 32:9 or any other shape, with the HUD and menus laid out for it and the loading art fitted. It is [VI-Ultrawide](https://github.com/outcome/VI-Ultrawide) by **outcome**, built into `vodka.exe` (no `dxgi.dll` needed). Its options (a fixed `res_x`/`res_y` instead of the monitor's, `fov_scale`, `hud_scale`, `disable_upscaling`, ...) are in `ultrawide\uw-options.ini` beside `vodka.exe`, created on the first start with it on. Off by default; 16:9 players need nothing.
> 
> **16:10 monitors:** pick a 16:10 size in the launcher's Resolution list (3840x2400, 2560x1600, 1920x1200, 1680x1050 or 1280x800), or set `LARP_RESOLUTION` to one. The title's own mode list is 16:9 only, so these sizes start VI-Ultrawide's resolution, aspect and UI patches at the size you picked, with or without the Ultrawide toggle. `uw-options.ini` is not used with a 16:10 Resolution; VODKA sizes the back buffers and memory pools for the 16:10 output itself. Going back to a 16:9 size or Auto later is fine: a 16:10 size the game saved is put back to the 16:9 size inside it when the patches are not on.
> 
> 
> ### Nativ

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/skuza-oss/vodka)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "skuza-oss--vodka"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "HLSL" AND file.name != "skuza-oss--vodka" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "skuza-oss--vodka"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/skuza-oss--vodka");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "skuza-oss--vodka" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "skuza-oss" AND file.name != "skuza-oss--vodka"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/skuza-oss--vodka");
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
> const me = dv.page("Repos/skuza-oss--vodka");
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
> const me = dv.page("Repos/skuza-oss--vodka");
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
> const me = dv.page("Repos/skuza-oss--vodka");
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
> const me = dv.page("Repos/skuza-oss--vodka");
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

> **2026-12-11** — 首次收錄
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

- [[2026-12-13|2026-12-13]] — 再次上榜，7.1k stars
- [[2026-12-12|2026-12-12]] — 再次上榜，4.8k stars
- [[2026-12-11|2026-12-11]] — 首次收錄，2.8k stars
