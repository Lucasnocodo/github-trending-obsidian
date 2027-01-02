---
repo: andrew-babo/gflow4ai
url: https://github.com/andrew-babo/gflow4ai
owner: andrew-babo
owner_type: User
language: TypeScript
license: MIT
description: "GFlow for AI Agents — a free, open-source Windows studio that lets Claude, ChatGPT, Cursor or any MCP/REST agent create images and videos with your own Google Flow accounts."
homepage: "https://gflow4ai.andrewbabo.com"
stars: 2180
stars_per_day: 727
forks: 69
open_issues: 2
created: 2026-12-29
pushed_at: 2027-01-01
first_seen: 2026-12-30
week: "2026-W53"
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
last_reviewed: 2026-12-30
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2027-01-05"
contributor_count: 1
engagement: "low"
issue_close_rate: 100
repo_size_kb: 13025
readme_length: 9978
bus_factor: 1
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-30"
star_history: "2026-12-30:2094,2027-01-01:2164,2027-01-02:2180"
tags:
  - github
  - "category/other"
  - "lang/typescript"
  - "topic/ai_agents"
  - "topic/chatgpt"
  - "topic/claude"
  - "topic/cursor"
  - "topic/desktop_app"
aliases:
  - "gflow4ai"
  - "andrew-babo/gflow4ai"
---

# gflow4ai

**2.1k** stars · **2.1k** stars/天 · 建立 1 天前 · TypeScript · MIT

