---
repo: nexu-io/opentv
url: https://github.com/nexu-io/opentv
owner: nexu-io
owner_type: Organization
language: TypeScript
license: Apache-2.0
description: "🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok."
homepage: ""
stars: 1650
stars_per_day: 330
forks: 346
open_issues: 32
created: 2026-12-14
pushed_at: 2026-12-20
first_seen: 2026-12-19
week: "2026-W51"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.1.4"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-19
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 2
next_review: "2026-12-23"
contributor_count: 5
engagement: "medium"
issue_close_rate: 0
repo_size_kb: 126306
readme_length: 9926
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-19"
star_history: "2026-12-19:1507,2026-12-20:1650"
tags:
  - github
  - "category/other"
  - "lang/typescript"
  - org
  - "topic/agent_skills"
  - "topic/ai_agents"
  - "topic/ai_video"
  - "topic/claude_code"
  - "topic/codex"
aliases:
  - "opentv"
  - "nexu-io/opentv"
---

# opentv

**1.5k** stars · **377** stars/天 · 建立 4 天前 · TypeScript · Apache-2.0

```dataviewjs
const me = dv.page("Repos/nexu-io--opentv");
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

`ORG` `v0.1.4`

`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`

> [!summary] 一句話摘要
> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

## 專案簡介

🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/nexu-io--opentv");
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
> const me = dv.page("Repos/nexu-io--opentv");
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
| Forks | 313 |
| Open Issues | 36 |
| Issue 解決率 | 0% (0 closed) |
| 最後推送 | 2026-12-19 |
| 建立日期 | 2026-12-14 |
| Repo 大小 | 123.3 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/nexu-io/opentv) |
| Topics | `agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "TypeScript" : 89
>     "JavaScript" : 5
>     "CSS" : 4
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@heggria](https://github.com/heggria) | 289 |
> | [@open-design-crew[bot]](https://github.com/open-design-crew[bot]) | 176 |
> | [@mason6662333](https://github.com/mason6662333) | 25 |
> | [@lefarcen](https://github.com/lefarcen) | 23 |
> | [@eli-verse](https://github.com/eli-verse) | 12 |

**最新版本**：v0.1.4 — OpenTV v0.1.4 (2026-12-18)

> [!info]- Release Notes
> # OpenTV `v0.1.4` — OpenDesign TV is now OpenTV, with canvas recovery and interactive story previews
> 
> OpenDesign TV is called **OpenTV** again. You stay signed in and keep your projects, local data, API keys (BYOK) and settings. If the app closes unexpectedly, you can now recover unsaved canvas edits. You can also preview a story’s branches before picking a template and check an earlier video order after switching models.
> 
> ## What's new
> 
> - **OpenTV on your desktop.** Look for OpenTV in the app and window titles. The Mac disk image contains `OpenTV.app`, and new Windows installations use **OpenTV** for the default folder and Start menu shortcut. Installer filenames now start with `OpenTV-`. Existing `opendesign-tv://` links and `.opendesign-tv.zip` project bundles still work.
> - **Canvas recovery.** After an interruption, choose **Review draft** on Home or reopen the canvas. You can restore your edits, decide later or discard the draft. Local drafts expire after seven days and can include up to five recent undo steps and five redo steps. If the desktop app switches local ports after an upgrade or restart, unsent text on Home and other local preferences carry over.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-18 ~ 2026-12-19）
> **活躍天數** 2 天 · **最新 commit** [0.1.5] Isolate offline browser tests from live Home campaigns (#644)

## README 摘錄

> [!info]- 展開查看原文 README
> 🎬 Open-Source Alternative to Higgsfield &amp; LibTV — 💸 Cut AI Video Cost 10×, 🚀 Ship 1M-View Viral Hits &amp; $100K Dramas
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
> Workspace · Quick Start · Agents · Showcase · Why OpenTV · Platforms &amp; Roadmap · Setup &amp; MCP · Community
> 
> **English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
> 
> 
> ## ⚡ Quick Start
> 
> 
> ## 🛠️ Headless Setup & 49 MCP Tools
> 
>  
> 
> 
> ### Featured Picks from 210+ Video Templates
> 
> The Peephole (猫眼) · Short Drama · Twist Thriller · by Ziv生成中
> Watch video preview →
> 
> GRID (格子) · AI Short Film · 01:58 · by 星星
> Watch video preview →
> 
> Bone Swap (换骨) · Eastern Folklore · 03:31 · by 都都沉Doc
> Watch video preview →
> 
> UnTouchable · AI Music MV · 02:38 · by Zeno
> Watch video preview →
> 
> GAEA Ep.4 · Ascending Dragon · Epic Fantasy · 04:01 · by Zorq
> Watch video preview →
> 
> The Regent’s Scheme (薄情郡主) · Period Romance · 00:59 · by 短剧精选
> Watch video preview →
> 
> Action Camera TVC · Commercial Ad · 00:41 · by 小杰AIGC
> Watch video preview →
> 
> Doudou’s Cat Family (橘猫豆豆的一家) · Pet IP Series · by 大壮二壮动漫馆
> Watch video preview →
> 
> 
> ## ✨ Why OpenTV
> 
> 
> ### Shipped Today vs. Roadmap
> 
> | Area | Shipped Today | Roadmap (In Progress) |
> | --- | --- | --- |
> | **100+ Viral Templates** | 4 built-in templates + Save Any Canvas + `.opentv.zip` | **TOP 100 Short-Drama, Multi-Episode Comic & Ad Templates** (ReelShort / DramaBox / Hongguo) |
> | **One-Plan Agent Sync** | OpenDesign Go login + `npm run setup` + 49 MCP tools | **Desktop `cc-switch` LLM Sync** into Codex / Claude / Antigravity / Hermes / OpenCode + **DSH / WorkBuddy / ChatGPT** |
> | **VLM & 3D Blockout Previz** | Dedicated `text`, `script`, and `director` LLM nodes | **GPT-6.3 Astra frame reading & auto-subtitling** + **Computer Use Blender / pure-Rust 3D (`Sculta`)** blockout rendering for another 10× cost drop |
> | **Local `$0/s` GPU Runtime** | Dual-mode gateway (OpenDesign Go + BYOK) + Electron app | **One-click desktop local MiniMax H3 / ComfyUI** for unlimited `$0/s` local generation |
> | **Plugins & Skill Marketplace** | 3 built-in Skills + MCP Resources | **Feishu / Notion / Web-Novel Plugins** (pull scripts straight to canvas) + **Skill Marketplace** |
> | **UA Loop & Video Arena** | Lip-sync ad template + same-shot A/B branching | **OpenTV × [OpenGame](https://github.com/nexu-io/opengame)** acquisition dramas + playable ads & **Live Video Arena** |
> 
> 
> # 📺 Introducing OpenTV
> 
> ✨ OpenTV is the **open-source, local-first alternative to Higgsfield & LibTV** — and the **best open-source tool to both make and watch hit short dramas & motion comics** for **ReelShort, DramaBox, PineDrama, and Hongguo** at **💸 1/10 the production cost**.
> 
> - 🤖 **Native BYOA — Direct Full Short Dramas with Your Coding Agent.** Drive script breakdown, infinite-canvas DAGs, keyframes, video, lip-sync, and FFmpeg mastering straight from **GPT-6.3 Astra** (frame reading / 3D / subtitles), **Codex**, **Claude Code**, **DeepSeek (DSH)**, **Antigravity**, or **WorkBuddy** over **49 Headless MCP tools**.
> - 🎬 **210+ One-Click Remixable Short Drama Workflows.** Start from 210+ built-in short drama, motion comic, lip-sync ad, and A/B templates — swap cast, art style, voices, and languages in minutes.
> - 🌍 **Make One Short Drama, Monetize Globally:** 🎨 Create → 🗣️ Localize → 💰 Distribute. Produce at 1/10 cost with **MiniMax H3**, **HappyWan**, **MAGI-2**, and **Nano Banana 3**, then spin one master storyboard into EN/JA/KO/ES dubs, lip-sync & SRT — monetizing simultaneously across **ReelShort, DramaBox, PineDrama, BUMP, Vigloo, Hongguo, TikTok & Instagram Reels**.
> - 💻 **Local-First & Uncapped Concurrency.** Plain local folders + native Electron desktop app. Run **100% login-free with BYOK** (`631+` models), or sign in with **[OpenDesign Go](https://go.open-design.ai/?utm_source=github&utm_medium=referral&utm_campaign=opentv&utm_content=readme_en)** for unified access to frontier LLMs and multimodal models.
> - 🎥 **[Seedance 2.6 is live on OpenTV · Up to 85.7% off on desktop](https://open-design.ai/pricing/?utm_source=github&utm_medium=referral&utm_campaign=seedance_26_launch&utm_content=readme_opentv_multimodal_en)** — Monthly and annual Pro, Max and Ultra plans include 7 days of Seedance 2.6 at half price. On OpenTV’s annual Ultra plan ($200/month for the first year), using all your multimodal credits during the offer can reduce the cost of 720p video by up to 85.7% compared with the official rate. [Web offers · Up to 60% off annual plans · DeepSeek with Go for $8 in your first month](https://open-design.ai/pricing/?utm_source=github&utm_medium=referral&utm_campaign=seedance_26_launch&utm_content=readme_opentv_multimodal_plans_en)
> 
> 
> ## 🎛️ Inside OpenTV
> 
> Product screenshots (7)
> 
> Canvas (from Zeno’s UnTouchable music video template)
> 
> 3D Director Desk
> 
> Video editor
> 
> Home
> 
> Drama adaptation
> 
> Project media
> 
> Export and share
> 
> 
> ### 1. Launch Native Desktop App (macOS, Windows & Linux)
> 
> Includes a bundled local engine, native folder picker, and automatic local CLI agent discovery.
> 
> **Download the latest stable release**
> 
> [macOS (Apple silicon)](https://releases.open-design.ai/opentv/desktop/stable/latest/OpenTV-mac-arm64.dmg) · [macOS (Intel)](https://releases.open-design.ai/opentv/desktop/stable/latest/OpenTV-mac-x64.dmg) · [Windows (x64)](https://releases.open-design.ai/opentv/desktop/stable/latest/OpenTV-win-x64-setup.exe)
> 
> [All versions, release notes, and backup downloads](https://github.com/nexu-io/opentv/releases)
> 
> To run from source, install **Node.js `>= 22.19.0`** and **FFmpeg / FFprobe** (`brew install ffmpeg` on macOS).
> 
> ```sh
> git clone https://github.com/nexu-io/opentv.git
> cd opentv && npm install && npm run build
> cd desktop && npm install && npm run dev
> ```
> 
> 
> ### 2. Connect 22 Local Coding Agents in One Command (BYOA)
> 
> Configures your host, installs built-in Skills, and verifies the MCP handshake (see [`install.md`](install.md) or `/mcp-hub` inside Studio):
> 
> ```sh
> npm run setup -- --host codex   # also: claude | agy | cursor | opencode | workbuddy | deepseek
> npm run mcp:check
> ```
> 
> Then prompt your agent directly:
> 
> ```text
> Use OpenTV MCP tools and opentv://skills/short-drama to create a 9:16 cyberpunk mystery short drama with locked character & style consistency, render shots with MiniMax H3 and HappyWan, voice with Gemini TTS, and stitch final.mp4 with embedded SRT subtitles via FFmpeg.
> ```
> 
> 
> ### 3. Built-in Production Skills
> 
> Located in [`skills/`](skills/) and exposed as 5 MCP Resources (plus live canvas state `opentv://project/current/canvas`):
> - **`opentv-director`** (`opentv://skills/director`): Infinite-canvas DAGs, entity locks, and multi-take control.
> - **`opentv-short-drama`** (`opentv://skills/short-drama`): `9:16` vertical hook pacing and 1/10-cost model routing.
> - **`opentv-drama-adaptation`** (`opentv://skills/drama-adaptation`) — Follow the scene breakdown, screenwriting and directing steps for a short drama.
> - **`opentv-comic-drama`** (`opentv://skills/comic-drama`): Novel-to-storyboard panels, character sheets, and animated synthesis.
> - **`opentv-3d-sculta`** (`opentv://skills/sculta-3d`): Zero-GPU pure-Rust **Sculta** 3D white-box blocking wired into keyframes & video.
> 
> 
> ### 4. Run Web Studio from Source (Browser Mode)
> 
> ```sh
> git clone https://github.com/nexu-io/opentv.git
> cd opentv && npm install
> cp .env.example .env.local   # add ATLASCLOUD_API_KEY (or sign in to OpenDesign Go in Settings)
> npm run build && npm start   # open http://127.0.0.1:41730 (`npm run dev` for hot reload)
> ```
> 
> Source and self-hosted installs still need FFmpeg and FFprobe. For platform links,
> OpenTV prefers its verified cache, reuses a local yt-dlp only if its SHA-256
> matches the pinned version, or downloads that executable into
> `node_modules/.cache/opentv` during `npm install` or `npm ci`. No system install
> is required. If scripts were skipped, only manifests were copied into a Docker
> build layer, or setup failed, the first platform link retries automatically.
> A read-only project uses the service 

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/nexu-io/opentv)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "nexu-io--opentv"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "TypeScript" AND file.name != "nexu-io--opentv" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "nexu-io--opentv"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/nexu-io--opentv");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "nexu-io--opentv" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "nexu-io" AND file.name != "nexu-io--opentv"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/nexu-io--opentv");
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
> const me = dv.page("Repos/nexu-io--opentv");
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
> const me = dv.page("Repos/nexu-io--opentv");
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
> const me = dv.page("Repos/nexu-io--opentv");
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
> const me = dv.page("Repos/nexu-io--opentv");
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

> **2026-12-19** — 首次收錄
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

- [[2026-12-20|2026-12-20]] — 再次上榜，1.6k stars
- [[2026-12-19|2026-12-19]] — 首次收錄，1.5k stars
