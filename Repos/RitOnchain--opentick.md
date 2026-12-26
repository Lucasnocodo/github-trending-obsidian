---
repo: RitOnchain/opentick
url: https://github.com/RitOnchain/opentick
owner: RitOnchain
owner_type: User
language: HTML
license: MIT
description: "Open-source TradingView alternative in one native binary, written in Anthropic's Rattle. 130 KB UI, ~8 MB RAM, 0 dependencies. No signup, no API keys."
homepage: "https://x.com/RitOnchain"
stars: 1658
stars_per_day: 276
forks: 232
open_issues: 8
created: 2026-12-19
pushed_at: 2026-12-20
first_seen: 2026-12-26
week: "2026-W52"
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
last_reviewed: 2026-12-26
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-29"
contributor_count: 1
engagement: "medium"
issue_close_rate: 71
repo_size_kb: 683
readme_length: 9973
bus_factor: 1
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-26"
star_history: "2026-12-26:1658"
tags:
  - github
  - "category/other"
  - "lang/html"
  - "topic/anthropic"
  - "topic/rattle"
  - "topic/self_hosted"
  - "topic/tradingview_alternative"
aliases:
  - "opentick"
  - "RitOnchain/opentick"
---

# opentick

**1.7k** stars · **276** stars/天 · 建立 6 天前 · HTML · MIT

