---
repo: saadkamal/opensky
url: https://github.com/saadkamal/opensky
owner: saadkamal
owner_type: User
language: JavaScript
license: MIT
description: "The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper."
homepage: "https://saadkamal.github.io/opensky/"
stars: 6734
stars_per_day: 1122
forks: 973
open_issues: 11
created: 2026-12-14
pushed_at: 2026-12-21
first_seen: 2026-12-17
week: "2026-W51"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.8.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-17
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 5
next_review: "2026-12-24"
contributor_count: 5
engagement: "medium"
issue_close_rate: 9
repo_size_kb: 89533
readme_length: 9801
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-17"
star_history: "2026-12-17:3551,2026-12-18:5038,2026-12-19:5796,2026-12-20:6275,2026-12-21:6734"
tags:
  - github
  - "category/other"
  - "lang/javascript"
  - "topic/ai_agent"
  - "topic/chatgpt"
  - "topic/codex"
  - "topic/computer_use"
  - "topic/desktop_agent"
aliases:
  - "opensky"
  - "saadkamal/opensky"
---

# opensky

**3.6k** stars · **1.8k** stars/天 · 建立 2 天前 · JavaScript · MIT

```dataviewjs
const me = dv.page("Repos/saadkamal--opensky");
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

`v0.8.0`

`ai-agent` `chatgpt` `codex` `computer-use` `desktop-agent` `desktop-automation` `electron` `gemini-live` `hyprland` `linux` `macos` `ollama` `omarchy` `openai-skydive` `openrouter` `skydive` `skydive-alternative` `voice-assistant` `voice-control` `windows`

> [!summary] 一句話摘要
> The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper.

## 專案簡介

The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/saadkamal--opensky");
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
> const me = dv.page("Repos/saadkamal--opensky");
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
| Forks | 519 |
| Open Issues | 98 |
| Issue 解決率 | 9% (10 closed) |
| 最後推送 | 2026-12-17 |
| 建立日期 | 2026-12-14 |
| 官方網站 | [Link](https://saadkamal.github.io/opensky/) |
| Repo 大小 | 87.4 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/saadkamal/opensky) |
| Topics | `ai-agent` `chatgpt` `codex` `computer-use` `desktop-agent` `desktop-automation` `electron` `gemini-live` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "JavaScript" : 84
>     "HTML" : 12
>     "CSS" : 2
>     "Python" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@saadkamal](https://github.com/saadkamal) | 233 |
> | [@ZacharyZcR](https://github.com/ZacharyZcR) | 40 |
> | [@be154](https://github.com/be154) | 23 |
> | [@751836594](https://github.com/751836594) | 15 |
> | [@KleinDokja23](https://github.com/KleinDokja23) | 13 |

**最新版本**：v0.8.0 — Opensky 0.8.0 · Numbered controls and local workflows (2026-12-16)

> [!info]- Release Notes
> I wanted a quicker way to choose a button when I don’t know what it’s called. In 0.8.0, type `show numbers` in the bar. If the button you want has a 2 beside it, type `click 2`. Opensky shows you the target before you approve the click. Try it on Mac, Windows or Linux with X11. You can do this without a model or an API key.
> 
> ## Downloads
> 
> | Platform | Install | Alternative |
> | --- | --- | --- |
> | Mac · Apple silicon | [Disk image](https://github.com/saadkamal/opensky/releases/download/v0.8.0/Opensky-0.8.0-mac-arm64.dmg) | [ZIP](https://github.com/saadkamal/opensky/releases/download/v0.8.0/Opensky-0.8.0-mac-arm64.zip) |
> | Windows · x64 | [Setup](https://github.com/saadkamal/opensky/releases/download/v0.8.0/Opensky-0.8.0-win-x64-Setup.exe) | [Portable ZIP](https://github.com/saadkamal/opensky/releases/download/v0.8.0/Opensky-0.8.0-win-x64.zip) |
> | Linux · x64 | [AppImage](https://github.com/saadkamal/opensky/releases/download/v0.8.0/Opensky-0.8.0-linux-x64.AppImage) | [tar.gz](https://github.com/saadkamal/opensky/releases/download/v0.8.0/Opensky-0.8.0-linux-x64.tar.gz) |
> 
> We signed the Mac and Windows downloads. Apple notarized the Mac app and disk image. [SHA-256 checksums](https://github.com/saadkamal/opensky/releases/download/v0.8.0/SHA256SUMS)
> 
> Already using Opensky? Choose **Check for Updates** in the tray or under **Settings → Preferences**. If you use the Linux archive, download the new archive and replace the extracted folder.
> 
> ## If Windows blocked Opensky at startup
> 
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-17 ~ 2026-12-17）
> **活躍天數** 1 天 · **最新 commit** Merge pull request #251 from saadkamal/fix/stale-permissions

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#183](https://github.com/saadkamal/opensky/issues/183) | Proposal: KDE Plasma on Wayland through the desktop portal | 1 | 2 |
> | [#169](https://github.com/saadkamal/opensky/issues/169) | Add a Claude Code connection for Claude Pro/Max subscribers | 1 | 1 |
> | [#163](https://github.com/saadkamal/opensky/issues/163) | Feature Request: Support custom model endpoints via custom b | 1 | 3 |

## README 摘錄

> [!info]- 展開查看原文 README
> # The best open-source alternative to OpenAI Skydive
> 
> **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can open apps, point to buttons, click, scroll and type across windows. Use ChatGPT through Codex, stream your screen with Gemini Live or [run offline with Ollama and Whisper](docs/local.md).
> 
> **[Download Opensky](#download)** · [33-second demo](https://saadkamal.github.io/opensky/#demo) · [Quick start](#quick-start) · [Compare with Skydive](#opensky-vs-openai-skydive) · [FAQ](#frequently-asked-questions) · [74 languages](docs/languages/README.md)
> 
> [Community discussions](https://github.com/saadkamal/opensky/discussions) · [Roadmap and where to help](ROADMAP.md) · [See what’s coming](design/SCREENS.md) · [Contributing](CONTRIBUTING.md) · [Security and privacy](SECURITY.md) · [How decisions are made](GOVERNANCE.md)
> 
>   
> 
> **“Can you pull up the reviews?”** I was shopping for a pink camera. Opensky found the only review and pointed out that it was for the white version. [How I recorded it](#shopping-by-voice).
> 
>   
>   
>   
>   
> 
> 
> ## Quick start
> 
> For voice control or questions about your screen, open **Settings → Connection → Help me choose**.
> 
> | What you want to do                 | Where to start                                                                                                                                       |
> | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
> | Control your desktop offline        | Run a vision model in [Ollama or MonstarX Studio](docs/local.md) and add [Whisper](docs/local.md#add-voice-with-whisper) for voice.                  |
> | Use your ChatGPT subscription       | [Sign in through Codex](docs/fast-voice.md#i-have-a-chatgpt-subscription-and-want-quick-commands). You can keep microphone audio local with Whisper. |
> | Ask questions as the screen changes | Choose [Gemini Live](docs/fast-voice.md#i-want-it-to-follow-my-screen-as-i-talk) for live microphone and screen sharing.                             |
> | Connect your own model server       | Choose [OpenAI-compatible API](SECURITY.md#custom-gateways) and enter a model that supports images and tool calls.                                   |
> 
> [All connections](#choose-a-connection) · [Costs](#what-does-it-cost) · [Screenshots](#inside-opensky) · [What each provider receives](SECURITY.md#what-leaves-your-computer)
> 
> 1. **Pick a model.** Opensky can detect an existing ChatGPT sign-in or provider key. For speech, look for **Voice** or **Live audio + video** next to the model, or set up local Whisper on a supported connection.
> 2. Select **Continue → Check all permissions**. On Mac, allow Accessibility and Screen Recording, then reopen Opensky if prompted. On Windows, Opensky can’t control elevated windows. On Linux, it checks for the required desktop tools. Allow microphone access for voice.
> 3. Choose **Start listening** or **Use text only**. For a text model, choose **Save changes**. The bar shows your provider and model below the input. Change either in **Settings → Connection**.
> 
> Press Ctrl + Space or choose **Show Opensky** from the tray. The compact bar keeps the model under your command. Drag the logo to move it. Settings opens at full width, then the bar returns to the spot you chose. Check **Preferences** for your shortcut if another app already uses it.
> 
> To skip launching Opensky by hand after signing in, turn on **Settings → Preferences → Start Opensky at login**. Opensky starts quietly in the tray, and Ctrl + Space works straight away. Starting at login doesn’t turn on the microphone or screen sharing, even if **Listen automatically on launch** is on; voice starts when you open the bar and ask. Use **×** to close settings and keep Opensky running. To exit, choose **Quit Opensky** at the bottom of **Settings → Preferences** or in the tray. It won’t come back until the next login or until you launch it yourself.
> 
> To open Opensky from a fully closed state, use an OS launcher shortcut. On Windows and Mac, the Start menu or Applications folder already has Opensky; pin it or make a desktop shortcut if you want one. On Linux, see [launcher shortcuts](docs/linux.md#4-open-opensky-from-a-launcher). The Omarchy binding below runs `opensky` too.
> 
> > [!IMPORTANT]
> > Use **Stop** in the bar or tray to end the session. **Gemini Live and MiniCPM Live share your mic and primary screen even when you’re silent.** MiniCPM processes them locally. If you enable **Listen automatically on launch**, sharing starts as soon as you open Opensky. Close private windows and watch each action. [What leaves your computer?](SECURITY.md)
> 
> Where global shortcuts work, press Esc during a task to stop. Press it again within a second to hide the bar. On Hyprland, use the [stop shortcut](packaging/omarchy/opensky.lua) or run `opensky --stop`.
> 
> **Try “point to the Search button.”** Opensky checks the active window locally first. When it finds a matching control, it can point without sending a new screenshot to the model. For supported buttons, it can perform a requested click without moving your mouse. Review prompts let you inspect the proposed action and choose **Allow once** or **Cancel**. [How targeting and review work](docs/commands.md#how-opensky-checks-a-target)
> 
> **Prefer to choose by number?** On Mac, Windows or X11, type `show numbers` to label the controls in the active window. If the one you want has a 2 beside it, type `click 2` and check the preview before approving. [Choose a control by number](docs/commands.md#choose-a-control-by-number)
> 
> **Doing the same thing every day?** [Save a workflow](docs/commands.md#save-and-replay-a-workflow) to repeat a short sequence of local commands. For example, save the steps for searching a page, then tell Opensky what to find each time.
> 
> **Using a gamepad to move the mouse?** Choose **Settings → Preferences → Pointer tolerance → Controller** if stick drift keeps pausing commands. It works without an account or API key. [How to test it](docs/commands.md#gamepads-and-pointer-drift)
> 
> 
> ### Which setup should I use?
> 
> | I want to…                            | I’d start with                                                                                                                                       | What I measured                                                                                                      |
> | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
> | Get started with live screen sharing  | **Gemini 4 Live** and a [Google AI Studio key](https://aistudio.google.com/apikey). One connection handles voice and screen updates.                 | **1.31 s** to request a label after a color change.                                                                  |
> | Navigate quickly with my ChatGPT plan | **Local Whisper + ChatGPT via Codex**. Select Terra if your account offers it.                                                                       | **266 ms** to see a scroll in the test window. A request that needs ChatGPT takes longer.                            |
> | Keep speech and images on my computer | **[Ollama + Whisper](docs/local.md#ollama)** with `qwen3-vl:2b-instruct`, or a vision model in **[MonstarX Studio](docs/local.md#monstarx-studio)**. | **1.14 s** for the 2B model to point at a control from a screenshot. Built-in scroll commands skip the vision model. |
> 
> Those are three different tasks. [How I timed each one](docs/latency.md)
> 
> 
> ### Does it work like [Skydive](https://learn.chatgpt.com/docs/features/skydive)?
> 
> [OpenAI’s Skydive](https://openai.com/index/meet-skydive/) st

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/saadkamal/opensky) · [官方網站](https://saadkamal.github.io/opensky/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "saadkamal--opensky"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "JavaScript" AND file.name != "saadkamal--opensky" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "saadkamal--opensky"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/saadkamal--opensky");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "saadkamal--opensky" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "saadkamal" AND file.name != "saadkamal--opensky"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/saadkamal--opensky");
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
> const me = dv.page("Repos/saadkamal--opensky");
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
> const me = dv.page("Repos/saadkamal--opensky");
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
> const me = dv.page("Repos/saadkamal--opensky");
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
> const me = dv.page("Repos/saadkamal--opensky");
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

> **2026-12-17** — 首次收錄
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

- [[2026-12-21|2026-12-21]] — 再次上榜，6.7k stars
- [[2026-12-20|2026-12-20]] — 再次上榜，6.3k stars
- [[2026-12-19|2026-12-19]] — 再次上榜，5.8k stars
- [[2026-12-18|2026-12-18]] — 再次上榜，5.0k stars
- [[2026-12-17|2026-12-17]] — 首次收錄，3.6k stars
