---
repo: ACE-Music/ACE-Music-V1-Flash
url: https://github.com/ACE-Music/ACE-Music-V1-Flash
owner: ACE-Music
owner_type: Organization
language: Python
license: Apache-2.0
description: "ACE Music V1 Flash: text to whole songs on your own computer, streamed faster than they play. A looped 2B language model, a DiT and an audio decoder for MLX, PyTorch/vLLM and C++."
homepage: "https://acemusic.ai"
stars: 4165
stars_per_day: 595
forks: 272
open_issues: 57
created: 2026-12-11
pushed_at: 2026-12-18
first_seen: 2026-12-14
week: "2026-W51"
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
last_reviewed: 2026-12-14
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 5
next_review: "2026-12-21"
contributor_count: 5
engagement: "low"
issue_close_rate: 48
repo_size_kb: 6170
readme_length: 8792
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-14"
star_history: "2026-12-14:2296,2026-12-15:2659,2026-12-16:2835,2026-12-17:3438,2026-12-18:4165"
tags:
  - github
  - "category/other"
  - "lang/python"
  - org
  - "topic/llama_cpp"
  - "topic/local_ai"
  - "topic/looped_transformer"
  - "topic/mlx"
  - "topic/music_generation"
aliases:
  - "ACE-Music-V1-Flash"
  - "ACE-Music/ACE-Music-V1-Flash"
---

# ACE-Music-V1-Flash

**2.3k** stars · **765** stars/天 · 建立 3 天前 · Python · Apache-2.0

