---
repo: lymvista/DeskDive
url: https://github.com/lymvista/DeskDive
owner: lymvista
owner_type: User
language: Rust
license: Apache-2.0
description: "Open-source ~17 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS. <6 ms capture, DeepSeek / Gemini Live / Ollama / any model + stdio MCP."
homepage: "https://lymvista.github.io/DeskDive/"
stars: 5053
stars_per_day: 842
forks: 562
open_issues: 50
created: 2026-12-15
pushed_at: 2026-12-22
first_seen: 2026-12-18
week: "2026-W51"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.3.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-18
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 5
next_review: "2026-12-25"
contributor_count: 5
engagement: "medium"
issue_close_rate: 14
repo_size_kb: 10349
readme_length: 9792
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-18"
star_history: "2026-12-18:2452,2026-12-19:3498,2026-12-20:4103,2026-12-21:4634,2026-12-22:5053"
tags:
  - github
  - "category/other"
  - "lang/rust"
  - "topic/codex"
  - "topic/computer_use"
  - "topic/computer_use_agent"
  - "topic/deepseek"
  - "topic/desktop_agent"
aliases:
  - "DeskDive"
  - "lymvista/DeskDive"
---

# DeskDive

**2.5k** stars · **1.2k** stars/天 · 建立 2 天前 · Rust · Apache-2.0

