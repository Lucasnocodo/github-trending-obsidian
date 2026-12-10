---
repo: QwinkleTee/fastsh
url: https://github.com/QwinkleTee/fastsh
owner: QwinkleTee
owner_type: User
language: Rust
license: MIT
description: "Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe"
homepage: ""
stars: 1805
stars_per_day: 451
forks: 110
open_issues: 7
created: 2026-12-06
pushed_at: 2026-12-10
first_seen: 2026-12-10
week: "2026-W50"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v1.4.2"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-10
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-13"
contributor_count: 5
engagement: "low"
issue_close_rate: 82
repo_size_kb: 4670
readme_length: 9668
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-10"
star_history: "2026-12-10:1805"
tags:
  - github
  - "category/other"
  - "lang/rust"
aliases:
  - "fastsh"
  - "QwinkleTee/fastsh"
---

# fastsh

**1.8k** stars · **451** stars/天 · 建立 4 天前 · Rust · MIT

```dataviewjs
const me = dv.page("Repos/QwinkleTee--fastsh");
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

`v1.4.2`

> [!summary] 一句話摘要
> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

## 專案簡介

Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/QwinkleTee--fastsh");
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
> const me = dv.page("Repos/QwinkleTee--fastsh");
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
| Forks | 110 |
| Open Issues | 7 |
| Issue 解決率 | 82% (31 closed) |
| 最後推送 | 2026-12-10 |
| 建立日期 | 2026-12-06 |
| Repo 大小 | 4.6 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/QwinkleTee/fastsh) |

> [!info]- 主要依賴
> `Cargo.toml` 中的核心套件：
> `name` `version` `edition` `rust-version` `license` `description` `repository` `readme` `keywords` `categories` `aho-corasick` `anyhow` `clap` `deno_task_shell` `encoding_rs`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Rust" : 95
>     "HTML" : 4
>     "PowerShell" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@QwinkleTee](https://github.com/QwinkleTee) | 108 |
> | [@walsoup](https://github.com/walsoup) | 4 |
> | [@qryuu](https://github.com/qryuu) | 4 |
> | [@MysteriousmanA](https://github.com/MysteriousmanA) | 1 |
> | [@chow651](https://github.com/chow651) | 1 |

**最新版本**：v1.4.2 (2026-12-09)

> [!info]- Release Notes
> ### Quick Install & SHA-256 Verification (Windows 10/11 `x86_64` & `ARM64`)
> 
> Download `fastsh-windows-x86_64.exe` (Intel/AMD) or `fastsh-windows-arm64.exe` (Snapdragon / Windows on ARM). Prebuilt binaries are compiled directly on GitHub Actions (`windows-latest` / `windows-11-arm`, `+crt-static`) and are not yet Authenticode-signed, so Windows SmartScreen may prompt on first run. Verify the checksum before running, or build locally from source with `cargo build --release --locked`.
> 
> ```powershell
> # 1. Verify SHA-256 against SHA256SUMS.txt (replace x86_64 with arm64 on Snapdragon/ARM64)
> Get-FileHash .\fastsh-windows-x86_64.exe -Algorithm SHA256
> 
> # 2. Preview detected AI agents without editing anything
> .\fastsh-windows-x86_64.exe install --dry-run
> 
> # 3. Install to %LOCALAPPDATA%\fastsh\fastsh.exe and wire MCP configs (.fastsh.bak backups)
> .\fastsh-windows-x86_64.exe install --with-rules
> ```
> 
> 
> **Full Changelog**: https://github.com/QwinkleTee/fastsh/compare/v1.4.1...v1.4.2

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-09 ~ 2026-12-10）
> **活躍天數** 2 天 · **最新 commit** feat(metrics,ui,cli): add custom --from/--to date range filter with i18n (#78)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#86](https://github.com/QwinkleTee/fastsh/issues/86) | [bug] Built-in `echo`/`printf` piped into another command de `bug` | 0 | 0 |
> | [#83](https://github.com/QwinkleTee/fastsh/issues/83) | [bug] `x=$(cmd)` always exits 0 — `&&`, `||` and `$?` never  `bug` | 0 | 2 |
> | [#82](https://github.com/QwinkleTee/fastsh/issues/82) | [data loss] `sed -i` on main replaces non-UTF-8 bytes with U `bug` | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # fastsh
> 
> **Run AI coding agents on Windows at Linux speed — in one standalone `.exe`.**
> 
> ---
> 
> 
> ### 2. Real AI Agent Speedups & Lower API Cost
> 
> Identical 22-check Windows 11 workload (`django/django` inventory + symbol counts, 60k log analytics, orphaned background-child pipe stall, and 8 live Rust doc fetches):
> 
> | Agent | Wall Time | Tool Exec Time | Calls / Turns | Savings |
> | --- | ---: | ---: | ---: | --- |
> | **Antigravity IDE** | `61.5 s →` **`20.9 s`** (**2.9×**) | `38.0 s →` **`1.0 s`** (**38×**) | `12 calls →` **`1 batch`** | `4.1 KB` inline payload (zero spill) |
> | **Claude Code CLI** | `39.1 s →` **`21.3 s`** (**1.8×**) | `25.2 s →` **`0.75 s`** (**34×**) | `11 calls →` **`2 calls`** | **`$0.43 → $0.22` (`-48%` API spend)** |
> | **Claude Desktop** | `31.6 s →` **`18.9 s`** (**1.7×**) | `12.6 s →` **`0.72 s`** (**18×**) | `5 turns →` **`3 turns`** | `-40%` wall time |
> 
> See [`BENCHMARKS.md`](BENCHMARKS.md) for reproducible commands, recorded video runs, and footnotes.
> 
> ---
> 
> 
> ## Built-In Utilities That Reduce Context & API Cost
> 
> - **Smart web & output distillation (``, and adds a Windows Start Menu shortcut; pass `--only ` to configure a subset).
> - **Enforced by default (`--with-rules`):** Writes task-based usage and output-budget rules for Antigravity (`always_on`), Claude Code, Codex CLI, ZCode, DSH, Grok, Hermes, OpenCode, Oh-My-Pi, Pi, OpenClaw, MiniMax Code, Kimi Code, Copilot CLI, CodeBuddy (incl. WorkBuddy Code), and Qoder CLI — plus lightweight `PreToolUse` enforcement hooks/guards for Antigravity, Claude Code (`Bash|PowerShell`), ZCode, DSH, Oh-My-Pi, and Pi — gated strictly on `fastsh` MCP being detected and configured for that host (`--no-hooks` installs rules without hooks or `# allow-shell` guidance; add `# allow-shell` or set `FASTSH_DISABLE_HOOK=1` to bypass active hooks).
> - **Clean CLI piping & `fetch` parity (`fastsh run`):** Writes command stdout verbatim to stdout and stderr to stderr — the timing footnote prints only to stderr in interactive terminals (suppress with `-q` / `--quiet` or `FASTSH_QUIET=1`), so redirects (`> file`) and pipelines (`| wc -l`) stay uncorrupted. Unpiped `fastsh run "fetch "` returns the same compact structural map as MCP `run` (pass `--max-chars 0` for full distilled markdown, or `--raw` for the raw response without HTML-to-markdown or smart digest).
> - **Non-UTF-8 Windows console & legacy-file safety:** Decodes valid UTF-8 zero-copy, automatically falls back to the active Windows console/OEM/CJK code page (CP936/CP932/CP949/CP950/IBM866/CP125x) for non-UTF-8 child stdout and built-in reads, honors `FASTSH_FALLBACK_ENCODING=` (or `none` to disable fallback and silence the encoding hint) across child processes, sessions, and built-ins (`cat`, `rg`, `slice`, `awk`, `sed`, `diff`, …), preserves raw bytes across pipes and redirects inside `fastsh` (e.g. `fastsh run "cat a > b"`) as well as binary stdout redirected from CLI `fastsh run` (while outer redirects of non-UTF-8 text emit decoded UTF-8), and prints a one-line stderr warning whenever non-binary text still requires lossy replacement.
> - **Reversible & zero-trust:** `fastsh update [--check]` lets you explicitly check for and apply SHA-256-verified GitHub releases in place (never runs automatically), and `fastsh uninstall` cleanly removes MCP entries, rules, `fastsh` hooks, and the Start Menu shortcut. Prebuilt binaries compile on GitHub Actions (not yet Authenticode-signed, so SmartScreen may prompt once) — verify `SHA256SUMS.txt` or build locally in 3 lines:
> 
> ```powershell
> cargo test --locked
> cargo build --release --locked
> .\target\release\fastsh.exe doctor
> ```
> 
> ---
> 
> 
> ## Why AI Agents Are Slow on Windows
> 
> AI coding agents are significantly slower on Windows than on Linux for two direct technical reasons:
> 
> 1. **Every command starts a new shell process.** Each tool call launches a new PowerShell or Git Bash process from scratch. OS process creation, Windows Defender scanning, and shell startup add **~150 ms+** of delay before any command executes, repeated for every single command.
> 2. **Agents keep waiting after a command finishes.** Even when a command completes in milliseconds, if a spawned background process leaves stdout or stderr open, the agent does not receive an EOF signal. It waits until the shell hits its maximum timeout and closes (`25–60 s`).
> 
> 
> ## It's.. Really Really Fast. Take a look at the benchmarks.
> 
> 
> ## How `fastsh` Fixes These Problems
> 
> Instead of spawning a new Windows shell for every tool call, your AI agent sends its commands to a single already-running program: **`fastsh`**. Because `fastsh` stays open from the start, per-command shell startup is eliminated completely, and the agent is notified the instant each command finishes with its output ready — eliminating `25–60 s` pipe-hang stalls and seconds of repeated startup delay per task.
> 
> - **59 built-in commands provided:** Common developer tools (`rg`, `fd`, `awk`, `jq`, `sed`, `diff`, `outline`, `slice`, `date`, `hostname`, `whoami`, `printenv`, `time`, `fetch`, …) execute directly inside `fastsh` with a live-invalidated **64 MB RAM cache** — zero child processes spawned. For example, `outline --match 'fn run_' src` lists matching Rust function declarations with their paths and line numbers.
> - **Instant command/tool completion:** As soon as a command exits, `fastsh` returns its output to the agent immediately. If an external command leaves background child pipes open, `fastsh` closes those handles after **150 ms** instead of waiting out a `25–60 s` timeout.
> - **Parallel batch execution:** Agents can send **10–15 independent commands in a single `run_batch` call**, returning all results together instead of spawning a shell per command and avoiding extra LLM round-trips.
> - **Lower cost per task with `smart_digest`:** Suppose an agent only needs Chapter 6 of a research paper. Stock web fetches pull the entire page, exceed the inline cutoff (`10 KB` in Antigravity), write to a temp output file, and force the agent to read through it across multiple follow-up calls. `fastsh` returns a compact structural map under `8.8 KB` inline so the agent reads the exact section it needs directly.
> 
> *Recorded side-by-side runs of the same 22-check Windows 11 benchmark, sped up to ~10 s: Antigravity drops from 61.5 s to 28.7 s wall time (38.0 s → 2.0 s tools), and the Claude Code app drops from 32.7 s to 19.6 s wall time (12.5 s → 0.72 s tools).*
> 
> ---
> 
> 
> ### 1. Command & Microprocess Speed (up to ~3,730× faster)
> 
> *50 mixed micro-commands (`echo`, `pwd`, `basename`, `dirname`, `test`, `true`, `hostname`, `whoami`, `date`, `$(( ))` × 5): Stock PowerShell 5.1 runs first at `1×` real time (`6.34 s` total, `126.7 ms/cmd` avg), then `fastsh` sweeps all 50 built-ins in **`1.70 ms`** (`0.034 ms/cmd` avg, shown in `2,000×` slow-mo → **`~3,730× faster`**; `8.03 ms` / `789×` across 50 separate sequential MCP `run` calls).*
> 
> *Live Windows 11 run across 6 real-world workloads (`7,134`-file `django/django`, `60k`-line logs, `outline --match`, and `worker_boot.py`): **`176×` faster** overall (`40.12 s → 228 ms`, `100×` excluding the `25 s` pipe stall), up to **`1,048×`** on warm cached repo search.*
> 
> | Workload | Stock Windows | `fastsh` | Speedup |
> | --- | ---: | ---: | --- |
> | Tiny command (`echo ok`, median of 5) | `106.5 ms` *(PowerShell 5.1)* | **`0.03 ms`** | **`~3,500× faster`** |
> | 60k-line log analytics (`awk`, 24 files) | Python subprocess | **`28.5 ms`** (`25.9 ms` warm) | Zero interpreter startup |
> | Multi-pattern search (`7,134` files, `rg --counts`) | 6 separate passes | **`99.5 ms`** (`6.6 ms` warm) | Single walk (`~15×` faster warm in RAM cache) |
> | 6× parallel `rg` (`7,134` files, `run_batch`) | 6 shell spawns | **`107.4 ms → 7.5 ms`** | **~14× warm cache speedup** (zero-syscall hits) |
> | Orphaned background-child pipe stall | `25 s – 60 s` pipe-EOF stall | **`75–99 ms`** (`241 ms` in 8-job batch) | **Zero hangs** (IOCP + 150 ms pipe close) |
> 
> 
> ## Security Boundaries & Opt-Outs
> 
> - **`--root` /

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]]

[GitHub](https://github.com/QwinkleTee/fastsh)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "QwinkleTee--fastsh"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "QwinkleTee--fastsh" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "QwinkleTee--fastsh"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/QwinkleTee--fastsh");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "QwinkleTee--fastsh" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "QwinkleTee" AND file.name != "QwinkleTee--fastsh"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/QwinkleTee--fastsh");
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
> const me = dv.page("Repos/QwinkleTee--fastsh");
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
> const me = dv.page("Repos/QwinkleTee--fastsh");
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
> const me = dv.page("Repos/QwinkleTee--fastsh");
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
> const me = dv.page("Repos/QwinkleTee--fastsh");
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

> **2026-12-10** — 首次收錄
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

- [[2026-12-10|2026-12-10]] — 首次收錄，1.8k stars
