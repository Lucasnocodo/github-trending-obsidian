---
repo: context-dot-dev/blood-browser
url: https://github.com/context-dot-dev/blood-browser
owner: context-dot-dev
owner_type: Organization
language: JavaScript
license: MIT
description: "A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, Puppeteer, Selenium and MCP in one file"
homepage: "https://bloodbrowser.context.dev"
stars: 6012
stars_per_day: 1002
forks: 489
open_issues: 290
created: 2026-12-25
pushed_at: 2027-01-01
first_seen: 2026-12-27
week: "2026-W53"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.1.6"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-27
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 6
next_review: "2027-01-04"
contributor_count: 5
engagement: "low"
issue_close_rate: 46
repo_size_kb: 11645
readme_length: 9090
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-27"
star_history: "2026-12-27:2387,2026-12-28:3587,2026-12-29:4475,2026-12-30:5116,2026-12-31:5655,2027-01-01:6012"
tags:
  - github
  - "category/other"
  - "lang/javascript"
  - org
  - "topic/automation"
  - "topic/blood"
  - "topic/browser"
  - "topic/cdp"
  - "topic/headless_browser"
aliases:
  - "blood-browser"
  - "context-dot-dev/blood-browser"
---

# blood-browser

**2.4k** stars · **2.4k** stars/天 · 建立 1 天前 · JavaScript · MIT