```dataviewjs
const me = dv.page("Repos/lymvista--DeskDive");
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

`v0.3.0`

`codex` `computer-use` `computer-use-agent` `deepseek` `desktop-agent` `desktop-automation` `gemini-live` `gui-agent` `linux` `macos` `mcp` `ollama` `openai-skydive` `rust` `skydive` `skydive-alternative` `voice-control` `windows`

> [!summary] 一句話摘要
> Open-source ~17 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS. <6 ms capture, DeepSeek / Gemini Live / Ollama / any model + stdio MCP.

## 專案簡介

Open-source ~17 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS. <6 ms capture, DeepSeek / Gemini Live / Ollama / any model + stdio MCP.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/lymvista--DeskDive");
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
> const me = dv.page("Repos/lymvista--DeskDive");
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
| Forks | 294 |
| Open Issues | 60 |
| Issue 解決率 | 14% (10 closed) |
| 最後推送 | 2026-12-18 |
| 建立日期 | 2026-12-15 |
| 官方網站 | [Link](https://lymvista.github.io/DeskDive/) |
| Repo 大小 | 10.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/lymvista/DeskDive) |
| Topics | `codex` `computer-use` `computer-use-agent` `deepseek` `desktop-agent` `desktop-automation` `gemini-live` `gui-agent` |

> [!info]- 主要依賴
> `Cargo.toml` 中的核心套件：
> `name` `version` `edition` `rust-version` `description` `repository` `homepage` `license` `default` `wayland` `base64` `clap` `cosmic-text` `csv` `futures`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Rust" : 85
>     "HTML" : 8
>     "Python" : 5
>     "CSS" : 1
>     "JavaScript" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@lymvista](https://github.com/lymvista) | 41 |
> | [@skkias](https://github.com/skkias) | 3 |
> | [@lunar-me](https://github.com/lunar-me) | 3 |
> | [@kanalia7355](https://github.com/kanalia7355) | 2 |
> | [@Zakwei](https://github.com/Zakwei) | 1 |

**最新版本**：v0.3.0 — DeskDive v0.3.0 (2026-12-17)

> [!info]- Release Notes
> DeskDive v0.3.0 brings smoother local motion, a reworked animated HUD without X11 capture blink, macOS 14+ ScreenCaptureKit multi-display support, selectable grounder devices, an Ubuntu 24.04 Linux build baseline (`GLIBC 2.39`), multi-language docs (`zh-CN`, `ja`, `ko`, `es`, `pt-BR`), and updated engineering notes on what comes next at the protocol layer.
> 
> Read the notes on v0.3.0 changes and upcoming protocol work: https://lymvista.github.io/DeskDive/notes/v0-3-and-protocol/
> Join the v0.3.0 discussion thread: https://github.com/lymvista/DeskDive/discussions/61
> 
> ## Highlights
> 
> - **Motion, Grounding, and Pacing (#53, #56)**: Eased pointer travel instead of single-frame coordinate jumps, native `norm1000` decoding for Holo grounding, selectable `--device` in `engine/grounder/serve.py`, demand-paced Dexter stepping, and triple-click deadline fixes.
> - **Brain and Realtime Coordination (#54, #26, #24, #25, #27, #29, #23)**: Motor-aware chat tool schemas, early turn finish once actions complete, Gemini Live frame coalescing with ordered deferred-tool cancellation, a standalone `openai-responses` Brain adapter, warmed Dexter v106 WebSocket session reuse, and duplex speech onset gating.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-17 ~ 2026-12-18）
> **活躍天數** 2 天 · **最新 commit** docs: add Code of Conduct (#97)

## README 摘錄

> [!info]- 展開查看原文 README
> # DeskDive
> 
> **~17 MB native Rust open-source alternative to OpenAI Skydive. Millisecond local clicks with any model.**
> 
>   English |
>   简体中文 |
>   日本語 |
>   한국어 |
>   Español |
>   Português
> 
>   Download ·
>   Quick start ·
>   Models &amp; Cost ·
>   MCP ·
>   Safety ·
>   Benchmarks ·
>   FAQ
> 
>   Discussions ·
>   Contributing ·
>   Governance ·
>   Security ·
>   Website ·
>   Engineering Notes
> 
>   
>   
>   
>   
>   
> 
> Live X11 capture driving Google Chrome + Excalidraw: click-through HUD excluded from capture frames, explicit `Confirm action?` gate on canvas reset, `10.74 ms` Stop ack, and `15.89 ms` Cancel ack.
> 
> DeskDive compiles to a single **~17 MB** native Rust binary with no Electron or Chromium shell. Local desktop operations run in milliseconds: **under 6 ms** 1080p capture (`5.74 ms` p50), **10–15 ms** real-desktop clicks and emergency stop (`10.74 ms`), **49 ms/step (~20 actions/sec)** full desktop control loops, and **under 25 ms/step (~40 steps/sec)** local GPU pointer control with `Dexter-1-0.8B` on an RTX 4090.
> 
> Bring **any model** (`DeepSeek`, `Gemini 4 Live`, `Ollama`, local GPU workers, or any OpenAI-compatible API), or attach `deskdive mcp` straight to Claude Code, Codex, Cursor, or OpenCode. Common everyday tasks:
> 
> - Ask by voice or text to inspect an open window, summarize a UI error, or fill out a form across desktop apps.
> - Point a coding agent at your live browser via MCP to reproduce a layout bug, apply a fix, and verify the rendered result.
> - Run fully offline with local `Ollama` + local Whisper STT (`openai-transcribe`) so screen frames and audio never leave your machine.
> - Step in physically with your mouse or keyboard at any time to pause, or lock destructive clicks behind a local `Confirm` button.
> 
> ---
> 
> 
> ### Let your coding agent install and wire it
> 
> Paste this into Claude Code, Codex, Cursor, or OpenCode (or install the skill directly with `npx skills add lymvista/DeskDive`):
> 
> ```text
> Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/SKILL.md and set up DeskDive for me. Install the binary, run `deskdive doctor --json`, and add the `deskdive` stdio entry from `deskdive mcp --print-config` without modifying existing providers or environment variables.
> ```
> 
> 
> ### Install directly or download a release binary
> 
> ```sh
> 
> ## Quick start
> 
> 
> ### Try it first with zero API keys
> 
> You can inspect display/audio readiness, print your local MCP entry, and benchmark local capture with no accounts or keys:
> 
> ```sh
> deskdive doctor --json
> deskdive mcp --print-config
> deskdive bench --output runs/local --json
> ```
> 
> 
> ## DeskDive vs OpenAI Skydive
> 
> *Comparison verified as of December 2026.*
> 
> | Dimension | DeskDive | OpenAI Skydive |
> | --- | --- | --- |
> | **License** | `MIT OR Apache-2.0` | Proprietary |
> | **Models** | **Any model** (`DeepSeek`, `Gemini 4 Live`, `Ollama`, OpenAI-compatible APIs, optional CUDA `Dexter` / `VLX`) | OpenAI models only |
> | **Platforms** | Linux (X11 live-tested; Wayland feature-gated), Windows, and macOS | ChatGPT macOS desktop app only |
> | **Cost & limits** | Single **~17 MB** binary; $0 local or bring your own API keys | ChatGPT Pro (`$100 to $500/mo`) or Business Premium (`$125/mo`); weekly cap; personal Pro unavailable in EEA/UK/Switzerland |
> | **MCP & scripting** | Native `deskdive mcp` stdio JSON-RPC server + `doctor --json` + `bench --json` | Consumer desktop UI |
> | **Safety controls** | Physical mouse/key takeover, double-`Escape` / `Stop` (`10.74 ms`), local `Confirm` unreachable via MCP | Managed inside the ChatGPT desktop app |
> 
> ---
> 
> 
> ## Measured benchmarks
> 
> Measured with `deskdive bench --output runs/...` and real-desktop captures on **Intel Core i9-14900KF (24c/32t) + NVIDIA RTX 4090 (24 GiB VRAM)** running Linux X11 (`kernel 5.15.0-204-generic`, driver `615.71.09`).
> 
> | Measurement | Condition | Result |
> | --- | --- | --- |
> | Release binary size (`v0.3.0` Linux x86_64) | Release ELF (`deskdive-x86_64-unknown-linux-gnu`) | **17,913,624 bytes (17.1 MiB)** |
> | Live `1920x1080` screen capture (`MIT-SHM`) | Live X11 desktop (`n = 20`) | **5.74 ms p50** / 8.71 ms p95 |
> | OS window-focus predicate (`FocusChanged`) | Active X11 display (`n = 19`) | **2.3 us p50** (`0.0023 ms`) |
> | Isolated `os_gui_20` control loop | `1280x720` Xvfb (`n = 20`) | **49.32 ms p50** (~20 actions/sec) / 78.09 ms p95 |
> | Real Chrome + Excalidraw HUD `Stop` ack | `1440x900`, 30 fps live demo (`284` frames) | **10.74 ms** (`Cancel` ack: **15.89 ms**) |
> | `SteelmanLabs/Dexter-1-0.8B` (`engine/dexter`) | RTX 4090 (`3,082 MiB` peak VRAM) | Cold RTT **40.97 ms** -> paired-cache **24.83 ms** (**-39.4%**, ~40 steps/sec); warm handshake **41.79 ms** |
> | `omlab/VLX-Decide-1.0-2B` (`engine/vlx`) | RTX 4090 (`5,700 MiB` peak VRAM) | **403.71 ms p50** (`12/12` verdicts accurate across closed-dialog & unchanged UI checks) |
> | `deepseek-chat` (`fast` / `reason` low thinking) | API session (`n = 5`) | **1,358.83 ms p50** TTFT (fast) / **1,489.22 ms p50** TTFT (`thinking=true`, `low`) |
> | `models/gemini-4-live` (16 kHz in / 24 kHz out) | Live bidirectional WebSocket | Text prompt: setup `1,622.71 ms`, first audio `2,426.12 ms`; audio prompt: setup `1,281.46 ms`, first audio `2,983.55 ms` |
> 
> ---
> 
> 
> ## Download
> 
> 
> # Linux or macOS
> curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh
> 
> 
> # From source (Rust 1.89+)
> cargo install --locked --git https://github.com/lymvista/DeskDive
> ```
> 
> ```powershell
> 
> # Windows (PowerShell)
> irm https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.ps1 | iex
> ```
> 
> Direct [`v0.3.0` release](https://github.com/lymvista/DeskDive/releases/tag/v0.3.0) downloads ([`SHA256SUMS`](https://github.com/lymvista/DeskDive/releases/download/v0.3.0/SHA256SUMS)):
> 
> | Platform | Direct download | Target triple |
> | --- | --- | --- |
> | Windows x64 | [`deskdive-x86_64-pc-windows-msvc.zip`](https://github.com/lymvista/DeskDive/releases/download/v0.3.0/deskdive-x86_64-pc-windows-msvc.zip) | `x86_64-pc-windows-msvc` |
> | macOS Apple Silicon | [`deskdive-aarch64-apple-darwin.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.3.0/deskdive-aarch64-apple-darwin.tar.gz) | `aarch64-apple-darwin` |
> | macOS Intel | [`deskdive-x86_64-apple-darwin.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.3.0/deskdive-x86_64-apple-darwin.tar.gz) | `x86_64-apple-darwin` |
> | Linux x86_64 | [`deskdive-x86_64-unknown-linux-gnu.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.3.0/deskdive-x86_64-unknown-linux-gnu.tar.gz) | `x86_64-unknown-linux-gnu` |
> | Linux ARM64 | [`deskdive-aarch64-unknown-linux-gnu.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.3.0/deskdive-aarch64-unknown-linux-gnu.tar.gz) | `aarch64-unknown-linux-gnu` |
> 
> - **Windows first run**: Binaries are not Authenticode-signed yet. Verify the archive against `SHA256SUMS` if desired, and click **More info -> Run anyway** if SmartScreen prompts.
> - **macOS setup**: See [docs/macos.md](docs/macos.md) for Gatekeeper clearance (`xattr -d com.apple.quarantine`), Screen Recording + Accessibility permissions, notch placement, and macOS 14+ `ScreenCaptureKit` details.
> - **Linux X11 / Wayland**: Primarily tested on Linux X11; Wayland desktops with XWayland work automatically, and `--features wayland` capture is documented in [docs/wayland.md](docs/wayland.md) (`v0.3.0` Linux x86_64 binaries are built on Ubuntu 24.04 for `GLIBC 2.39` compatibility).
> 
> ---
> 
> 
> ### Connect a model and run
> 
> 1. Store API keys locally outside git (skip this step if using local `Ollama` + [`deskdive.example.toml`](deskdive.example.toml)):
> 
>    ```sh
>    mkdir -p ~/.config/deskdive && chmod 700 ~/.config/deskdive
>    printf 'GEMINI_API_KEY=...\nDEEPSEEK_API_KEY=...\n' > ~/.config/deskdive/env
>    chmod 600 ~/.config/deskdive/env
>    ```
> 
> 2. Launch an interactive session:
> 
>    ```sh
>    # Voice + screen session (uses Gemini 4 Live when GEMINI_API_KEY is set)
>    deskdive run
> 
>    # Typed session without microphone (prefers DeepSeek when DEEPSEEK_API_KEY

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/lymvista/DeskDive) · [官方網站](https://lymvista.github.io/DeskDive/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "lymvista--DeskDive"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "lymvista--DeskDive" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "lymvista--DeskDive"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/lymvista--DeskDive");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "lymvista--DeskDive" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "lymvista" AND file.name != "lymvista--DeskDive"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/lymvista--DeskDive");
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
> const me = dv.page("Repos/lymvista--DeskDive");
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
> const me = dv.page("Repos/lymvista--DeskDive");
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
> const me = dv.page("Repos/lymvista--DeskDive");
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
> const me = dv.page("Repos/lymvista--DeskDive");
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

> **2026-12-18** — 首次收錄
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

- [[2026-12-22|2026-12-22]] — 再次上榜，5.1k stars
- [[2026-12-21|2026-12-21]] — 再次上榜，4.6k stars
- [[2026-12-20|2026-12-20]] — 再次上榜，4.1k stars
- [[2026-12-19|2026-12-19]] — 再次上榜，3.5k stars
- [[2026-12-18|2026-12-18]] — 首次收錄，2.5k stars
