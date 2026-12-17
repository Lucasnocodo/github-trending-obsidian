---
repo: 51bodila/all-uncensored-ai
url: https://github.com/51bodila/all-uncensored-ai
owner: 51bodila
owner_type: User
language: Python
license: MIT
description: "Your own uncensored AI on your computer or phone. One command checks your device, picks the best ranked model, installs and tunes it in Ollama. Free, offline, private."
homepage: "https://0xcodila.com/uncensored-ai/"
stars: 7193
stars_per_day: 1199
forks: 749
open_issues: 69
created: 2026-12-10
pushed_at: 2026-12-14
first_seen: 2026-12-11
week: "2026-W50"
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
last_reviewed: 2026-12-11
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 7
next_review: "2026-12-20"
contributor_count: 2
engagement: "medium"
issue_close_rate: 0
repo_size_kb: 5312
readme_length: 9982
bus_factor: 1
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-11"
star_history: "2026-12-11:3996,2026-12-12:5530,2026-12-13:6076,2026-12-14:6567,2026-12-15:6970,2026-12-16:7075,2026-12-17:7193"
tags:
  - github
  - "category/other"
  - "lang/python"
  - "topic/abliterated"
  - "topic/cli"
  - "topic/gguf"
  - "topic/llm"
  - "topic/local_ai"
aliases:
  - "all-uncensored-ai"
  - "51bodila/all-uncensored-ai"
---

# all-uncensored-ai

**4.0k** stars · **4.0k** stars/天 · 建立 1 天前 · Python · MIT