```dataviewjs
const me = dv.page("Repos/RitOnchain--opentick");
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

`anthropic` `rattle` `self-hosted` `tradingview-alternative`

> [!summary] 一句話摘要
> Open-source TradingView alternative in one native binary, written in Anthropic's Rattle. 130 KB UI, ~8 MB RAM, 0 dependencies. No signup, no API keys.

## 專案簡介

Open-source TradingView alternative in one native binary, written in Anthropic's Rattle. 130 KB UI, ~8 MB RAM, 0 dependencies. No signup, no API keys.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/RitOnchain--opentick");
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
> const me = dv.page("Repos/RitOnchain--opentick");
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
| Forks | 232 |
| Open Issues | 8 |
| Issue 解決率 | 71% (20 closed) |
| 最後推送 | 2026-12-20 |
| 建立日期 | 2026-12-19 |
| 官方網站 | [Link](https://x.com/RitOnchain) |
| Repo 大小 | 683 KB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/RitOnchain/opentick) |
| Topics | `anthropic` `rattle` `self-hosted` `tradingview-alternative` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "HTML" : 73
>     "JavaScript" : 26
>     "Starlark" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@RitOnchain](https://github.com/RitOnchain) | 11 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-19 ~ 2026-12-20）
> **活躍天數** 2 天 · **最新 commit** Harden the server and engine (issues #2, #4–#20)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#29](https://github.com/RitOnchain/opentick/issues/29) | Would you publish opentick_indicators as a package? | 0 | 0 |
> | [#25](https://github.com/RitOnchain/opentick/issues/25) | Immediate fills skip the margin check at the execution price | 0 | 0 |
> | [#26](https://github.com/RitOnchain/opentick/issues/26) | i64 overflow in engine money math: price × qty truncates and | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # ◢ OpenTick
> 
> **A lightweight, self-hosted, open-source alternative to TradingView, written in Anthropic's [Rattle](https://github.com/anthropics/rattle).**
> 
> The whole terminal UI is **130 KB**, 30 days of live data for 4 markets takes **about 8 MB of RAM**, and it has **0 dependencies**.
> 8 timeframes · 8 indicators · 11 drawing tools · price alerts · bar replay · depth of market · paper trading.
> One native binary. No signup, no API keys.
> 
> [](LICENSE)
> [](https://github.com/anthropics/rattle)
> [](#run-it-natively)
> [](https://github.com/RitOnchain/opentick/actions/workflows/ci.yml)
> [](https://x.com/intent/follow?screen_name=RitOnchain)
> 
> **[▶ Live demo](https://ritonchain.github.io/opentick/)** · [Run it natively](#run-it-natively) · [API](#http-api) · [How it's built](#how-its-built) · **[Follow the creator](https://x.com/intent/follow?screen_name=RitOnchain)**
> 
> 
> ## Features
> 
> | | |
> |---|---|
> | **Charts** | Candlesticks with volume, 8 timeframes (1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w), pan, zoom, pinch-zoom on touch, crosshair with OHLC readout, last-price, bid and ask tags |
> | **Indicators** | SMA, EMA, Bollinger Bands, VWAP (daily session), RSI, MACD (12, 26, 9), Stochastic, ATR, each with adjustable periods |
> | **Drawing tools** | Trend line, ray, extended line, horizontal line, vertical line, rectangle, Fibonacci retracement, long position, short position (risk:reward), measure, text note, magnet snapping to OHLC. Drawings are stored in time and price, so they stay on the level they mark across timeframes |
> | **Price alerts** | Put an alert on any horizontal line, trend line or ray. The server watches every tick and notifies you when price crosses it (with a 30-second cooldown) |
> | **Bar replay** | Pick any bar, hide everything after it, and play the chart forward at 1×, 2×, 5× or 10×, or step bar by bar. Replay moves the chart only: orders, positions and alerts keep running on current prices |
> | **Paper trading** | $100,000 account. Market, Limit, Stop and Stop-Limit orders, stop loss and take profit, partial and full closes, editable SL/TP, 10× margin, 0.04% fees on entry and exit, order lines on the chart, fills and trade history. Margin is checked again when a pending order fills, and positions are liquidated (biggest loss first) if equity falls below half the margin they use. Money is fixed-point (micro-dollars), so balances never drift |
> | **Depth of market** | 14-level L2 ladder with cumulative size, spread and order-book imbalance |
> | **Watchlist** | BTCUSD, ETHUSD, SOLUSD and XRPUSD with live prices and 24-hour change |
> | **Mobile** | The layout stacks on phones, and charts pan and pinch-zoom by touch |
> 
> The live demo uses real Binance prices. The native binary uses a built-in, reproducible data generator, so it works offline with no API key. To plug in a real exchange, implement the `MarketDataProvider` trait in [`crates/adapters`](crates/adapters/src/lib.rt).
> 
> 
> ## HTTP API
> 
> Parameters go in the query string. Prices and quantities are decimals.
> 
> | Method | Path | Parameters |
> |---|---|---|
> | GET | `/api/health` | |
> | GET | `/api/instruments` | |
> | GET | `/api/candles` | `symbol`, `tf` (`1m` … `1w`), `limit` (10-5000), optional periods `sma`, `ema`, `bb`, `bbk`, `rsi`, `atr`, `stochk`, `stochd` |
> | GET | `/api/dom` | `symbol`, `levels` (1-50) |
> | GET | `/api/account` | |
> | GET | `/api/stream` | Server-Sent Events, twice a second: quotes, account and events (`alert`, `close` for SL/TP hits and liquidations, `rejected` for pending orders that lacked margin when their price came) |
> | POST | `/api/orders` | `symbol`, `side` (required: `LONG`/`BUY` or `SHORT`/`SELL`), `kind` (`MARKET`, `LIMIT`, `STOP`, `STOP_LIMIT`), `qty`, `price`, `stop`, `sl`, `tp` |
> | POST | `/api/orders/cancel` | `id` |
> | POST | `/api/positions/close` | `id`, `qty` (a positive amount; omit it to close the whole position) |
> | POST | `/api/positions/modify` | `id`, `sl`, `tp` |
> | POST | `/api/account/reset` | |
> | GET / POST | `/api/alerts` | List: `symbol`. Create: `symbol`, `kind` (`horizontal`, `trendline`, `ray`, `extended`), `p1`, `t1`, `p2`, `t2`, `label` |
> | POST | `/api/alerts/delete` | `id` |
> | GET / POST | `/api/replay` | `symbol`, `action` (`start`, `play`, `pause`, `step`, `speed`, `seek`, `stop`), `tf`, `index`, `value`. Replay moves the chart only |
> 
> Every `POST` needs the `X-OpenTick` header (see [Security](#security)); with `OPENTICK_TOKEN` set, every call also needs `X-OpenTick-Token`. Prices (`price`, `stop`, `sl`, `tp`) must be multiples of the instrument's `tick` from `/api/instruments`. In `/api/account`, orders carry `status` and `triggered` (a Stop-Limit whose stop was hit, now resting at its limit), closed trades carry `partial` and `remaining` (a partial close leaves the position open), and `rejected` lists pending orders the engine could not fill.
> 
> ```sh
> curl -X POST -H "X-OpenTick: 1" "http://127.0.0.1:8080/api/orders?symbol=1&side=LONG&kind=MARKET&qty=0.1&sl=95000&tp=110000"
> ```
> 
> 
> ## Why OpenTick
> 
> - **Tiny.** The whole terminal UI, chart engine included, is a single ~130 KB HTML file compiled into the binary. Live market state for four symbols is about 8 MB of RAM (30 days of one-minute candles plus two years of daily candles).
> - **No dependencies.** No npm, no CDN, no framework, no database. Rattle has no package manager, so the server uses only Rattle's own standard library.
> - **Fast.** On the author's own 32 GB x86-64 Linux machine, the Rattle build ran about 10× faster than Rust.
> - **Checked by a machine.** Rattle proves the code memory-safe down to the x86-64 executable, and the core domain types carry `requires` / `ensures` contracts checked by the AnTT proof assistant.
> - **Yours.** It runs on your machine. Your drawings and settings stay in your browser.
> 
> 
> ## OpenTick in numbers
> 
> | | |
> |---|---|
> | Terminal UI, chart engine included | **130 KB**, one HTML file compiled into the binary |
> | Market data in memory | **about 8 MB** for 4 markets: 30 days of 1-minute candles plus 2 years of daily |
> | Runtime dependencies | **0**: no npm, no CDN, no framework, no database |
> | Install steps for users of the binary | **1**: copy one file and run it |
> | Docker image | **`FROM scratch`**: the binary and nothing else |
> | Rattle source | **about 3,600 lines** in 9 crates and their tests |
> | Live demo | runs in your browser tab with **no server at all** |
> 
> 
> ## Try it in your browser
> 
> Open the **[live demo](https://ritonchain.github.io/opentick/)**. GitHub Pages can't run a native binary, so the page runs [`web/engine.js`](web/engine.js) instead: a line-for-line JavaScript port of the Rattle crates that answers the same API inside your tab.
> 
> The demo shows **real BTC, ETH, SOL and XRP prices** (against USDT): candles, live trades, best bid and ask, and the order book come from Binance's free public market data, which needs no API key. Your browser connects to Binance directly, so the demo has no server and costs nothing to run. Trading is always paper trading. If Binance can't be reached from your network, the demo switches to simulated prices. The badge at the top right always says which you're seeing: `LIVE · BINANCE DATA`, `DEMO · SIMULATED DATA` or `LIVE · NATIVE SERVER`. If the Binance stream goes quiet for 15 seconds, the badge shows `LIVE · RECONNECTING…`, prices stop moving your paper account until data flows again, and the stream reconnects on its own.
> 
> 
> ## Run it natively
> 
> OpenTick builds with Rattle, which runs on **x86-64 Linux** only. You need a CPU with AVX2, gcc, [Bazelisk](https://bazel.build/install/bazelisk) installed as `bazel`, and [rustup](https://rustup.rs). Bootstrapping the Rattle compiler is a one-time step that takes 4 to 6 hours and 32 GiB of RAM. After that, builds need 16 GiB.
> 
> ```sh
> 
> # 1. Rattle, next to this repository (OpenTick finds it at ../rattle/rattle)
> git clone https://github.com/anthropics/rattle.git
> (cd rattle/antt && rustup target add x86_64-unknown-linux-musl)
> (cd rattle/rattle && ./bootstrap.sh)          # once: 4-6 hou

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/RitOnchain/opentick) · [官方網站](https://x.com/RitOnchain)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "RitOnchain--opentick"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "HTML" AND file.name != "RitOnchain--opentick" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W52" AND file.name != "RitOnchain--opentick"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/RitOnchain--opentick");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "RitOnchain--opentick" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "RitOnchain" AND file.name != "RitOnchain--opentick"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/RitOnchain--opentick");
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
> const me = dv.page("Repos/RitOnchain--opentick");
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
> const me = dv.page("Repos/RitOnchain--opentick");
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
> const me = dv.page("Repos/RitOnchain--opentick");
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
> const me = dv.page("Repos/RitOnchain--opentick");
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

> **2026-12-26** — 首次收錄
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

- [[2026-12-26|2026-12-26]] — 首次收錄，1.7k stars
