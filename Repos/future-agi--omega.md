---
repo: future-agi/omega
url: https://github.com/future-agi/omega
owner: future-agi
owner_type: Organization
language: TypeScript
license: Apache-2.0
description: "Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)"
homepage: "https://futureagi.com"
stars: 1567
stars_per_day: 261
forks: 55
open_issues: 114
created: 2026-12-10
pushed_at: 2026-12-17
first_seen: 2026-12-17
week: "2026-W51"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v1.4.1"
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
appearances: 1
next_review: "2026-12-20"
contributor_count: 5
engagement: "low"
issue_close_rate: 0
repo_size_kb: 129184
readme_length: 10000
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-17"
star_history: "2026-12-17:1567"
tags:
  - github
  - "category/other"
  - "lang/typescript"
  - org
  - "topic/agent_framework"
  - "topic/ai_agents"
  - "topic/autonomous_agents"
  - "topic/mcp"
  - "topic/multi_agent"
aliases:
  - "omega"
  - "future-agi/omega"
---

# omega

**1.6k** stars · **261** stars/天 · 建立 6 天前 · TypeScript · Apache-2.0

```dataviewjs
const me = dv.page("Repos/future-agi--omega");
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

`ORG` `v1.4.1`

`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`

> [!summary] 一句話摘要
> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

## 專案簡介

Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/future-agi--omega");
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
> const me = dv.page("Repos/future-agi--omega");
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
| Open Issues | 114 |
| Issue 解決率 | 0% (0 closed) |
| 最後推送 | 2026-12-17 |
| 建立日期 | 2026-12-10 |
| 官方網站 | [Link](https://futureagi.com) |
| Repo 大小 | 126.2 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/future-agi/omega) |
| Topics | `agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "TypeScript" : 89
>     "JavaScript" : 8
>     "Python" : 3
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@nik13](https://github.com/nik13) | 201 |
> | [@NVJKKartik](https://github.com/NVJKKartik) | 13 |
> | [@arjunfagi](https://github.com/arjunfagi) | 2 |
> | [@dependabot[bot]](https://github.com/dependabot[bot]) | 2 |
> | [@ruslanudintsev-ai](https://github.com/ruslanudintsev-ai) | 1 |

**最新版本**：v1.4.1 — Omega v1.4.1 (2026-12-16)

> [!info]- Release Notes
> # 1.4.1 (2026-12-16)
> 
> ## Fixed
> 
> - Claude Pro/Max subscriptions now run through the user's unmodified local Claude Code CLI via `omega chat --backend claude-code` (aliases `claude-sub`, `claude-subscription`, default `claude-opus-5-5`) and `omega code-worker chat --provider claude-code`. Omega never reads or stores Claude.ai OAuth tokens, removes direct Anthropic PKCE OAuth, and keeps all stored Anthropic OAuth tokens quarantined (`omega auth logout --claude-token` removes them). Direct OAuth sign-in remains supported for OpenAI (ChatGPT/Codex), GitHub Copilot, xAI, OpenCode, Hugging Face, Moonshot (Kimi), OpenRouter, and Google. Also includes OAuth loopback keep-alive socket teardown and the `claude-opus-5-5` Anthropic default. (@future-agi/omega, @future-agi/omega-core)
> - a sandbox-runtime forged tool whose input holds a `$` or a backtick now runs in a `LocalSandbox` that has a `commandAllowlist`. The forge passes the input as JSON in `OMEGA_FORGE_INPUT`, and the allowlist refuses an environment value that holds a command substitution, so such a call was refused before the tool started. The forge now writes `$` and the backtick as JSON `\u` escapes: the tool reads the same input, and the value holds nothing a shell could expand. (@future-agi/omega-core)
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-17 ~ 2026-12-17）
> **活躍天數** 1 天 · **最新 commit** Land approved fixes (#343)

## README 摘錄

> [!info]- 展開查看原文 README
> [](LICENSE)
> [](docs/public-docs/get-started/installation.md)
> [](#python)
> [](docs/public-docs/deploy/docker.md)
> 
> [Docs](https://docs.futureagi.com/docs/omega/) · [Install](#option-a-install-with-npm-recommended) · [Quickstart](#60-second-quickstart) · [Code Examples](#build-in-typescript-multi-agent-teams--ever-running-agents) · [Evaluations](#frontier-benchmarks) · [Comparisons](#how-omega-compares-memory--agent-harnesses) · [Architecture](#architecture) · [Why Always Omega](#why-always-omega) · [Cookbook](examples/cookbook/README.md)
> 
> ---
> 
> Many agent frameworks are built around a single request and response: you prompt, the agent answers, and the process ends. Work that spans hours or days, survives a crash, remembers across sessions, or involves a team of specialists needs more than that. Omega is built for that kind of work; [Why Omega](docs/public-docs/get-started/why-omega.md) compares it with other frameworks, including where they lead.
> 
> **Omega is the next-generation open-source TypeScript framework for long-running, proactive, ever-running agent teams built to achieve goals and self-improve.** Give an agent — or an entire autonomous organization — a goal, connect your tools and memory, and let them plan, act proactively on schedules and live events, persist across crashes, collaborate as a team, self-improve on verified outcomes, and drive real outcomes continuously.
> 
> **Python:** agents, tools and teams are defined in TypeScript (Node.js 22.18+). From Python, call a served Omega agent with the zero-dependency [`omega-client`](docs/public-docs/deploy/connect-from-python.md) (`pip install omega-client`, against `omega serve`), or run an existing Python framework agent, such as a LangGraph graph, through the [framework adapters](docs/public-docs/deploy/frameworks/index.md).
> 
> - **Goal-driven autonomy** — hand over an objective, budget, and guardrails; Omega decomposes the mission into parallel tracks, delegates to specialists, adapts around obstacles, and keeps pushing until the goal is achieved.
> - **Proactive & ever-running** — engineered for always-on agents that wake on webhooks, Slack/WhatsApp events, schedules, and sleep-time memory dreaming, surviving crashes across hours, days, and weeks via durable workflows and tenant leases.
> - **True multi-agent teams** — scale from a single powerhouse agent to coordinated societies with specialist roles, peer collaboration, structured debate, elastic crews, shared spend budgets, and live steering.
> - **Complete, unified stack** — native **Omega Memory** (`30` pluggable stores, `10M+`-token horizon with opt-in reconstructive memory `reconstructive: true`, zero vector DB), `400` OSS connectors + virtual MCP router (`-82.04%` prompt tokens), isolated Docker/browser/desktop execution, `33` model providers, `44` TypeScript packages (`33` workspace packages) + Python client, auto-updating TUI (`omega chat`), and visual Studio.
> 
>   
>   
>   
> 
> Live runtime demo with scripted stand-ins playing the models; the multi-agent orchestration, team delegation, and budget engine are real. Read the script · See TypeScript examples.
> 
> 
> ## 60-Second Quickstart
> 
> Omega runs on macOS and Linux. CI tests Linux x64; macOS has no CI job yet. On Linux, the chat shell sandbox needs unprivileged user namespaces, which Ubuntu 23.10 and later restrict by default ([Installation](docs/public-docs/get-started/installation.md#before-you-start)). Windows support is partial: CI runs only the subagent tests there, and that job doesn't block merges ([Node versions and operating systems](docs/public-docs/help/versioning.md#node-versions-and-operating-systems)).
> 
> 
> ### Option A: Install with npm (recommended)
> 
> Install the `omega` CLI from npm. It needs Node.js >=22.18.0:
> 
> ```bash
> npm i -g @future-agi/omega
> omega --version
> ```
> 
> No Node, or an older one? Homebrew installs Node for you:
> 
> ```bash
> 
> # Linux: Homebrew builds this formula from source (no bottle yet), so first run: sudo apt-get install -y build-essential
> brew install future-agi/tap/omega
> ```
> 
> Other ways to get Omega:
> 
> | Channel | Command | Use it when |
> | --- | --- | --- |
> | npx | `npx @future-agi/omega --version` | You want to try the CLI without installing it |
> | GitHub Releases installer | `curl -fsSL https://raw.githubusercontent.com/future-agi/omega/main/scripts/install-remote.sh \| sh -s -- --github` | You want a self-updating copy in `~/.local/bin/omega`, checked against `SHA256SUMS.txt` (needs the same Node as npm) |
> | Docker | `docker pull ghcr.io/future-agi/omega-server:latest` | You want the server and Studio in containers: [Option B](#option-b-docker-stack-docker-compose-up) |
> | Source | `./install.sh` in a clone | You want to work on Omega itself: [Option C](#option-c-build-from-source-cli-and-python-sdk) |
> | TypeScript libraries | `npm install @future-agi/omega-core @future-agi/omega-sdk @future-agi/omega-memory` | You build agents in code: [Build in TypeScript](#build-in-typescript-multi-agent-teams--ever-running-agents) |
> | Python client | `pip install omega-client` | You call a served agent from Python. Use a venv; Debian and Ubuntu need `python3-venv` first |
> 
> Every install command in one block
> 
> ```bash
> 
> # npm global install or zero-install npx
> npm i -g @future-agi/omega
> npx @future-agi/omega --version
> 
> 
> # Linux: Homebrew builds this formula from source (no bottle yet), so first run: sudo apt-get install -y build-essential
> brew install future-agi/tap/omega
> 
> 
> # Python client (PyPI; on PEP 668 externally-managed Linux/macOS Python, run inside a venv: python3 -m venv .venv && .venv/bin/pip install omega-client, or use uv/pipx; on Debian/Ubuntu first run sudo apt install python3-venv python3-pip)
> pip install omega-client
> 
> 
> # Or GitHub Releases installer (SHA-256 verified against SHA256SUMS.txt, self-updating → ~/.local/bin/omega; requires Node.js >=22.18.0 and exits non-zero if missing)
> 
> # install.sh installs dependencies and builds the CLI itself; run no pnpm build before it
> ./install.sh   # links standalone omega into ~/.local/bin/omega (ensure ~/.local/bin is on PATH)
> ```
> 
> Run the incident-team outage proof below with no API key:
> 
> ```bash
> node --import tsx --import ./examples/docs/_shared/preload.ts \
>   examples/docs/readme/incident-team-output.ts
> ```
> 
> Try the terminal agent offline from the checkout root with the `echo` backend:
> 
> ```bash
> omega_checkout="$PWD"
> omega() { node "$omega_checkout/packages/cli/dist/index.js" "$@"; }
> echo "hello there" | omega chat --backend echo --json
> ```
> 
> On a real backend, `omega chat` connects to 33 vendors or Vertex AI ([Terminal agent tutorial](docs/public-docs/tutorials/terminal-agent.md)). For Python clients against `omega serve`, install the zero-dependency Python 3.10+ SDK from PyPI (`pip install omega-client`) or from [`sdks/python/omega_client`](sdks/python/omega_client/README.md).
> 
> 
> ### Option C: Build from source, CLI, and Python SDK
> 
> Requires Node.js release 22.18 or later (CI tests Node 22), pnpm 10.12.1, and Git ([Installation](docs/public-docs/get-started/installation.md); expect ~4–5 min for a first cold `pnpm build`).
> 
> ```bash
> git clone https://github.com/future-agi/omega.git
> cd omega
> 
> # Or via Homebrew (macOS / Linux)
> 
> # TypeScript runtime, SDK, and Memory libraries (npm)
> npm install @future-agi/omega-core @future-agi/omega-sdk @future-agi/omega-memory
> 
> 
> # Prebuilt multi-arch container images (GHCR)
> docker pull ghcr.io/future-agi/omega-server:1.0.1   # ghcr.io/future-agi/omega-*
> 
> 
> ## Build in TypeScript: Multi-Agent Teams & Ever-Running Agents
> 
> > **Published packages:** in your own project, install and import `@future-agi/omega-*`, for example `npm install @future-agi/omega-core` and `import { agent, createOmega, defineCrew } from "@future-agi/omega-core"`. Don't install `@omega/*` from npm; that scope belongs to someone else.
> >
> > **Model key:** the snippets below call OpenAI unless you set `OMEGA_MODEL=:`, so they need `OPENAI_API_KEY` or the key of the vendor you pick ([Connect a model](#connect-a-model)). To run one live f

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/future-agi/omega) · [官方網站](https://futureagi.com)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "future-agi--omega"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "TypeScript" AND file.name != "future-agi--omega" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "future-agi--omega"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/future-agi--omega");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "future-agi--omega" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "future-agi" AND file.name != "future-agi--omega"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/future-agi--omega");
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
> const me = dv.page("Repos/future-agi--omega");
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
> const me = dv.page("Repos/future-agi--omega");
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
> const me = dv.page("Repos/future-agi--omega");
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
> const me = dv.page("Repos/future-agi--omega");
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

- [[2026-12-17|2026-12-17]] — 首次收錄，1.6k stars
