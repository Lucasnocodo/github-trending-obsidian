---
repo: anomalyco/bleed
url: https://github.com/anomalyco/bleed
owner: anomalyco
owner_type: Organization
language: N/A
license: MIT
description: "A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free, no account."
homepage: "https://bleed.build"
stars: 2267
stars_per_day: 756
forks: 126
open_issues: 24
created: 2026-12-29
pushed_at: 2027-01-02
first_seen: 2027-01-02
week: "2027-W01"
month: "2027-01"
category: "Other"
subcategory: ""
release_tag: "v0.1.0-alpha.15"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2027-01-02
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2027-01-05"
contributor_count: 1
engagement: "low"
issue_close_rate: 70
repo_size_kb: 36997
readme_length: 9358
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2027-01-02"
star_history: "2027-01-02:2267"
tags:
  - github
  - "category/other"
  - "lang/other"
  - org
  - "topic/blood"
  - "topic/design_tool"
  - "topic/graphics_editor"
  - "topic/local_first"
  - "topic/mcp"
aliases:
  - "bleed"
  - "anomalyco/bleed"
---

# bleed

**2.3k** stars · **756** stars/天 · 建立 3 天前 · N/A · MIT

```dataviewjs
const me = dv.page("Repos/anomalyco--bleed");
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

`ORG` `v0.1.0-alpha.15`

`blood` `design-tool` `graphics-editor` `local-first` `mcp` `photo-editor` `webassembly` `webgpu`

> [!summary] 一句話摘要
> A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free, no account.

## 專案簡介

A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free, no account.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/anomalyco--bleed");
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
> const me = dv.page("Repos/anomalyco--bleed");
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
| Forks | 126 |
| Open Issues | 24 |
| Issue 解決率 | 70% (56 closed) |
| 最後推送 | 2027-01-02 |
| 建立日期 | 2026-12-29 |
| 官方網站 | [Link](https://bleed.build) |
| Repo 大小 | 36.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/anomalyco/bleed) |
| Topics | `blood` `design-tool` `graphics-editor` `local-first` `mcp` `photo-editor` `webassembly` `webgpu` |

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@R44VC0RP](https://github.com/R44VC0RP) | 325 |

**最新版本**：v0.1.0-alpha.15 — Bleed v0.1.0-alpha.15 (Desktop alpha) (2027-01-02)

> [!info]- Release Notes
> Fifteenth public desktop alpha of Bleed, built from commit `2e7b9c9` (35 commits since `v0.1.0-alpha.14`).
> 
> This release brings a photo Library, more Develop tools, and RAW and metadata support to the native desktop apps, along with fixes for Windows, Linux, and agents. Native builds are written in [Blood](https://github.com/anomalyco/blood) (`v0.0.25`) with no bundled browser. Each archive includes the `bleed` CLI, bundled ICC profiles, and the slim web bundle that `bleed render` and `bleed mcp` use with your own headless Chrome or Chromium.
> 
> ### Downloads
> 
> | Platform | Archive | Signing |
> |---|---|---|
> | macOS (Apple silicon) | `Bleed-macos-arm64.zip` | Signed with Developer ID, notarized, and stapled |
> | Windows (x64) | `Bleed-windows-x86_64.zip` | **Unsigned** (bundled DXC DLLs are Microsoft-signed) |
> | Linux (x64) | `Bleed-linux-x86_64.tar.gz` | **Unsigned** |
> 
> Always-current links are also served via `https://bleed.build/download/{macos-arm64,windows-x86_64,linux-x86_64}`.
> 
> Verify checksums against `SHA256SUMS.txt`:
> 
> ```text
> 2e228f4a5c613df5680053cf77e3c7afcd20d0903b1bfeb54c1ade18b41a3bb6  Bleed-macos-arm64.zip
> 8464cb392930056be2703d4fa530ae2c852c7b66442f11e46cb8ae1fda819675  Bleed-windows-x86_64.zip
> d8dcf0a5861a37bdd5064aced32d1112488a1ed21a8323047ebdfc17df044aea  Bleed-linux-x86_64.tar.gz
> ```
> 
> ### New since `v0.1.0-alpha.14`
> 
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2027-01-02 ~ 2027-01-02）
> **活躍天數** 1 天 · **最新 commit** docs: add What's new entries for Develop tone and perspective fixes

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#55](https://github.com/anomalyco/bleed/issues/55) | Plugin and extension support | 1 | 0 |
> | [#20](https://github.com/anomalyco/bleed/issues/20) | Desktop app scaling `enhancement` | 1 | 2 |
> | [#80](https://github.com/anomalyco/bleed/issues/80) | Windows ARM64 build support + Traditional Chinese (Taiwan) l `enhancement` | 0 | 0 |
> | [#79](https://github.com/anomalyco/bleed/issues/79) | No disk-write path to export >60 MB documents from Desktop L | 0 | 0 |
> | [#74](https://github.com/anomalyco/bleed/issues/74) | Uniability to Paste SOME Images from Clipboard `bug` | 0 | 2 |

## README 摘錄

> [!info]- 展開查看原文 README
> # Bleed
> 
> **A design tool in your browser.**
> Layout, photo editing, live shaders, and code share one canvas.
> People and agents can work on the same file.
> 
> [**Open the editor**](https://bleed.build/app) &nbsp;·&nbsp; [Website](https://bleed.build) &nbsp;·&nbsp; [Agent docs](https://bleed.build/llms.txt) &nbsp;·&nbsp; [Report an issue](https://github.com/anomalyco/bleed/issues/new/choose)
> 
> Bleed is free and needs no account. Your files stay on your computer, in browser storage, a folder, or a `.bleed` file. It is written in [Blood](https://github.com/anomalyco/blood) (~88% of the repo, ~285k lines; compiled to WebAssembly for the web and native binaries for desktop).
> 
> **Desktop (alpha).** Native builds for [macOS](https://bleed.build/download/macos-arm64) (Apple silicon), [Windows](https://bleed.build/download/windows-x86_64) (x64), and [Linux](https://bleed.build/download/linux-x86_64) (x64), with the `bleed` command included. See [Releases](https://github.com/anomalyco/bleed/releases) for signing and install notes.
> 
> 
> ## One canvas, four ways to work
> 
>   
>     
>       
>       Design
>       Auto layout and CSS Grid, components, variable modes, pen, bend, and knife tools, live booleans, gradient meshes, image tracing, and prototypes with Morph.
>     
>     
>       
>       Photo
>       Selections, masks, brushes, healing, liquify, 52 non-destructive adjustments and filters, 3D LUTs, and background removal that runs on your GPU. Develop adds curves, color wheels, perspective, and masks, and Library keeps ratings, albums, and batch export.
>     
>   
>   
>     
>       
>       Shaders
>       14 built-in GPU fills for any shape, plus your own WGSL with its parameters as sliders.
>     
>     
>       
>       Code
>       Copy CSS, HTML, Tailwind, React, SwiftUI, Blood, or W3C DTCG tokens. Turn HTML, CSS, and Tailwind into editable layers.
>     
>   
> 
> | | |
> |---|---|
> | **Opens** | `.bleed`, `.fig`, `.psd`, `.pdf`, `.ai`, `.eps`, `.dxf`, `.svg`, HTML, images, `.dng`, and some `.arw` and `.cr2` RAW files |
> | **Exports** | `.bleed`, layered PSD, SVG, PDF, PDF/X (beta), `.ai`, EPS, DXF, PNG, JPG, and WebP |
> | **Fonts** | 4,437 families you can search by feeling, plus installed fonts and any `.woff2` |
> | **Renderer** | WebGPU, with a WebGL2 fallback |
> | **Size** | 5.50 MiB for the core editor, compressed with Brotli (optional workers load on demand) |
> 
> 
> ## Work with an agent
> 
> Add Bleed to any MCP client once:
> 
> ```json
> {
>   "mcpServers": {
>     "bleed": {
>       "type": "http",
>       "url": "https://bleed.build/mcp"
>     }
>   }
> }
> ```
> 
> Then, in the editor, choose **Agents → Connect agent** and give your agent the `bdp_...` code. It calls `project_connect` to join the file you have open. With no file yet, `project_create` returns a link to a new one.
> 
> - **You set the access.** Read, comment, or edit, for 15 minutes to 24 hours. The default is 4 hours.
> - **It sees what it made.** Renders can number every layer, with an ID and a box for each.
> - **You can take it back.** Undo a whole agent turn in one click.
> - **It has the full tool.** 105 document tools, 7 project tools, and 623 RPC commands. 157 design rules check an agent's work and never apply to people.
> 
> To work without a browser open, use `bleed mcp` from the [command line](#command-line). The agent skill is in [`skills/bleed-design/SKILL.md`](skills/bleed-design/SKILL.md).
> 
> 
> ## Your files stay with you
> 
> There are no accounts, no central database, no cookies, and no client-side telemetry. The hosted server keeps aggregate daily page-view, download, and rough returning-visitor counts on the server (opt-in via `BLEED_STATS_FILE`, using keyed 31-day IP hashes in a private sidecar file, with no raw IP addresses stored in stats). Packaged desktop builds check `https://anoma.ly/release/bleed/desktop/.json` at launch and hourly with a plain HTTPS GET (no install ID or query string; set `BLEED_NO_UPDATE_CHECK=1` to disable). No design files are stored on our server.
> 
> | Way to share | How it works |
> |---|---|
> | **Snapshot link** `#s=` | A whole small file, in the part of the URL that browsers don't send to a server. |
> | **One-time drop** `#drop=` | An encrypted copy, held in memory only. It is deleted on first open, or after 30 minutes. |
> | **Live room** `#room=` | End-to-end encrypted, for up to 64 people. Small rooms connect peer to peer with WebRTC. Otherwise a relay passes encrypted data through memory. |
> | **Direct** | Two people connect with no relay and compare a 6-digit code. Works on the same network. |
> | **File or folder** | Send a `.bleed`, or save a folder of plain text you can diff and commit. |
> 
> The key to a drop or a room is in the link, so anyone with the link can open it. The relay never gets the key. It keeps room data for an hour at most, and wipes it 60 seconds after the room empties.
> 
> **Agent sessions.** With `bleed mcp`, the key in a `bdp_...` code stays on your machine and requests are end-to-end encrypted. If you give the code to `https://bleed.build/mcp` instead, the server does the encryption for you in memory, so it can read those requests as they pass through.
> 
> **Offline.** After your first visit, a service worker keeps the editor, its bundled fonts, and core assets on your device, so `bleed.build/app` reloads without a connection. The optional 43 MB cutout model and catalog fonts are kept once you've used them. Live rooms, drops, and fonts you haven't loaded yet need a connection.
> 
> **Feedback.** The in-app form is optional. It sends what you type only when you submit it, and nothing can be read back through the server.
> 
> 
> ## Command line
> 
> The `bleed` command creates, edits, renders, and shares files with no browser window. [Build it from source](#build-from-source) first.
> 
> ```sh
> bleed new poster.bleed --sample showcase        # start from a sample
> bleed --file poster.bleed render -o look.png    # render it to a PNG
> bleed --file poster.bleed exec doc.info         # run any RPC command
> bleed --file poster.bleed unpack --out poster   # unpack to a folder you can commit
> bleed pack --dir poster -o poster-copy.bleed    # and pack it again
> bleed share poster.bleed                        # get a link
> bleed mcp                                       # local MCP server for an agent
> bleed --catalog lib.db init                     # create a photo library
> bleed --catalog lib.db import photos            # add a folder of photos to it
> ```
> 
> Renders use WebGPU and real fonts when Chrome is installed, and a CPU renderer when it isn't. `bleed --help` lists everything else.
> 
> 
> ## Run your own
> 
> With Docker:
> 
> ```sh
> git clone https://github.com/anomalyco/bleed.git
> cd bleed
> docker build -t bleed .
> docker run --rm -p 127.0.0.1:48995:48995 bleed
> ```
> 
> Open . The build downloads the Blood toolchain and the cutout model, and checks both against pinned hashes.
> 
> For a public server, [`docker-compose.yml`](docker-compose.yml) has a read-only, unprivileged setup. Put an HTTPS proxy in front of it, and set `BLEED_ALLOWED_ORIGINS` to your own domain. In-app feedback stays off until you set `BLEED_FEEDBACK_FILE`.
> 
> 
> ## Build from source
> 
> The build scripts are set up for a Mac with Apple silicon and [Homebrew](https://brew.sh). On Linux, use Docker.
> 
> From a clone of this repo:
> 
> ```sh
> brew install llvm@22 lld@22 binaryen
> 
> 
> # Blood v0.0.25
> mkdir -p .toolchain/blood-0.0.25
> curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.25/blood-0.0.25-macos-arm64.tar.gz \
>   | tar -xz -C .toolchain/blood-0.0.25
> 
> ./scripts/b pkg fetch
> ./scripts/build.sh
> ./target/blood-design serve
> ```
> 
> Open . The command-line tool is the same binary, so an alias gives you `bleed`:
> 
> ```sh
> alias bleed="$PWD/target/blood-design"
> export BLEED_DIST="$PWD/dist"
> ```
> 
> `./scripts/build.sh --dev` is quicker to build and slower to run. To build the native desktop app on macOS or Linux, run `./scripts/build-desktop.sh` (writes `target/desktop/bleed-desktop`; use `./scripts/package-desktop.sh macos --adhoc` or `linux` to package). On Windows, use `scripts\build-desktop.ps1` and `scripts\package-des

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/anomalyco/bleed) · [官方網站](https://bleed.build)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "anomalyco--bleed"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "N/A" AND file.name != "anomalyco--bleed" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2027-W01" AND file.name != "anomalyco--bleed"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/anomalyco--bleed");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "anomalyco--bleed" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "anomalyco" AND file.name != "anomalyco--bleed"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/anomalyco--bleed");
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
> const me = dv.page("Repos/anomalyco--bleed");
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
> const me = dv.page("Repos/anomalyco--bleed");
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
> const me = dv.page("Repos/anomalyco--bleed");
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
> const me = dv.page("Repos/anomalyco--bleed");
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

> **2027-01-02** — 首次收錄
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

- [[2027-01-02|2027-01-02]] — 首次收錄，2.3k stars
