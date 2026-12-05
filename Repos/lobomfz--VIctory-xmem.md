---
repo: lobomfz/VIctory-xmem
url: https://github.com/lobomfz/VIctory-xmem
owner: lobomfz
owner_type: User
language: Rust
license: GPL-3.0
description: ""
homepage: ""
stars: 2147
stars_per_day: 307
forks: 516
open_issues: 282
created: 2026-11-28
pushed_at: 2026-12-05
first_seen: 2026-12-04
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: ""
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
appearances: 2
next_review: "2026-12-08"
contributor_count: 5
engagement: "medium"
issue_close_rate: 23
repo_size_kb: 2910
readme_length: 9684
bus_factor: 1
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-04"
star_history: "2026-12-04:1870,2026-12-05:2147"
tags:
  - github
  - "category/other"
  - "lang/rust"
aliases:
  - "VIctory-xmem"
  - "lobomfz/VIctory-xmem"
---

# VIctory-xmem

**1.9k** stars · **374** stars/天 · 建立 5 天前 · Rust · GPL-3.0

```dataviewjs
const me = dv.page("Repos/lobomfz--VIctory-xmem");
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

> [!summary] 一句話摘要
> No description

## 專案簡介

No description available.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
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
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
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
| Forks | 427 |
| Open Issues | 184 |
| Issue 解決率 | 23% (54 closed) |
| 最後推送 | 2026-12-04 |
| 建立日期 | 2026-11-28 |
| Repo 大小 | 2.8 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/lobomfz/VIctory-xmem) |

> [!info]- 主要依賴
> `Cargo.toml` 中的核心套件：
> `resolver` `members` `exclude` `version` `edition` `rust-version` `license` `publish` `victory-core` `victory-pe` `victory-loader` `victory-hle` `victory-gpu` `victory-shader` `victory-formats`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Rust" : 99
>     "Shell" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@goldfishdev](https://github.com/goldfishdev) | 148 |
> | [@tommiehansen](https://github.com/tommiehansen) | 33 |
> | [@lobomfz](https://github.com/lobomfz) | 29 |
> | [@Bushyon](https://github.com/Bushyon) | 21 |
> | [@prinzjo](https://github.com/prinzjo) | 17 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-03 ~ 2026-12-04）
> **活躍天數** 2 天 · **最新 commit** popwatch: count mismatched placed-texture aliases

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#152](https://github.com/lobomfz/VIctory-xmem/issues/152) | Create a mirror of this repo (in case of potential problems) | 3 | 1 |
> | [#331](https://github.com/lobomfz/VIctory-xmem/issues/331) | Texture flickering | 2 | 6 |
> | [#281](https://github.com/lobomfz/VIctory-xmem/issues/281) | RX 6950 XT on Proton: one residency strike feels smoother wh | 2 | 0 |
> | [#12](https://github.com/lobomfz/VIctory-xmem/issues/12) | RDNA 3 (RX 7900 XTX): 0x80000003 at +0x19f4f58, frame 0 Syst | 2 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # VIctory xmem
> 
> [VIctory](https://github.com/Marvisak/VIctory) on Linux with an AMD card.
> A patched RADV maps the title's memory straight into the GPU, the way the
> console shares it, so nothing is copied back and forth every frame.
> 
> This repository contains source code only. Use only a lawfully obtained copy of
> the game; the project does not help obtain it and does not support unlawfully
> obtained copies.
> 
> **Status:** VIctory xmem is maintained. A rewrite is being developed in a
> separate private repository.
> 
> 
> ## Quick start
> 
> ```sh
> ./setup.sh
> ./run.sh shaders
> ./run.sh play
> ```
> 
> - The first run asks for your game folder and writes `run.conf`. You can instead
>   set `GAME=/path/to/your/dump` in it.
> - The first `play` opens the game once to learn its pipelines: it presses
>   Enter by itself, closes, prepares them all and opens again. Leave it alone
>   until then: several minutes and roughly 8 GiB of cache (empirical). If
>   interrupted, run `play` again to resume.
> - With `VICTORY_WARM=0`, the game opens at once and builds pipelines at first
>   use: missing geometry and stutter at first, improving as the cache fills.
> 
> 
> ## Configuration
> 
> Put settings in `run.conf`, or after the mode:
> 
> ```sh
> ./run.sh play VICTORY_PRESET=medium
> ```
> 
> > **`VICTORY_*` variables set before `./run.sh` are cleared.** Put them after the
> > mode instead.
> 
> Precedence, from lowest to highest:
> 
> 1. Preset files
> 2. `run.conf`
> 3. `NAME=value` arguments after the mode
> 
> `F1` opens the in-game menu. It is on by default; `VICTORY_MENU=0` disables it.
> In it, `F10` saves and restarts the game.
> The menu edits `run.conf` directly, keeps comments and unknown lines, and saves
> at once. Changes apply at the next start, except `VICTORY_PANEL`, which applies
> immediately. Choosing a preset writes its name and clears explicit overrides
> for the settings it owns; preset values are not copied into the file. An
> existing `local/menu.conf` is migrated once, with a backup at
> `local/run.conf.before-menu`.
> 
> > Settings without an explicit choices list only cycle `0|1` in the menu,
> > including numeric ones. Edit `run.conf` for other values.
> 
> 
> ## Benchmark
> 
> ```sh
> ./run.sh play VICTORY_BENCH=rt
> ./run.sh play VICTORY_BENCH=nort
> ```
> 
> `rt` runs with ray tracing on, `nort` with it off. `VICTORY_BENCH_MINUTES` sets
> the length: 1 to 240, default 5. The run uses Series X, FSR 4 Quality to
> 3840x2160, no frame generation, intro skipped and the full panel.
> The `F1` menu's benchmark rows start the same run.
> 
> Enter (and the first controller's A) is pressed once a second from 5 to 65
> seconds. The game closes after the requested time. For runs of 2 minutes or
> more, stats leave out the first 60 seconds.
> 
> `screenshot.png`, `bench_stats.txt` and `bench_results.txt` are saved under
> `local/benchmark/-rt|nort/`. Reported figures are average, slowest and
> quickest whole second, 1% low, peak video memory and working set; no frame-time
> log is made. The game restarts with your settings; a crash also writes results
> and restarts. Uploading to the [PortWatch](https://portwatch-vi.xyz/lab/#report)
> form is manual.
> 
> 
> ## Requirements
> 
> Linux and an AMD GPU. `setup.sh` names missing tools and Mesas dependencies.
> The full tool and `pkg-config` lists are in [docs/BUILD.md](docs/BUILD.md).
> 
> `wine` is required when Proton is not used. Proton is auto-detected unless
> `USE_SYSTEM_WINE=1`; `PROTON=` overrides the detection.
> 
> 
> ## Build and update
> 
> `setup.sh` fetches and builds Mesa, vkd3d-proton, a patched Wine server (unless
> Proton is used), the Windows SDK and VIctory itself. `./setup.sh fsr4` is the
> optional FSR 4 step. `build.sh` builds the Windows target; `update.sh` merges
> the latest `origin/main` and rebuilds. Before merging, it backs up the title's
> saves and settings to `saves-backup/` in this checkout, keeping the newest 10
> per data directory.
> 
> See [docs/BUILD.md](docs/BUILD.md) for versions, required packages and the
> single-step rebuild commands.
> 
> 
> ## Running
> 
> | Command | Effect |
> |---|---|
> | `./run.sh shaders` | Translates every shader in `shaders.rpf` into the shader cache |
> | `./run.sh warm` | Prepares pipelines |
> | `./run.sh play` | Runs the game, preparing pipelines first unless `VICTORY_WARM=0` |
> 
> The launcher warns when GPU-accessible memory (GTT) is below 10240 MiB.
> `KEEP_FREE` leaves 8192 MiB of RAM to the system by default, or 2048 MiB on
> hosts with 18 GiB or less. Below 12288 MiB available for the game, it may swap
> and stutter. A `systemd-inhibit sleep:idle` lock is held while the game runs.
> 
> 
> ### 16 GB of RAM
> 
> The title allocates a fixed amount of memory at start: about 12 GB on Series X
> and 7.8 GB on Series S, the same on every preset. Here it is pinned RAM unless
> it is paged to the card, so presets lower detail and card memory but not this.
> It fits in 16 GB, but tightly:
> 
> - Raise the GPU's memory limit: `amdgpu.gttsize=11264 ttm.pages_limit=3145728`
>   on the kernel command line (the launcher warns below 10240 MiB).
> - Close what you can. Browsers and launchers come out of the same RAM.
> - **Series S is the more stable choice**: it fits with room to spare. It uses
>   the title's own upscaler and 1920x1080 output by default. Larger outputs stop
>   it while it starts, and render scales above 2/3 once gameplay starts.
> - **Series X needs `VICTORY_TILE_HEAP_MB=3977`.** Its streaming heap is
>   6236 MiB against Series S's 3977 MiB, and the title fills it once the world
>   loads. With Series S's size Series X fits, but it is still tighter and slower
>   than Series S, and it may stream more than the smaller heap holds. It is the
>   only profile with FSR 4 output and frame generation.
> - Frame generation and ray tracing add to memory use: turn them off first when
>   it is too tight.
> 
> 
> ### Common settings
> 
> | Setting | Default | Effect |
> |---|---|---|
> | `CONSOLE` | `series-x` | `series-x` or `series-s` |
> | `VICTORY_PRESET` | unset | `potato`, `low`, `medium`, `high`, `ultra` |
> | `VICTORY_OUTPUT` | `2560x1440` | Output size; with FSR 4, 3840x2160 unless set; Series S: 1920x1080 unless set, and no larger ([#66](https://github.com/lobomfz/VIctory-xmem/issues/66)) |
> | `VICTORY_FULLSCREEN` | unset | `1`: borderless fullscreen |
> | `VICTORY_FRAME_INTERVAL_MS` | unset | 16.667 is 60 fps, 33.333 is 30 fps, 0 is no wait |
> | `VICTORY_FSR_4K` | unset | FSR 4 (or FSR 3.1 fallback on RDNA 2/3) to the output size; requires `CONSOLE=series-x` and `./setup.sh fsr4` |
> | `VICTORY_FIDELITYFX_FRAMEGEN` | unset | AMD frame generation over FSR 4 (or FSR 3.1 fallback on RDNA 2/3) |
> | `VICTORY_BVH_BUILDER` | `1` | `0`: no ray tracing |
> | `VICTORY_CARD_PULL` | unset | `0`: CPU reads GPU memory; `1`: GPU copies; unset auto |
> | `VICTORY_PANEL` | `full` | `full`, `compact`, `fps`, `off`; `F3` hides, `Shift+F3` steps |
> | `VICTORY_LOG` | `info` | `info`, `warn`, `error`, `off` |
> | `VICTORY_KBM_PC` | unset | `1`: PC-style keyboard and mouse |
> | `VICTORY_DUALSENSE` | unset | `1`: DualSense light bar, triggers and haptics |
> | `VICTORY_DUALSHOCK` | unset | `1`: DualShock 4 light bar only |
> | `VICTORY_WARM` | unset | `0`: no pipeline preparation |
> | `KEEP_FREE` | `8192` | MiB of RAM left to the system; 2048 on hosts with 18 GiB or less |
> 
> The full reference, including ranges, defaults and diagnostics-only switches, is
> in [docs/SETTINGS.md](docs/SETTINGS.md). `run.conf.default` is the source for
> the menu: its sections, names and descriptions.
> 
> 
> ## Presets
> 
> Preset files are in `presets/`. Select one with `VICTORY_PRESET` or in the `F1`
> menu. Individual settings override it. Presets do not set the output resolution.
> 
> | Preset | Intended hardware | Ray tracing | FSR 4 |
> |---|---|---|---|
> | `potato` | 8 GB cards, slow CPUs | off | performance |
> | `low` | 8-12 GB cards | off | performance |
> | `medium` | 12-16 GB cards | off | balanced |
> | `high` | 16 GB cards | off | quality |
> | `ultra` | 16 GB+ cards | on | quality |
> 
> Every preset sets `VICTORY_FSR_4K`, which requires `CONSOLE=series-x` and
> `./setup.sh fsr4`. Exact values are in the preset files.
> 
> Measured on a 16 GB AMD GPU, 8-core AMD CPU, 32 GB RAM 

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/lobomfz/VIctory-xmem)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "lobomfz--VIctory-xmem"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "lobomfz--VIctory-xmem" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "lobomfz--VIctory-xmem"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "lobomfz--VIctory-xmem" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "lobomfz" AND file.name != "lobomfz--VIctory-xmem"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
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
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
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
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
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
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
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
> const me = dv.page("Repos/lobomfz--VIctory-xmem");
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

- [[2026-12-05|2026-12-05]] — 再次上榜，2.1k stars
- [[2026-12-04|2026-12-04]] — 首次收錄，1.9k stars