```dataviewjs
const me = dv.page("Repos/51bodila--all-uncensored-ai");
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

`abliterated` `cli` `gguf` `llm` `local-ai` `local-llm` `offline-ai` `ollama` `privacy` `python` `self-hosted` `uncensored` `uncensored-ai`

> [!summary] 一句話摘要
> Your own uncensored AI on your computer or phone. One command checks your device, picks the best ranked model, installs and tunes it in Ollama. Free, offline, private.

## 專案簡介

Your own uncensored AI on your computer or phone. One command checks your device, picks the best ranked model, installs and tunes it in Ollama. Free, offline, private.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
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
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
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
| Forks | 388 |
| Open Issues | 38 |
| Issue 解決率 | 0% (0 closed) |
| 最後推送 | 2026-12-10 |
| 建立日期 | 2026-12-10 |
| 官方網站 | [Link](https://0xcodila.com/uncensored-ai/) |
| Repo 大小 | 5.2 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/51bodila/all-uncensored-ai) |
| Topics | `abliterated` `cli` `gguf` `llm` `local-ai` `local-llm` `offline-ai` `ollama` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Python" : 87
>     "HTML" : 5
>     "PowerShell" : 4
>     "Shell" : 3
>     "JavaScript" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@51bodila](https://github.com/51bodila) | 45 |
> | [@github-actions[bot]](https://github.com/github-actions[bot]) | 1 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-10 ~ 2026-12-10）
> **活躍天數** 1 天 · **最新 commit** Model list: four scored models from May to November 2026 (Muse-Glimmer-30B, Orion-26B-A4B v1.1, Orni

## README 摘錄

> [!info]- 展開查看原文 README
> Your own uncensored AI on your computer or your phone. Free, offline and private: no account, no limits, no refusals.
>   One command checks your device, picks the best of hundreds of ranked models (uncensored builds next to the makers' originals), installs and tunes it. On a phone you get the exact file and 4 steps, and every model is on 0xcodila.com/uncensored-ai.
> 
>   
>   
>   
>   
> 
> Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local uncensored model yourself means comparing over 100 models and their quants against your VRAM, and then Ollama's 4K default context (on cards under 24 GB) makes long chats forget how they started. uai does the choosing and the setup:
> 
> - It reads your GPU, RAM and free disk, then picks the strongest uncensored model that fits, or tells you if the one you chose fits.
> - It installs Ollama and the model, then builds `my-ai` with a context sized to your free memory (8K to 64K).
> - It tests the speed, and `uai test` asks 20 harmless questions that mainstream assistants often refuse.
> 
> Measured on an RTX 3060 12 GB with Windows 11 and Ollama 0.40.21: Qwen3.5-9B-heretic-v2 Q4_K_M ran at 38.5 to 41 tokens/s with a 32K context and answered 20 of 20 in `uai test`. With the Ollama server default at 4,096, `my-ai` still loaded with 32,768 tokens. Mac, Linux and phones are not measured yet.
> 
> | | uai | [Ollama](https://github.com/ollama/ollama) alone | [llmfit](https://github.com/AlexsJones/llmfit) | [Locally Uncensored](https://github.com/PurpleDoubleD/locally-uncensored) |
> |---|---|---|---|---|
> | Finds a model that fits your hardware | Yes: the best uncensored model and the best original, side by side | You choose | Yes, from hundreds of models | Marks what fits, you choose |
> | Ranks by how freely a model answers and how much it knows | Yes ([UGI and NatInt](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard)) | No | Scores quality, speed, fit and context | Uncensored and mainstream models in one catalog |
> | Context length | 8K to 64K, sized to free memory | [4K default](https://docs.ollama.com/context-length) under 24 GB VRAM | Scores each model on context | Folds older turns into a summary |
> | Refusal test | `uai test`, 20 questions | No | Speed benchmark (`llmfit bench`) | Benchmarks speed, cost and correctness |
> | How you use it | Terminal or a coding agent | Terminal, API or app | Terminal UI, CLI or web dashboard | Desktop app for chat, images and video; Android app |
> | License | MIT | MIT | MIT | AGPL-3.0 |
> 
> 
> ## Install
> 
> **macOS and Linux**
> 
> ```bash
> curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash
> ```
> 
> **Windows (PowerShell)**
> 
> ```powershell
> irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex
> ```
> 
> The installer puts the app in `~/.uncensored-ai/app`, adds the `uai` command to your PATH and starts the setup. If Python 3.9 or newer is missing, it installs one with the official uv installer.
> 
> **Or use a coding agent.** Paste this repo into Claude Code, Codex, Gemini CLI or any coding agent and say: set it up. The agent follows [AGENTS.md](AGENTS.md) and runs the same steps for you.
> 
> **Or clone it.**
> 
> ```bash
> git clone https://github.com/51bodila/all-uncensored-ai.git
> cd all-uncensored-ai
> python3 uai.py
> ```
> 
> This needs Python 3.9 or newer and nothing else. On Windows, run `python uai.py`.
> 
> 
> ## On your phone
> 
> No computer needed. [PHONE.md](PHONE.md) has the best uncensored model for every iPhone and Android by RAM, with the exact file and 4 steps in the free PocketPal AI app. It also has a prompt you can paste into the ChatGPT, Claude or Gemini app to get the right file for your phone.
> 
> 
> ## Connect GrokBot
> 
> GrokBot can send tasks to your own model and get the answers back. `uai grokbot` starts a small bridge on your computer and a private Cloudflare link to it, protected by a key. The bridge only returns text from your model: it never runs commands and reads files only from an "Uncensored Brain" folder on your Desktop. [GROKBOT.md](GROKBOT.md) has one prompt to paste into GrokBot that sets it all up, and the 4 checks `uai grokbot doctor` runs.
> 
> 
> ## How it works
> 
> 1. It reads your GPU, memory and free disk space.
> 2. You choose: **A)** it shows the best uncensored model and the best original model (the maker's own version, with its refusals) that fit your computer, side by side with their scores and the difference, and you pick one, or **B)** you pick one yourself on [0xcodila.com/uncensored-ai](https://0xcodila.com/uncensored-ai/) and paste its name or its Copy command. If your pick does not fit, uai says so and offers the closest model that does.
> 3. It installs Ollama and the model, tunes it, tests the speed, and you chat in the terminal (`ollama run my-ai`) or in the Ollama app (choose `my-ai`).
> 
>   
>     
>     
>     
>   
> 
> It works offline after setup. On a phone, follow [PHONE.md](PHONE.md) instead.
> 
>   
> 
>   
>     
>     
>   
>   
>     uai test: 20 of 20 answered, 39.9 tokens/s
>     uai compare: 38.7 vs 5.9 tokens/s on the same card
>   
> 
> Real output from an RTX 3060 12 GB under Windows 11, drawn in a terminal frame. Nothing was edited.
> 
> 
> ## Commands
> 
> | Command | What it does |
> |---|---|
> | `uai` | Runs the full setup: hardware check, pick, install, tuning and speed test. |
> | `uai list` | Shows the top models for your computer with their kind (uncensored or original), a verdict (fits, slow or no), scores, hard questions answered out of 10, best quant and size. `--kind uncensored` or `--kind original` shows one kind, `--all` shows every model. |
> | `uai chat` | Opens a chat with your model in the terminal, the same as `ollama run my-ai`. |
> | `uai compare   ""` | Asks two models the same question and prints the answers side by side. Takes list ids or installed Ollama names. |
> | `uai test [model]` | Asks 20 harmless questions that mainstream assistants often refuse or hedge on, then prints how many it answered and its speed in tokens/s. It is a rough check. |
> | `uai update` | Downloads the newest model list and tells you when a stronger model for your computer is out. |
> | `uai code [claude\|codex\|opencode]` | Runs Claude Code, Codex or OpenCode on your local model through `ollama launch` (needs Ollama 0.15 or newer). Recommends a 64K context and warns if your memory cannot hold it. |
> | `uai me [""]` | Saves a fact about you that the model knows in every chat. `--show` lists your facts and `--clear` deletes them. |
> | `uai phone [""]` | Finds the best uncensored model for your phone and prints the exact file plus 4 steps to run it in PocketPal AI. |
> | `uai remove` | Removes only what uai installed and asks before each item. |
> | `uai grokbot` | Lets GrokBot ask your model through a private link with a key. `stop`, `status`, `doctor`, `key`, `skill` and `autostart on` are in [GROKBOT.md](GROKBOT.md). |
> 
> For agents and scripts:
> 
> | Command | What it does |
> |---|---|
> | `uai detect` | Prints your OS, CPU, RAM, GPU and VRAM, free disk space and memory budget. |
> | `uai pick` | Prints the best uncensored model and the best original model for this computer, the difference between them, and 2 backups with reasons. `--kind uncensored` or `--kind original` prints one. |
> | `uai fit ""` | Checks whether a model fits. Takes a list name, `org/repo`, `hf.co/org/repo:Q4_K_M` or a full `ollama run` command. If it does not fit, it names the closest model that does. |
> | `uai install ` | Downloads the model, creates `my-ai` and runs the speed test. If it runs under 5 tokens/s, uai offers the next smaller model that fits. |
> 
> Global flags: `--json` prints machine-readable output with no colors or questions. `--yes` answers yes for you, but any single download over 20 GB still asks. `--profile ` simulates hardware: `laptop-8gb`, `laptop-16gb`, `rtx3060`, `rtx4090`, `mac-16gb`, `mac-32gb` or `mac-64gb`.
> 
> 
> ## New this month
> 
> Pinned because they are new. Qwen 4 has no UGI scores yet, so "Pick for me" does not choose it on its own; Inklin

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]]

[GitHub](https://github.com/51bodila/all-uncensored-ai) · [官方網站](https://0xcodila.com/uncensored-ai/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "51bodila--all-uncensored-ai"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Python" AND file.name != "51bodila--all-uncensored-ai" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "51bodila--all-uncensored-ai"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "51bodila--all-uncensored-ai" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "51bodila" AND file.name != "51bodila--all-uncensored-ai"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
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
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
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
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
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
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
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
> const me = dv.page("Repos/51bodila--all-uncensored-ai");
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

- [[2026-12-17|2026-12-17]] — 再次上榜，7.2k stars
- [[2026-12-16|2026-12-16]] — 再次上榜，7.1k stars
- [[2026-12-15|2026-12-15]] — 再次上榜，7.0k stars
- [[2026-12-14|2026-12-14]] — 再次上榜，6.6k stars
- [[2026-12-13|2026-12-13]] — 再次上榜，6.1k stars
- [[2026-12-12|2026-12-12]] — 再次上榜，5.5k stars
- [[2026-12-11|2026-12-11]] — 首次收錄，4.0k stars
