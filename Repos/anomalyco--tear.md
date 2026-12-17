---
repo: anomalyco/tear
url: https://github.com/anomalyco/tear
owner: anomalyco
owner_type: Organization
language: TypeScript
license: MIT
description: "Deterministic simulation and model-based testing. Verify your code."
homepage: ""
stars: 1971
stars_per_day: 329
forks: 59
open_issues: 40
created: 2026-12-10
pushed_at: 2026-12-17
first_seen: 2026-12-16
week: "2026-W51"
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
last_reviewed: 2026-12-16
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 2
next_review: "2026-12-20"
contributor_count: 5
engagement: "low"
issue_close_rate: 53
repo_size_kb: 12345
readme_length: 9113
bus_factor: 1
last_release_days: 6
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-16"
star_history: "2026-12-16:1930,2026-12-17:1971"
tags:
  - github
  - "category/other"
  - "lang/typescript"
  - org
aliases:
  - "tear"
  - "anomalyco/tear"
---

# tear

**1.9k** stars · **386** stars/天 · 建立 5 天前 · TypeScript · MIT

```dataviewjs
const me = dv.page("Repos/anomalyco--tear");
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

`ORG` `v0.3.1`

> [!summary] 一句話摘要
> Deterministic simulation and model-based testing. Verify your code.

## 專案簡介

Deterministic simulation and model-based testing. Verify your code.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/anomalyco--tear");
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
> const me = dv.page("Repos/anomalyco--tear");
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
| Forks | 55 |
| Open Issues | 40 |
| Issue 解決率 | 53% (46 closed) |
| 最後推送 | 2026-12-16 |
| 建立日期 | 2026-12-10 |
| Repo 大小 | 12.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/anomalyco/tear) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "TypeScript" : 36
>     "Rust" : 32
>     "C" : 7
>     "MDX" : 6
>     "Swift" : 5
>     "C++" : 4
>     "Kotlin" : 3
>     "HTML" : 2
>     "JavaScript" : 2
>     "Python" : 2
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@jlongster](https://github.com/jlongster) | 181 |
> | [@haroon0x](https://github.com/haroon0x) | 40 |
> | [@GabrielCoelhoCruz](https://github.com/GabrielCoelhoCruz) | 11 |
> | [@kommander](https://github.com/kommander) | 10 |
> | [@kanalia7355](https://github.com/kanalia7355) | 3 |

**最新版本**：v0.3.1 (2026-12-10)

> [!info]- Release Notes
> ## What's Changed
> * plans: add Python support by @jlongster in https://github.com/anomalyco/tear/pull/4
> * license: MIT, like Anomaly's other projects by @jlongster in https://github.com/anomalyco/tear/pull/6
> 
> ## New Contributors
> * @jlongster made their first contribution in https://github.com/anomalyco/tear/pull/4
> 
> **Full Changelog**: https://github.com/anomalyco/tear/commits/v0.3.1

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-15 ~ 2026-12-16）
> **活躍天數** 2 天 · **最新 commit** fix(cli, pbt): refuse an unknown `pbt verify` --runner or --family as a usage error (#194)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#185](https://github.com/anomalyco/tear/issues/185) | browser(): after an act that starts a new document, observe  | 0 | 2 |
> | [#181](https://github.com/anomalyco/tear/issues/181) | StatsCollector keeps high-cardinality owned keys unbounded a | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> Tear
> 
> Paste this into your agent:
> 
> ```text
> Read https://raw.githubusercontent.com/anomalyco/tear/dev/skills/tear/SKILL.md and follow it. Look for bugs in this repo by writing Tear models. Only track state in a model when necessary; focus on writing quick models to find likely bugs.
> ```
> 
> **tear** is a toolkit for finding concurrency, state, and protocol bugs in real software—combining deterministic tests that drive real apps (one process, a whole system of apps, a browser component, or an app on a phone or simulator) with native multi-language property-based testing.
> 
> 
> ## Quickstart
> 
> 
> # or: cargo install --locked --git https://github.com/anomalyco/tear tear-cli
> ```
> 
> **Use it.**
> 
> ```sh
> tear init my-test --kind host --lang swift    # scaffold a SwiftPM package serving a test
> (cd my-test && swift build -j 2)
> tear test --host my-test/.build/debug/mytest --plant-bug
> tear test --host my-test/.build/debug/mytest --replay 
> ```
> 
> 
> ## What you get
> 
> - **Tests that drive your real app.** You describe the actions a user or client can take, and tear runs them in thousands of orders against the real code, checking your invariants after every step. No mocks, except for outside services like an LLM or a payment API, which tear stands in for.
> - **Concurrency on purpose.** tear can run actions at the same time and choose the order of async tasks, so check-then-act races, lost updates and double claims show up in a test instead of in production.
> - **Whole systems, deterministically.** Run a client and a server, a browser and its backend, or Workers and Durable Objects together, with tear as their network, clock and scheduler. You can also let tear choose the order of statements against a real MySQL server.
> - **Property tests in TypeScript, Rust and Swift.** Generate inputs, check a rule, and run it all inside the test runner you already use (Bun, Vitest, Jest, `node:test`, `cargo test`, Swift Testing, XCTest). All three share one engine.
> - **Shrinking.** When something fails, tear cuts it down to the smallest input or the shortest sequence of steps that still fails, so you start debugging from something you can read.
> - **Exact replay.** Every failure comes with a replay token (`tpbt2_…` for property tests, `tpbt1_…` for model tests) bound to the test that produced it. Paste it back in and you get the same failure on any machine, every time, until you fix it.
> - **A replay viewer.** Record a run and step through it with `tear view`: each action, reply and snapshot along the way. `tear view --explore` shows which paths were tried and which weren't.
> - **Built for agents.** tear ships an agent skill, so a coding agent can add a first test to your project, prove it catches a planted bug, and hand you the replay command.
> 
> 
> ### TypeScript
> 
> **Install.** `@anomaly/tear` ships the `tear` CLI (the native binary for your OS and CPU is picked automatically) and the packages your tests import.
> 
> ```sh
> npm install --save-dev @anomaly/tear     # or: bun add -d / pnpm add -D / yarn add -D @anomaly/tear
> npm install --global @anomaly/tear       # optional: a global `tear` command
> ```
> 
> The npm package's `tear` launcher is a Node.js script, so it needs Node.js 18+ on `PATH` (even if you install with Bun). On a Bun-only machine, run it with `bunx --bun tear` or `bun --bun x tear`, or install the standalone CLI with `install.sh`.
> 
> `tear test` runs `*.tear.ts` model tests in Bun, so it needs [Bun](https://bun.sh) on `PATH`, even in a Node project. Property tests run in your own test runner and don't.
> 
> **Write a test.** Tests import from `@anomaly/tear/mbt`:
> 
> ```ts
> import { test, choice, expect, assert } from "@anomaly/tear/mbt";
> ```
> 
> **Use it.**
> 
> ```sh
> npx tear init shop && (cd shop && npm install)    # scaffold a test with a planted bug
> npx tear test shop/shop.tear.ts --plant-bug       # find the bug: shrunk failure + replay command
> npx tear test shop/shop.tear.ts --replay   # reproduce it exactly
> npx tear test shop/shop.tear.ts --fixed --runs 200
> npx tear test shop/shop.tear.ts --record rec && npx tear view rec   # step through a recording
> npx tear view --explore shop/shop.tear.ts         # explore branches live
> ```
> 
> 
> ### Rust
> 
> **Install.**
> 
> ```sh
> cargo install --locked --git https://github.com/anomalyco/tear tear-cli   # the tear CLI
> ```
> 
> A Rust test is a binary using the `tear-host` crate (its `Test` trait and `serve_tests`):
> 
> ```toml
> [dependencies]
> tear-host = { git = "https://github.com/anomalyco/tear" }
> ```
> 
> **Use it.**
> 
> ```sh
> tear init my-test --kind host --lang rust     # scaffold a crate serving a test
> tear test my-test --plant-bug                 # tear builds the crate and runs it
> tear test my-test --replay 
> tear test my-test --fixed --runs 200
> ```
> 
> 
> ### Swift
> 
> **Install.** Add the package and depend on the `TearHost` product (and `TearPBT` for property tests). Releases are tagged `v`; SwiftPM reads those as ordinary semantic versions, and a URL dependency's identity is the repository name, `tear`:
> 
> ```swift
> // Package.swift
> .package(url: "https://github.com/anomalyco/tear", from: "0.3.1"),
> ```
> 
> Then name that package in each product: `.product(name: "TearHost", package: "tear")`.
> 
> Install the `tear` CLI from npm or cargo:
> 
> ```sh
> npm install --global @anomaly/tear
> 
> ### Kotlin
> 
> **Install.** Add the checkout's `hosts/kotlin` build to your project with `includeBuild("/hosts/kotlin")` — it is not published, so a tear source checkout is required (`tear init --kind host --lang kotlin` writes this for you). `:tear-host` is a pure Kotlin/JVM library (JDK 17 or later, Gradle 8.11+, zero third-party runtime dependencies), and `:tear-host-android` adds the Android/Compose adapter when an Android SDK is present.
> 
> A Kotlin test is a `TearHostApp` and a `TearTest` served by `tear-host`'s `serveTests`:
> 
> ```kotlin
> class CounterTest : TearTest {
>     override fun info() = TestInfo(id = "counter", hosts = listOf("main"))
>     override fun hosts() = mapOf("main" to { ctx: HostCtx -> CounterApp(ctx) })
>     // choices, act, reply and check
> }
> ```
> 
> **Use it.**
> 
> ```sh
> tear init my-test --kind host --lang kotlin    # scaffold a Gradle host project
> (cd my-test && ./gradlew installDist -q)
> tear test --host my-test/build/install/my-test/bin/my-test --plant-bug
> 
> # Or dial in over loopback TCP (no target file needed):
> tear test --listen 127.0.0.1:9000              # then start the host with TEAR_SOCKET=127.0.0.1:9000
> ```
> 
> 
> ### iOS and Android
> 
> An app inside a simulator, emulator or phone can't be started by tear, and it inherits none of tear's descriptors. Its host **dials in** instead: tear listens on loopback TCP (`--listen 127.0.0.1:`), the app connects and says hello, and the trial runs as it does anywhere else.
> 
> ```sh
> 
> # Start tear first: it binds loopback and waits up to 30 seconds for the host to dial in.
> tear test --listen 127.0.0.1:9000
> 
> 
> # Android, in another terminal: forward the port, then run the instrumented host test with
> 
> # the port the runner dials.
> adb reverse tcp:9000 tcp:9000
> ./gradlew :app:connectedDebugAndroidTest \
>   -Pandroid.testInstrumentationRunnerArguments.tear.port=9000
> 
> 
> # iOS: run the app or its test target from Xcode. The simulator shares the Mac's loopback,
> 
> # so its host dials 127.0.0.1:9000 directly. A physical device needs a reverse tunnel to the
> 
> # Mac, which this repository has no tested command for yet, so use the Simulator.
> ```
> 
> The iOS host is a Swift `TearHostApp` with `connectAndServe` (non-exiting, for an app or an `XCTest` bundle) and `MainActorTearHostApp` plus `MainActorHostBox` for a `@MainActor` model. The Android host is a Kotlin `TearHostApp`: `TearAndroidHostRunner` runs it from an instrumented test and `ComposeClockBridge` parks Compose's `MainTestClock`. The book's [mobile page](web/book/src/content/docs/mbt/mobile.mdx) has the full guide.
> 
> All commands print concise human-readable output on terminals and accept `--json` (plus `--out `) for scripts. Exit codes are uniform: **`0` pass, `1` fail/counterexample, `2` bounded/inconclusive, `3` usage or infrastructure

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/anomalyco/tear)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "anomalyco--tear"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "TypeScript" AND file.name != "anomalyco--tear" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "anomalyco--tear"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/anomalyco--tear");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "anomalyco--tear" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "anomalyco" AND file.name != "anomalyco--tear"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/anomalyco--tear");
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
> const me = dv.page("Repos/anomalyco--tear");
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
> const me = dv.page("Repos/anomalyco--tear");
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
> const me = dv.page("Repos/anomalyco--tear");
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
> const me = dv.page("Repos/anomalyco--tear");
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

> **2026-12-16** — 首次收錄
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

- [[2026-12-17|2026-12-17]] — 再次上榜，2.0k stars
- [[2026-12-16|2026-12-16]] — 首次收錄，1.9k stars
