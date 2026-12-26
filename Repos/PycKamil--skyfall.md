---
repo: PycKamil/skyfall
url: https://github.com/PycKamil/skyfall
owner: PycKamil
owner_type: User
language: Swift
license: MIT
description: "A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It understands your screen and proposes actions without sending data to the cloud."
homepage: "https://skyfallmac.github.io/"
stars: 2969
stars_per_day: 495
forks: 214
open_issues: 54
created: 2026-12-19
pushed_at: 2026-12-26
first_seen: 2026-12-24
week: "2026-W52"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.3.1"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-24
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2026-12-29"
contributor_count: 5
engagement: "low"
issue_close_rate: 17
repo_size_kb: 22938
readme_length: 9606
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-24"
star_history: "2026-12-24:2200,2026-12-25:2761,2026-12-26:2969"
tags:
  - github
  - "category/other"
  - "lang/swift"
aliases:
  - "skyfall"
  - "PycKamil/skyfall"
---

# skyfall

**2.2k** stars · **550** stars/天 · 建立 4 天前 · Swift · MIT

```dataviewjs
const me = dv.page("Repos/PycKamil--skyfall");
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

`v0.3.1`

> [!summary] 一句話摘要
> A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It understands your screen and proposes actions without sending data to the cloud.

## 專案簡介

A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It understands your screen and proposes actions without sending data to the cloud.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/PycKamil--skyfall");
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
> const me = dv.page("Repos/PycKamil--skyfall");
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
| Forks | 127 |
| Open Issues | 44 |
| Issue 解決率 | 17% (9 closed) |
| 最後推送 | 2026-12-24 |
| 建立日期 | 2026-12-19 |
| 官方網站 | [Link](https://skyfallmac.github.io/) |
| Repo 大小 | 22.4 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/PycKamil/skyfall) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Swift" : 90
>     "C" : 7
>     "Shell" : 2
>     "Python" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@PycKamil](https://github.com/PycKamil) | 264 |
> | [@tilto0822](https://github.com/tilto0822) | 14 |
> | [@jbrooks0624](https://github.com/jbrooks0624) | 5 |
> | [@Zack-AI-Creator](https://github.com/Zack-AI-Creator) | 4 |
> | [@WinePaster](https://github.com/WinePaster) | 3 |

**最新版本**：v0.3.1 — Skyfall 0.3.1 (alpha) (2026-12-24)

> [!info]- Release Notes
> **Skyfall speaks Simplified Chinese in its interface, asks before risky actions in Chinese and Korean, moves windows by voice, and keeps its bar out of the way.**
> 
> > [!WARNING]
> > **This is alpha software**, built on nightly LiteRT-LM builds. Expect bugs and wrong actions. Skyfall clicks and types for real in the apps you allow, so choose "Just Show Me" for anything you can't afford to lose.
> 
> ## New
> 
> - **Simplified Chinese interface.** Choose it in Settings › General › Interface Language. Spoken replies stay in English.
> - **Chinese and Korean requests are safer.** Deleting, sending, paying and the like now ask for Confirm in these languages too, and "停止" or "그만" stops a running request. For speech, choose Apple SpeechAnalyzer and your language in Settings › Voice. No native speaker has checked all the wording yet, so corrections are welcome.
> - **Korean requests.** "슬랙 열어줘" opens Slack, and "네" or "아니요" answers a question.
> - **Move the window.** "Put this window on the left half", "maximize this window" or "center the window". English only, in apps that have these commands in their Window menu.
> - **The bar folds to a small icon** while nothing goes on. Settings › General hides it completely or keeps the whole bar open as before.
> - **Ignore sound from this Mac (off by default).** A video or call playing on the Mac is no longer taken for you. Turn it on in Settings › Voice.
> 
> ## Fixed
> 
> - **"Open example.com in Safari"** opened the page in the default browser.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-24 ~ 2026-12-24）
> **活躍天數** 1 天 · **最新 commit** Merge pull request #74 from UltraInstinct0x/fix/bar-width

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#101](https://github.com/PycKamil/skyfall/issues/101) | Feature Request: Comprehensive Arabic Language and Full RTL  | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> Skyfall
> 
>   A local-first computer-use agent for macOS.
>   Tell your Mac what to do. Skyfall reads the screen, plans locally, and shows you the next action.
> 
>   Download for macOS
>   Alpha · Apple silicon · macOS 27 or later · downloads a 3.2 GB model during setup
> 
>   
> 
>   
>   
>   
>   
> 
>   Build it ·
>   How it works ·
>   See the app ·
>   Voice ·
>   Agents ·
>   Local models ·
>   Benchmarks
> 
> > [!WARNING]
> > **Skyfall is alpha software.** It runs on nightly builds of
> > [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) and its Apple Core AI
> > support, not on a stable release. Expect bugs, wrong actions and breaking
> > changes. Skyfall clicks and types for real in the apps you allow, so choose
> > "Just Show Me" for anything you can't afford to lose. The exact versions are pinned in
> > [`config/runtime.lock`](config/runtime.lock).
> 
> Skyfall lives in the menu bar. Choose a window or page, speak or type a
> request, then review the proposed action. Planning and screen understanding
> run on the Apple Neural Engine through LiteRT-LM and Gemma 4 E2B; vision
> grounding helps with controls the accessibility tree cannot expose. Speech
> uses Parakeet TDT with Silero VAD, or Apple's SpeechAnalyzer.
> 
> | Private by default | Review before action | Voice or text |
> | --- | --- | --- |
> | Screen frames, prompts, transcripts, and logs stay on this Mac. | Asks before it acts in an app; irreversible actions always ask first. | Use the menu bar, with optional on-device speech input. |
> 
> 
> ### Voice benchmarks
> 
> `bench/voice/` measures the speech path: 30 spoken commands (the everyday
> requests, the 17-task eval set and three barge-in stop words) × 3 macOS voices
> × 2 speech rates × 3 noise beds (clean, pink, hum) = 540 fixtures, synthesized
> locally with `say`(1) (`scripts/make_voice_wavs.sh` regenerates them).
> Four candidates are timed against them — Apple SpeechAnalyzer behind a Silero
> VAD gate, and sherpa-onnx running Whisper base, Moonshine tiny and Parakeet
> TDT 0.6B v3 int8 — in `bench/voice/RESULTS.md`, with every binary's SHA-256 in
> `bench/voice/ASSETS.md`. Parakeet behind the VAD gate is the recommendation:
> clean-set WER 0.000 with 100 % exact paced transcripts, and a 398 ms median
> endpoint at the 300 ms VAD silence threshold.
> 
> `bench/voice/E2E.md` feeds paced WAV files through the real session and times
> speech end → preview end to end. With speculation and the window thumbnail
> moved off the request path, the decision median falls 2275.7 → 293.2 ms and
> speech end → preview 2393.1 → 336.5 ms (round 10b). That run made live text
> every 250 ms. The app does so every second and at each pause, which is as fast:
> 353 ms against 356 ms at 250 ms (medians of 54 clips, 2026-12-23), with half the
> transcription work. The bench can also close the segment
> on a stable partial that already completes the request, before the 300 ms
> silence threshold (`--early-endpoint`); the app does not. When the voice models are missing or the default
> input is digitally silent, the bar names the missing part or the input device
> and points to Settings › Models or Sound settings.
> 
> 
> ## Benchmarks
> 
>   
> 
> The cloud agent's numbers come from its own published benchmark, which uses a
> simulated app and replayed model delays on a different Mac, so read this as an
> indication, not a head-to-head race. It shows the first text of a written
> answer after 1.2 s; Skyfall's full answer takes 2.0 s. The clocks and scenarios
> are compared in
> [bench/results/RESULTS.md](bench/results/RESULTS.md#how-these-differ);
> `scripts/make_speed_chart.py` draws the chart.
> 
> Measurement only, preview mode, fixture AX trees under `bench/`:
> 
> - **`skyfall bench everyday`** runs the ten everyday requests plus the
>   still-page case (`bench/everyday/cases.json`) through one warm model and
>   classifies the first proposed action: `CORRECT_INSTANT` (rule hit),
>   `CORRECT_MODEL`, `WRONG`, `WOULD_USE_VISION`, `DECLINED` or
>   `NOT_MEASURABLE_IN_PREVIEW`.
> - **`skyfall bench speed`** times the cascade with real clocks across the five
>   scenarios: `answer` (model route), `click` (vision grounding), `search`,
>   `scroll` and `find` (instant layer), plus five fresh processes for the first
>   request after launch.
> - **`skyfall bench tasks`** runs 52 whole requests through the live loop with
>   the real model against small simulated apps (`SkyfallTaskBench`), so nothing
>   is clicked or typed on your Mac. A task passes when its goal is reached, the
>   session says so and nothing else was changed; otherwise it counts as
>   `gave_up`, `unnoticed`, `false_done`, `wrong_action`, `unconfirmed` or
>   `timeout`. `--verbose` prints the steps and model calls of each failure.
>   The apps are simplified models of the real ones: use the results to compare
>   versions, not as a success rate on a real Mac.
> - **`scripts/bench_compare.py`** renders [bench/results/RESULTS.md](bench/results/RESULTS.md)
>   from those JSONs plus the baseline's published speed JSONs (a cloud-model
>   desktop agent), with the clock and scenario differences spelled out.
> 
> Recorded 2026-12-21, Apple M4 Pro, release build, 30 runs per scenario:
> 
> | scenario | action p50 / p95 | stage | ok |
> |---|---:|---|---:|
> | search | 0 / 0 ms | instant layer | 30/30 |
> | click | 1154 / 1181 ms | vision grounding | 30/30 |
> | scroll | 1 / 1 ms | instant layer | 30/30 |
> | find | 1 / 1 ms | instant layer | 30/30 |
> | answer | 2037 / 2139 ms | answer route | 30/30 |
> 
> Everyday totals (11 cases): CORRECT_INSTANT 10 · NOT_MEASURABLE_IN_PREVIEW 1.
> 
> Raw model token speed (Apple M4 Pro), base `gemma-4-E2B-it` vs Skyfall-tuned
> `gemma-4-E2B-skyfall`:
> 
> | metric | gemma-4-E2B-it | gemma-4-E2B-skyfall |
> |---|---:|---:|
> | Decode speed | 51–55 tokens/s | 51–56 tokens/s |
> | Prefill, 1,024 tokens (about a router prompt with its screen summary) | 4,300–5,500 tokens/s | 4,500–5,400 tokens/s |
> | Time to first token after a 1,024-token prompt | 0.21–0.26 s | 0.22–0.25 s |
> | Time to first token, short chat prompt | ~0.04 s | ~0.04 s |
> | One-time load (compile is cached after the first run) | ~5 s | same |
> 
> The speed table is the cascade without the reuse caches. In the round-10 run
> with `--vision-cache` against an unchanged screen, the click scenario drops
> 1129 → 381 ms (runs 2–30 serve the cached point), and an observer-backed live
> AX walk drops 37 ms → 0 ms after the first walk
> (`skyfall-voice-bench tree-walk --runs 30`); `bench/voice/E2E.md` records both.
> 
> A 17-task evaluation (`scripts/eval_cascade.sh`, against
> `tests/fixtures/safari_tree.txt`) reproduces the full cascade table: correct
> picks, fallthroughs, abstentions, the confirmation check and per-stage
> latency.
> 
> 
> ## Design goals
> 
> - Run planning and screen understanding through models installed on this Mac;
>   reject hosted inference.
> - Keep screen frames, prompts, transcripts and action logs on the Mac.
> - Never call a hosted model API or accept a non-loopback inference endpoint.
> - Ask before acting: no mouse or keyboard event reaches an app the user has
>   not allowed, and only a physical click or a spoken yes allows one.
> - Keep a global stop shortcut, and confirm irreversible actions.
> 
> Model downloads may use the internet. Once downloaded, inference is local, and
> Skyfall itself never sends model inputs to a hosted service.
> 
> 
> ## How it works
> 
>   
> 
> Everything in the drawing runs on your Mac. Rules answer what they can before
> the model is asked. The first time Skyfall wants to act in an app, it asks: Allow
> Once, Always Allow or Just Show Me. After each action it looks at the screen again
> and plans the next step, until the request is finished.
> `scripts/make_overview_diagram.py` draws it.
> 
> The details are in [Decision cascade](#decision-cascade) and
> [Model backend](#model-backend-in-process-litert-lm).
> 
> 
> ## Local models
> 
> - **Planning and vision:** [Gemma 4 E2B Skyfall](https://huggingface.co/KamilPyc/gemma-4-E2B-skyfall-coreai),
>   a Gemma 4 E2B fine-tuned on Skyfall's prompts, Core AI 4k context
>   (`gemma-4-E2B-skyfall_coreai_4k.litertlm`), downloaded by onboarding into
>   `~/Library/Application Support/Skyfall/models/` and v

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/PycKamil/skyfall) · [官方網站](https://skyfallmac.github.io/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "PycKamil--skyfall"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Swift" AND file.name != "PycKamil--skyfall" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W52" AND file.name != "PycKamil--skyfall"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/PycKamil--skyfall");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "PycKamil--skyfall" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "PycKamil" AND file.name != "PycKamil--skyfall"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/PycKamil--skyfall");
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
> const me = dv.page("Repos/PycKamil--skyfall");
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
> const me = dv.page("Repos/PycKamil--skyfall");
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
> const me = dv.page("Repos/PycKamil--skyfall");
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
> const me = dv.page("Repos/PycKamil--skyfall");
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

> **2026-12-24** — 首次收錄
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

- [[2026-12-26|2026-12-26]] — 再次上榜，3.0k stars
- [[2026-12-25|2026-12-25]] — 再次上榜，2.8k stars
- [[2026-12-24|2026-12-24]] — 首次收錄，2.2k stars