```dataviewjs
const me = dv.page("Repos/andrew-babo--gflow4ai");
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

`個人專案`

`ai-agents` `chatgpt` `claude` `cursor` `desktop-app` `electron` `google-flow` `image-generation` `mcp` `mcp-server` `open-source` `rest-api` `veo` `video-generation` `windows`

> [!summary] 一句話摘要
> GFlow for AI Agents — a free, open-source Windows studio that lets Claude, ChatGPT, Cursor or any MCP/REST agent create images and videos with your own Google Flow accounts.

## 專案簡介

GFlow for AI Agents — a free, open-source Windows studio that lets Claude, ChatGPT, Cursor or any MCP/REST agent create images and videos with your own Google Flow accounts.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/andrew-babo--gflow4ai");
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
> const me = dv.page("Repos/andrew-babo--gflow4ai");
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
| Forks | 53 |
| Open Issues | 0 |
| Issue 解決率 | 100% (1 closed) |
| 最後推送 | 2026-12-29 |
| 建立日期 | 2026-12-29 |
| 官方網站 | [Link](https://gflow4ai.andrewbabo.com) |
| Repo 大小 | 12.7 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/andrew-babo/gflow4ai) |
| Topics | `ai-agents` `chatgpt` `claude` `cursor` `desktop-app` `electron` `google-flow` `image-generation` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "TypeScript" : 98
>     "Inno Setup" : 1
>     "CSS" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@andrew-babo](https://github.com/andrew-babo) | 6 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-29 ~ 2026-12-29）
> **活躍天數** 1 天 · **最新 commit** Release 0.5.15: verified Windows dependency and security maintenance

## README 摘錄

> [!info]- 展開查看原文 README
> # GFlow4AI
> 
> 
> ## Quick start
> 
> 1. **Install.** Windows 10 / 11 x64 with Google Chrome installed: run the installer from the [download page](https://gflow4ai.andrewbabo.com/download). It is unsigned for now: **More info → Run anyway**, and compare the SHA-256 shown on the page. [Step by step](https://gflow4ai.andrewbabo.com/docs/install).
> 2. **Add a profile.** Open **Profiles → Add profile**, give it a name and, if you want, a proxy. One profile = one Google account = its own Chrome. [Add a profile](https://gflow4ai.andrewbabo.com/docs/add-profile).
> 3. **Sign in to Google.** Click **Sign in to Google**, sign in inside the normal Chrome window that opens, then click **Done**. The app checks the session and closes Chrome. [Sign in](https://gflow4ai.andrewbabo.com/docs/sign-in-google).
> 4. **Create something.** In **Studio**, type a prompt, choose Image or Video and the model, and send. [Create a video](https://gflow4ai.andrewbabo.com/docs/create-video).
> 5. **Connect your agent (optional).** Open **Settings → API & agent**, turn the server on and create a key (`fsk_…`, shown once). Point an MCP agent at the address below, or use REST. [Setup for each agent](https://gflow4ai.andrewbabo.com/agents).
> 
> ```json
> {
>   "mcpServers": {
>     "gflow4ai": {
>       "type": "http",
>       "url": "http://127.0.0.1:47831/mcp",
>       "headers": { "Authorization": "Bearer fsk_…" }
>     }
>   }
> }
> ```
> 
> ```text
> 
> ### GFlow for AI Agents.
> 
> GFlow4AI is a free, open-source Windows app that turns your own Google Flow accounts into a creative studio — a prompt box, a durable queue and a local library — and lets Claude, ChatGPT, Cursor or any MCP or REST agent make images and videos with it.
> 
> [**Website**](https://gflow4ai.andrewbabo.com) ·
> [**Features**](https://gflow4ai.andrewbabo.com/features) ·
> [**Download**](https://gflow4ai.andrewbabo.com/download) ·
> [**Guide**](https://gflow4ai.andrewbabo.com/docs) ·
> [**For agents**](https://gflow4ai.andrewbabo.com/agents) ·
> [Changelog](CHANGELOG.md) ·
> [Tiếng Việt](docs/README-vi.md)
> 
> [](https://github.com/andrew-babo/gflow4ai/actions/workflows/ci.yml)
> 
> > GFlow4AI is in public beta. **Independent of Google:** it is not an official Google product, is not sponsored or endorsed by Google, and grants no Flow access or credits. Google Flow, Veo and Gemini are Google products. The app drives *your own* signed-in Google account; following Google's terms is your responsibility, and Google may restrict accounts that use automation.
> 
> **0.5.15 (29 Dec 2026):** installer and portable ZIP with SHA-256 on the [download page](https://gflow4ai.andrewbabo.com/download).
> 
> 
> ## One request, start to finish
> 
> You describe a scene — or your agent does. The request becomes a job in a queue that survives restarts; a free profile picks it up, GFlow4AI creates it in Google Flow through that profile's real Chrome, and the finished image or video is downloaded into a library on your disk.
> 
> 
> # then, in plain words, to the connected agent
> Check GFlow4AI's status, then make a 3-second 360p video of a paper boat floating down a rainy street. Wait for it and tell me where the file is.
> ```
> 
> 
> ## How it fits together
> 
> ```text
>   You ──▶ your agent (Claude · ChatGPT · Cursor · Codex · n8n · a script)
>                  │   MCP · REST                 asks in plain words
>                  ▼
>         ┌────────────────────────────┐   profiles, queue, characters, library,
>         │  GFlow4AI on your Windows  │   keys and logs stay on your disk
>         └────────────────────────────┘
>            │            │            │      one profile = one Google account,
>        Profile A    Profile B    Profile C  its own real Chrome and its own proxy
>            └────────────┴────────────┘
>                  ▼
>             Google Flow  (does the generating, with that account's own credits)
> ```
> 
> There is no GFlow4AI account, no server of ours in the middle and no telemetry — the only call to our website checks whether a newer version exists. The app keeps its data in `%APPDATA%\Flow Studio` (the folder and `FlowStudio.exe` keep their earlier name so existing profiles are not broken). Google, your proxy provider if you use one, and the company behind your agent still process what you send them.
> 
> 
> ## What you can do
> 
> | | |
> | --- | --- |
> | **Images and videos** | Text to image, text to video, video from a first or last frame, video from ingredient images, with the Flow models your account offers. Tested in December 2026 with Nano Banana 2 Lite / 2.1 / 3, Omni 1.2 Flash (3–15 s, 360p or 720p) and Veo 3.1 Lite. |
> | **Follow-ups** | Extend a finished video by 4 seconds, edit it with a prompt, make a higher-resolution copy, or edit a video from your computer. |
> | **A queue, not a juggling act** | Batch prompts, rotate across profiles, pause, cancel, retry. A job Flow already accepted is never submitted twice — after a crash the app only reads status and downloads. |
> | **Separate accounts, one workspace** | Every profile is a real Chrome with its own data folder and optional proxy (HTTP, HTTPS or SOCKS5). If the proxy fails, Chrome does not open, so your real IP is not exposed. |
> | **Watch every browser** | A wall of live screens for all running profiles; open one to click, type and scroll inside the app. |
> | **Characters and voices** | Keep portraits and voice choices on your computer; the app rebuilds the character in each profile's Flow when it is first needed. |
> | **Credit guards** | An estimate before you send, Flow's own price read back just before the click, and a cap per job and per day. Over the cap, the job stops with 0 credits spent. |
> | **Logo removal** | Optionally removes the visible Gemini logo from downloaded files on your own PC; the original is always kept. |
> | **English and Vietnamese** | Full interface and a built-in offline guide in both. Flow itself is recognised by icons and layout, not words, so accounts in other languages work too. |
> 
> [All features →](https://gflow4ai.andrewbabo.com/features)
> 
> 
> ## Let Flow work. Let Chrome rest.
> 
> Twenty signed-in accounts should not mean twenty open browsers.
> 
> - **After signing in**, Done checks the session and leaves Chrome closed.
> - **After work**, a profile's Chrome closes 15 seconds after its last job and after 10 unused minutes; both are settings. It reopens when new work arrives.
> - **While Flow renders**, you can choose *Keep Flow open* (default), *Chrome resting*, or *Chrome off*: once Flow has accepted a supported video job, the app closes that profile's Chrome, asks Flow for the status through the profile's own proxy, and downloads the result. [Which jobs are supported](https://gflow4ai.andrewbabo.com/docs/chrome-off-waiting).
> 
> 
> ## What your agent can do
> 
> The API is off until you turn it on, listens only on `127.0.0.1`, and every agent gets its own key. A key sees only the jobs, files and references it created, can carry a daily credit cap, and is limited to 60 requests a minute. Websites calling from a browser are always rejected.
> 
> Two ways in: [MCP](https://gflow4ai.andrewbabo.com/docs/mcp-setup) at `/mcp` with 14 tools, and [REST](https://gflow4ai.andrewbabo.com/docs/rest-api) under `/v1` with an OpenAPI 3.1 file at `/v1/openapi.json`.
> 
> Scopes build on each other: `read` (see and download) → `generate` (upload references, create and cancel) → `characters` (create and edit shared characters).
> 
> | To do this | MCP | REST |
> | --- | --- | --- |
> | See profiles, queue and credits | `flow_status` | `GET /v1/status` |
> | List models and measured prices | `flow_models` | `GET /v1/models` |
> | Upload a reference image or video | `flow_upload_reference` | `POST /v1/references` |
> | Make an image or a video | `flow_generate` | `POST /v1/jobs` |
> | Wait for the result | `flow_wait_job` | `GET /v1/jobs/{id}/wait` |
> | Extend, edit or upscale a video | `flow_extend_video` · `flow_edit_video` · `flow_upscale` | `POST /v1/outputs/{id}/extend` · `edit` · `upscale` |
> | Download a result | — (the job result carries the file) | `GET /v1/outputs/{id}/content` |
> | Use a character

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/andrew-babo/gflow4ai) · [官方網站](https://gflow4ai.andrewbabo.com)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "andrew-babo--gflow4ai"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "TypeScript" AND file.name != "andrew-babo--gflow4ai" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "andrew-babo--gflow4ai"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/andrew-babo--gflow4ai");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "andrew-babo--gflow4ai" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "andrew-babo" AND file.name != "andrew-babo--gflow4ai"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/andrew-babo--gflow4ai");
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
> const me = dv.page("Repos/andrew-babo--gflow4ai");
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
> const me = dv.page("Repos/andrew-babo--gflow4ai");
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
> const me = dv.page("Repos/andrew-babo--gflow4ai");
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
> const me = dv.page("Repos/andrew-babo--gflow4ai");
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

> **2026-12-30** — 首次收錄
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

- [[2027-01-02|2027-01-02]] — 再次上榜，2.2k stars
- [[2027-01-01|2027-01-01]] — 再次上榜，2.2k stars
- [[2026-12-30|2026-12-30]] — 首次收錄，2.1k stars