```dataviewjs
const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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

`ORG` `v0.2.0`

`llama-cpp` `local-ai` `looped-transformer` `mlx` `music-generation` `song-generation` `text-to-audio` `text-to-music` `vllm`

> [!summary] 一句話摘要
> ACE Music V1 Flash: text to whole songs on your own computer, streamed faster than they play. A looped 2B language model, a DiT and an audio decoder for MLX, PyTorch/vLLM and C++.

## 專案簡介

ACE Music V1 Flash: text to whole songs on your own computer, streamed faster than they play. A looped 2B language model, a DiT and an audio decoder for MLX, PyTorch/vLLM and C++.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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
| Forks | 185 |
| Open Issues | 34 |
| Issue 解決率 | 48% (32 closed) |
| 最後推送 | 2026-12-14 |
| 建立日期 | 2026-12-11 |
| 官方網站 | [Link](https://acemusic.ai) |
| Repo 大小 | 6.0 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/ACE-Music/ACE-Music-V1-Flash) |
| Topics | `llama-cpp` `local-ai` `looped-transformer` `mlx` `music-generation` `song-generation` `text-to-audio` `text-to-music` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Python" : 48
>     "JavaScript" : 21
>     "Rust" : 21
>     "C++" : 5
>     "CSS" : 2
>     "HTML" : 2
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@ChuxiJ](https://github.com/ChuxiJ) | 22 |
> | [@DumoeDss](https://github.com/DumoeDss) | 8 |
> | [@jundev0001](https://github.com/jundev0001) | 6 |
> | [@hegemon2](https://github.com/hegemon2) | 4 |
> | [@xushengyuan](https://github.com/xushengyuan) | 3 |

**最新版本**：v0.2.0 (2026-12-14)

> [!info]- Release Notes
> ## What's Changed
> * Let setup run when UV_PYTHON_PREFERENCE is set by @obazin in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/61
> * fix(runtime): prefer the managed runtime over an inherited conda environment by @kanalia7355 in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/67
> * fix(i18n,rtl): handle UTF-8 BOM/BiDi marks, Arabic diacritics & RTL song display by @mlubbad in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/51
> * Use torch.xpu for the audio worker's GPU calls on Intel GPUs by @hegemon2 in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/52
> * Run advanced indexing on the CPU on Intel integrated GPUs by @hegemon2 in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/53
> * Update README.md by @DumoeDss in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/74
> * Keep one copy of the audio models on Intel integrated GPUs by @hegemon2 in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/54
> * Run the audio decoder in float16 on Intel GPUs by @hegemon2 in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/55
> * Drop SSLKEYLOGFILE from model processes' environment by @DumoeDss in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/71
> * Start child programs with the system environment from an AppImage by @DumoeDss in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/75
> * Replace a failed service instead of reusing it by @DumoeDss in https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/77
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-13 ~ 2026-12-14）
> **活躍天數** 2 天 · **最新 commit** Prepare v0.2.0 (#99)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#62](https://github.com/ACE-Music/ACE-Music-V1-Flash/issues/62) | Choosing a name is a serious matter that shouldn't be ignore | 2 | 0 |
> | [#81](https://github.com/ACE-Music/ACE-Music-V1-Flash/issues/81) | Feature request: edit the language model's plan (description | 1 | 2 |
> | [#64](https://github.com/ACE-Music/ACE-Music-V1-Flash/issues/64) | RTX3060 - warm-up failed. | 1 | 0 |
> | [#56](https://github.com/ACE-Music/ACE-Music-V1-Flash/issues/56) | OOM in a 16GB VRAM card? | 1 | 2 |

## README 摘錄

> [!info]- 展開查看原文 README
> ACE Music V1 Flash
> Loop Is All You Need for SOTA Music Generation
> 
>     
>     
>     
>     
>     
>     
> 
> English · [简体中文](docs/i18n/zh/README.md) · [日本語](docs/i18n/ja/README.md) · [한국어](docs/i18n/ko/README.md)
> 
> **ACE Music v1 Flash** is the edition of ACE Music v1 trained specifically for local inference; ACE Music v1 is ranked first on [AA](https://artificialanalysis.ai/music/leaderboard/vocals). Flash combines fast inference with the highest scores for song quality and prompt adherence among the open-weight models we compared on [WSB](https://huggingface.co/datasets/m-a-p/WildSongBench) and [ASB](docs/RESULTS.md#ace-song-bench-asb). It is built on [Qwen3.5 2B](https://huggingface.co/Qwen/Qwen3.5-2B-Base) modified into a [**looped transformer**](https://arxiv.org/abs/2610.23036), and it streams whole songs on your own machine faster than they play. Open source, free, local first. If you would rather not install anything, try it online at [acemusic.ai](https://acemusic.ai/acemusic-v1-flash/).
> 
>   Models ·
>   Install ·
>   Evaluation ·
>   Architecture ·
>   Docs
> 
>   
>   
> 
>   
> 
> 
> ## Install
> 
> **Download the app.** The [latest release](https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest) has installers: `.dmg` for macOS, setup `.exe` or `.msi` for Windows, `.deb`, `.rpm` or `.AppImage` for Linux. The first launch picks the configuration for your GPU and downloads the models. Direct downloads of the newest version: [macOS (Apple silicon)](https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/ACE-Music-macOS-arm64.dmg) · [Windows](https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/ACE-Music-Windows-x64-setup.exe) · [Linux AppImage](https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/ACE-Music-Linux-x86_64.AppImage). The app then updates itself.
> 
> **macOS says "ACE Music" is damaged and can't be opened?** The app is not signed by Apple yet. Move it to Applications, run this in Terminal, then open it again:
> 
> ```sh
> xattr -cr "/Applications/ACE Music.app"
> ```
> 
> **Or install from a terminal.** One line installs the program, its Python environment and the models for your GPU:
> 
> ```sh
> curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh    # macOS (Apple silicon), Linux (x86-64)
> ```
> 
> ```powershell
> irm https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.ps1 | iex         # Windows
> ```
> 
> Then make a song from one of the 200 built-in examples (`acemusic examples` lists them), or from your own description:
> 
> ```sh
> acemusic run --example 009 -o duet.flac
> acemusic run "your description of the song" --lyrics-file lyrics.txt -o song.flac
> ```
> 
> The first run starts a background service. Open http://127.0.0.1:23765 for the page: it plays the song as it arrives, shows its score and keeps every version.
> 
> 📖 **[Install guide](docs/INSTALL.md)**: what each machine needs (about 13 GB of disk, from 8 GB of GPU memory), every backend and precision, and installing from source.
> 
> In **Prompts**, filter examples by source, language or style. Selecting an example changes the description and lyrics only. The volume control in the play bar adjusts playback without changing exported audio.
> 
> Apple silicon runs all four families on MLX with the original weights. See [models and backends](docs/INSTALL.md#models) for streaming, hardware and CLI options.
> 
> 
> ## Usage
> 
> | Command | What it does |
> | --- | --- |
> | `acemusic run DESCRIPTION` | make a song; `--lyrics-file`, `--duration`, `--seed`, `--abc` (write a score first), `--cover SONG_OR_FILE`, `-o FILE` |
> | `acemusic examples` | 200 example prompts in 30 languages; use one with `run --example ID` |
> | `acemusic list` / `show SONG` | the library, and one song's plan, lyrics and score |
> | `acemusic retake SONG --at 30` | keep the first 30 s and write the rest again |
> | `acemusic export SONG -o song.mp3` | save a song as FLAC, MP3 or WAV |
> | `acemusic service start` / `stop` | load the models in the background, or release them |
> | `acemusic profile` | benchmark this computer |
> 
> Coding agents can install and drive `acemusic` through the bundled skill, [skills/acemusic](skills/acemusic/SKILL.md):
> 
> ```sh
> npx skills add ACE-Music/ACE-Music-V1-Flash
> ```
> 
> In Claude Code: `/plugin marketplace add ACE-Music/ACE-Music-V1-Flash`, then `/plugin install acemusic@acemusic`. For Gemini: `gemini skills install https://github.com/ACE-Music/ACE-Music-V1-Flash.git --path skills/acemusic`.
> 
> 
> ### Choose a model
> 
> | Model | When to use it |
> | --- | --- |
> | **Flash** | The default for a wide range of genres, detailed prompts and experimental sounds. Listen as Flash generates. |
> | **YuE2** | Try Mandarin pop with melody and chords, melody alone or no ABC score. |
> | **ACE-Step 1.5** | For covers or new arrangements. Start with the 4B LM and XL SFT, or choose Turbo for fewer steps. |
> | **ACE-Step 1.0** | Generate directly from tags and lyrics, without a music language model. |
> 
> Select one or more models in **Setup**. Use **Settings** to add models or SheetSage2 later. To switch, click the model next to **Compose** and confirm the service restart. Your description, lyrics and seed stay in place. A model pinned on the command line stays locked.
> 
> 
> ### What Flash can do
> 
> - 🎤 **A whole song from one prompt.** Up to 10 minutes of 48 kHz stereo, sung in 30 languages or instrumental, from a description and optional lyrics.
> - ⚡ **You hear it while it is written.** First audio after 4.4 s on an RTX 5090 and 10.7 s on an M5 Max; a 3 min 40 s song is finished in 55 s.
> - 💻 **Your hardware is enough.** Apple silicon, NVIDIA, AMD, Vulkan or CPU, down to an 8 GB laptop GPU.
> - 🎼 **The score is yours to edit.** Flash can write melody and chords in ABC notation first, follow your changes, and cover a song you give it.
> - 🧰 **One program for every use.** `acemusic` is a desktop app, a web page, a command line, a background service with an HTTP API, and an agent skill.
> 
> 
> ## Evaluation
> 
>   
>     
>     
>   
>   
>     
>     
>   
> 
>   
>   
> 
> - **Overall.** On WildSongBench, Flash has the fastest first audio and the highest overall index of any open-weight model: 83.28, averaging the quality and text-alignment indices computed as in the YuE2 paper. Only Mureka 9 scores higher (83.94), and it takes 16 s to start. The inputs are in [Results](docs/RESULTS.md#quality-and-speed-overview).
> - **Quality.** On WildSongBench, the benchmark of the YuE2 paper, Flash has the highest SongBench score of the open-weight models: 6.582, ahead of YuE2 at 6.494.
> - **Control.** Flash also follows its prompt most closely: 4.791 on Q3O, where Qwen3-Omni rates how well each song matches its description. No system in the YuE2 paper's tables, hosted or open, scores higher.
> - **Speed.** Every machine we measured writes a song faster than it plays, from 8 times faster on an RTX 5090 to 1.2 times on a 16 GB Radeon.
> 
> [Results](docs/RESULTS.md) has every table, including all rows of the YuE2 paper. [Reproduce the results](docs/REPRODUCE.md) lists the prompts, seeds and scorers.
> 
> 
> ## Architecture
> 
> **The looped transformer.** The language model is Qwen3.5 2B with its 24 layers used as 32, in the prelude–recurrent block–coda layout of [Towards Looped Models Done Right](https://arxiv.org/abs/2610.23036). The middle 8 layers, the recurrent block, run twice per token by default. The same weights support one, two or three passes. Before each pass an input write mixes the prelude's output into the state kept from the previous pass, so the second pass refines the first. Flash gets the depth of a larger model for the weights and memory of a smaller one, which is what lets it run on a laptop.
> 
>   
>   
> 
> One token (the dot) passes the 8 prelude layers, the 8 recurrent-block layers twice (orange), and the 8 coda layers.
> 
> **Passes through the recurrent block.** The default is two passes. The weights were trained at all three depths. The WildSongBench mean is 6.463, 6.484 and 6.509 at one, two and three passes.
> 
>   
>   
> 
> Same weigh

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash) · [官方網站](https://acemusic.ai)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "ACE-Music--ACE-Music-V1-Flash"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Python" AND file.name != "ACE-Music--ACE-Music-V1-Flash" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "ACE-Music--ACE-Music-V1-Flash"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "ACE-Music--ACE-Music-V1-Flash" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "ACE-Music" AND file.name != "ACE-Music--ACE-Music-V1-Flash"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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
> const me = dv.page("Repos/ACE-Music--ACE-Music-V1-Flash");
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

> **2026-12-14** — 首次收錄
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

- [[2026-12-18|2026-12-18]] — 再次上榜，4.2k stars
- [[2026-12-17|2026-12-17]] — 再次上榜，3.4k stars
- [[2026-12-16|2026-12-16]] — 再次上榜，2.8k stars
- [[2026-12-15|2026-12-15]] — 再次上榜，2.7k stars
- [[2026-12-14|2026-12-14]] — 首次收錄，2.3k stars