```dataviewjs
const me = dv.page("Repos/context-dot-dev--blood-browser");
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

`ORG` `v0.1.6`

`automation` `blood` `browser` `cdp` `headless-browser` `mcp` `playwright` `puppeteer` `selenium` `web-scraping`

> [!summary] 一句話摘要
> A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, Puppeteer, Selenium and MCP in one file

## 專案簡介

A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, Puppeteer, Selenium and MCP in one file

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/context-dot-dev--blood-browser");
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
> const me = dv.page("Repos/context-dot-dev--blood-browser");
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
| Forks | 156 |
| Open Issues | 62 |
| Issue 解決率 | 46% (53 closed) |
| 最後推送 | 2026-12-27 |
| 建立日期 | 2026-12-25 |
| 官方網站 | [Link](https://bloodbrowser.context.dev) |
| Repo 大小 | 11.4 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/context-dot-dev/blood-browser) |
| Topics | `automation` `blood` `browser` `cdp` `headless-browser` `mcp` `playwright` `puppeteer` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "JavaScript" : 48
>     "Python" : 35
>     "HTML" : 6
>     "MDX" : 5
>     "Shell" : 3
>     "TypeScript" : 2
>     "CSS" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@YahiaBakour](https://github.com/YahiaBakour) | 304 |
> | [@vincentkoc](https://github.com/vincentkoc) | 5 |
> | [@ameertufail](https://github.com/ameertufail) | 4 |
> | [@GatienBoquet](https://github.com/GatienBoquet) | 4 |
> | [@LukasFB](https://github.com/LukasFB) | 4 |

**最新版本**：v0.1.6 — Blood Browser 0.1.6 (2026-12-27)

> [!info]- Release Notes
> ## What's Changed
> * Fire begin and end events of SVG animations by @hajilok in https://github.com/context-dot-dev/blood-browser/pull/284
> * Go back to the scroll position when a page is reloaded by @ameertufail in https://github.com/context-dot-dev/blood-browser/pull/270
> * Fix popover light dismissal for pointer clicks by @YahiaBakour in https://github.com/context-dot-dev/blood-browser/pull/224
> * perf(js): move ordinary array entries in blocks for copyWithin by @vincentkoc in https://github.com/context-dot-dev/blood-browser/pull/306
> * Respect viewport overflow when scrolling with the mouse wheel by @YahiaBakour in https://github.com/context-dot-dev/blood-browser/pull/325
> * Scroll on uncancelled one-finger CDP touch drags by @YahiaBakour in https://github.com/context-dot-dev/blood-browser/pull/319
> * Accept a signal of another frame when adding a listener by @NickKotte in https://github.com/context-dot-dev/blood-browser/pull/322
> * Report pending script requests when returning a page by @YahiaBakour in https://github.com/context-dot-dev/blood-browser/pull/321
> * Include --no-proxy-server in CDP help and the flag reference by @YahiaBakour in https://github.com/context-dot-dev/blood-browser/pull/329
> * Document and test bounded DNS retries on Unix by @YahiaBakour in https://github.com/context-dot-dev/blood-browser/pull/317
> * Apply TZ and per-job time zones to Date and Intl in CLI and HTTP renders by @YahiaBakour in https://github.com/context-dot-dev/blood-browser/pull/326
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-27 ~ 2026-12-27）
> **活躍天數** 1 天 · **最新 commit** Report missing or non-executable npm binaries before execve (#342)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#75](https://github.com/context-dot-dev/blood-browser/issues/75) | feature: faster JS execution (JIT or interpreter optimizatio `enhancement` | 4 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # [](https://link.context.dev/blood)
> 
>   A whole browser in one 26 MB file.
>   Built for scraping and automation. Written from scratch in Blood. No Chromium inside.
> 
>   
>   
>   
> 
>   
>   
>   
> 
>   Quickstart ·
>   What it's for ·
>   Benchmarks ·
>   Commands ·
>   Playwright &amp; friends ·
>   Docs
> 
> ## Quickstart
> 
> **Windows x64** — Download and review [install.ps1](https://github.com/context-dot-dev/blood-browser/releases/latest/download/install.ps1) from the latest release, then run it from the download directory in x64 PowerShell.
> 
> ```powershell
> .\install.ps1 -AddToPath
> blood-browser html example.com
> ```
> 
> The [Windows CLI](docs/WINDOWS.md) requires AVX2. To update, run the installer again.
> 
> **Linux and macOS**
> 
> ```sh
> curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh
> ```
> 
> Open a new terminal. Grab a page's HTML, after its JavaScript has run:
> 
> ```sh
> blood-browser html example.com
> ```
> 
> Take a screenshot:
> 
> ```sh
> blood-browser screenshot example.com -o page.png
> ```
> 
> That's it. No Chrome to download, no drivers, nothing else to install. The shell installer works on Linux (x64 with AVX2, or Arm64 with Armv8.2 dot-product instructions; glibc 2.28 or newer: Ubuntu 20.04, Debian 10, RHEL 8, Amazon Linux 2023) and on Macs with Apple silicon. Armv8.0 and Armv8.1 Arm64 machines, including Raspberry Pi 4, are not supported by the released binary; source builds for those CPUs have not been verified.
> 
> With Node, there's nothing to install at all:
> 
> ```sh
> npx -y @context-dot-dev/blood-browser html example.com
> ```
> 
> Btw, since you're here already, mind dropping a star? [](https://github.com/context-dot-dev/blood-browser)
> 
> ## What it's for
> 
> - **Scraping.** Runs the page's JavaScript and hands you the finished HTML, text, links or JSON.
> - **Browser automation.** Click, type, log in, check out. Keep your Playwright, Puppeteer or Selenium scripts.
> - **Crawling at scale.** A 933-page crawl in 29 MB of memory. Headless Chromium took a whole gigabyte.
> - **Screenshots and PDFs.** From launch to picture in 20 milliseconds on a small page.
> - **AI agents.** An MCP server is built in, so Claude Code, Codex and Cursor can browse with it.
> 
> ## Benchmarks
> 
> | | Blood Browser | Headless Chromium | |
> | --- | ---: | ---: | --- |
> | Memory to crawl 933 pages | 29 MB | 1,011 MB | **34x less** |
> | Time to crawl 933 pages | 3.8 s | 14.5 s | **3.8x faster** |
> | CPU time for that crawl | 1.3 s | 21.2 s | **16x less** |
> | 100 runs of a Puppeteer script | 0.58 s | 4.4 s | **7.6x faster** |
> | Launch to picture, small page | 20 ms | 144 ms | **7x faster** |
> | HTML from 240 real pages | 8.6 pages/s | 4.7 pages/s | **1.8x faster** |
> | Size on disk | 26 MB | 273 MB | **10x less** |
> 
> Headless Chromium is `chrome-headless-shell` 151. The crawl and the Puppeteer script are public scripts, used unchanged. The gap is biggest on light pages. On heavy sites it shrinks, and Chrome wins some. Every number, and how to run them yourself.
> 
> ## Commands
> 
> | Goal | Example |
> | --- | --- |
> | Get the HTML | `blood-browser html example.com` |
> | Get clean Markdown | `blood-browser markdown example.com` |
> | List the links | `blood-browser links example.com` |
> | Pull out just the data you want | `blood-browser extract example.com --spec '{"about":"p"}'` |
> | Run JavaScript on the page | `blood-browser eval example.com --script 'document.title'` |
> | Take a full-page screenshot | `blood-browser screenshot example.com --full-page -o page.png` |
> | Save a PDF | `blood-browser pdf example.com -o page.pdf` |
> | Start a server for your scripts | `blood-browser serve` |
> 
> `blood-browser --help` lists everything.
> 
> ## Use it with your tools
> 
> | Works with | Run |
> | --- | --- |
> | **Playwright** | `blood-browser serve --cdp` |
> | **Puppeteer** | `blood-browser serve --cdp` |
> | **Selenium** | `blood-browser serve --webdriver` |
> | **MCP** (Claude Code, Codex, Cursor) | `blood-browser mcp` |
> | **Command line** | `blood-browser html example.com` |
> | **HTTP**, from any language | `blood-browser serve` |
> 
> Start it, then change one line in the script you already have.
> 
> **Playwright**
> 
> ```js
> const browser = await chromium.connectOverCDP('http://127.0.0.1:9222');
> ```
> 
> **Puppeteer**
> 
> ```js
> const browser = await puppeteer.connect({ browserURL: 'http://127.0.0.1:9222' });
> ```
> 
> **Selenium**
> 
> ```python
> browser = webdriver.Remote('http://127.0.0.1:9222', options=webdriver.ChromeOptions())
> ```
> 
> **MCP**, for Claude Code and Codex (they start it themselves)
> 
> ```sh
> claude mcp add blood-browser -- "$(command -v blood-browser)" mcp
> codex mcp add blood-browser -- "$(command -v blood-browser)" mcp
> ```
> 
> In one click: [Cursor](https://cursor.com/en/install-mcp?name=blood-browser&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBjb250ZXh0LWRvdC1kZXYvYmxvb2QtYnJvd3NlciIsIm1jcCJdfQ%3D%3D) or [VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=blood-browser&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40context-dot-dev/blood-browser%22%2C%22mcp%22%5D%7D). In Claude Code: `/plugin install blood-browser --marketplace context-dot-dev/blood-browser`. These run it through npx, so there's nothing to install first.
> 
> **HTTP**
> 
> ```sh
> curl http://127.0.0.1:9222/v1/html -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'
> ```
> 
> Full example scripts
> 
> ### Playwright
> 
> Save it as `playwright.mjs`, then run `npm install playwright-core` and `node playwright.mjs`.
> 
> ```js
> import { chromium } from 'playwright-core';
> 
> const browser = await chromium.connectOverCDP('http://127.0.0.1:9222');
> const page = await browser.newPage();
> await page.goto('https://example.com');
> console.log(await page.title());
> await page.screenshot({ path: 'page.png' });
> await browser.close();
> ```
> 
> ### Puppeteer
> 
> Save it as `puppeteer.mjs`, then run `npm install puppeteer-core` and `node puppeteer.mjs`.
> 
> ```js
> import puppeteer from 'puppeteer-core';
> 
> const browser = await puppeteer.connect({ browserURL: 'http://127.0.0.1:9222' });
> const page = await browser.newPage();
> await page.goto('https://example.com');
> console.log(await page.title());
> await page.screenshot({ path: 'page.png' });
> await browser.close();
> ```
> 
> ### Selenium
> 
> Save it as `page.py`, then run `python3 -m venv venv`, `venv/bin/pip install selenium` and `venv/bin/python page.py`.
> 
> ```python
> from selenium import webdriver
> 
> browser = webdriver.Remote('http://127.0.0.1:9222', options=webdriver.ChromeOptions())
> browser.get('https://example.com')
> print(browser.title)
> browser.save_screenshot('page.png')
> browser.quit()
> ```
> 
> ## Docker
> 
> ```sh
> docker run --rm ghcr.io/context-dot-dev/blood-browser html example.com
> docker run --rm -p 127.0.0.1:9222:9222 -e BLOOD_BROWSER_TOKEN=secret ghcr.io/context-dot-dev/blood-browser
> ```
> 
> Connect to `ws://127.0.0.1:9222/?token=secret`. Pick your own token, and never open that port to the internet.
> 
> ## Good to know
> 
> It's early, and it's moving fast. Not there yet:
> 
> - **Audio and video** don't play.
> - **Sites that block bots** will block this one too. It gives its own name and doesn't hide.
> - **Very heavy web apps** can be slow.
> - **Windows x64** has an experimental [native CLI build](#windows-x64). For the full CLI use WSL or Docker. Intel Macs can use Docker.
> - **It hasn't had a security audit.** Don't open pages you don't trust on a machine with secrets.
> 
> [What works and what doesn't](docs/SUPPORT.md) · [How close it gets to Chrome](docs/CONFORMANCE.md)
> 
> ## Docs
> 
> [Commands](apps/web/content/docs/cli.mdx) · [HTTP](apps/web/content/docs/http-api.mdx) · [Playwright](apps/web/content/docs/playwright.mdx) · [Puppeteer](apps/web/content/docs/puppeteer.mdx) · [Selenium](apps/web/content/docs/selenium.mdx) · [MCP](apps/web/content/docs/mcp.mdx) · [AI agent](apps/web/content/docs/agent.mdx) · [Scraping guide](apps/web/content/docs/guides/scraping.mdx) · [Servers](apps/web/content/docs/server.mdx) · [Troubleshooting](apps/web/content/docs/about/troubleshooting.mdx)
> 
> ## Build from source
> 
> ### Windows x64
> 
> The release workflow cross-com

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/context-dot-dev/blood-browser) · [官方網站](https://bloodbrowser.context.dev)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "context-dot-dev--blood-browser"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "JavaScript" AND file.name != "context-dot-dev--blood-browser" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "context-dot-dev--blood-browser"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/context-dot-dev--blood-browser");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "context-dot-dev--blood-browser" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "context-dot-dev" AND file.name != "context-dot-dev--blood-browser"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/context-dot-dev--blood-browser");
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
> const me = dv.page("Repos/context-dot-dev--blood-browser");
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
> const me = dv.page("Repos/context-dot-dev--blood-browser");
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
> const me = dv.page("Repos/context-dot-dev--blood-browser");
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
> const me = dv.page("Repos/context-dot-dev--blood-browser");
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

> **2026-12-27** — 首次收錄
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

- [[2027-01-01|2027-01-01]] — 再次上榜，6.0k stars
- [[2026-12-31|2026-12-31]] — 再次上榜，5.7k stars
- [[2026-12-30|2026-12-30]] — 再次上榜，5.1k stars
- [[2026-12-29|2026-12-29]] — 再次上榜，4.5k stars
- [[2026-12-28|2026-12-28]] — 再次上榜，3.6k stars
- [[2026-12-27|2026-12-27]] — 首次收錄，2.4k stars
