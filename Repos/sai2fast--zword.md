---
repo: sai2fast/zword
url: https://github.com/sai2fast/zword
owner: sai2fast
owner_type: User
language: Rust
license: Apache-2.0
description: "The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes."
homepage: "https://zword.to/"
stars: 2930
stars_per_day: 419
forks: 370
open_issues: 19
created: 2026-12-07
pushed_at: 2026-12-13
first_seen: 2026-12-09
week: "2026-W50"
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
last_reviewed: 2026-12-09
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 4
next_review: "2026-12-17"
contributor_count: 1
engagement: "medium"
issue_close_rate: 34
repo_size_kb: 35043
readme_length: 9664
bus_factor: 1
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-09"
star_history: "2026-12-09:1644,2026-12-10:2030,2026-12-13:2736,2026-12-14:2930"
tags:
  - github
  - "category/other"
  - "lang/rust"
aliases:
  - "zword"
  - "sai2fast/zword"
---

# zword

**1.6k** stars · **822** stars/天 · 建立 2 天前 · Rust · Apache-2.0

```dataviewjs
const me = dv.page("Repos/sai2fast--zword");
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

> [!summary] 一句話摘要
> The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.

## 專案簡介

The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/sai2fast--zword");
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
> const me = dv.page("Repos/sai2fast--zword");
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
| Forks | 196 |
| Open Issues | 23 |
| Issue 解決率 | 34% (12 closed) |
| 最後推送 | 2026-12-09 |
| 建立日期 | 2026-12-07 |
| 官方網站 | [Link](https://zword.to/) |
| Repo 大小 | 34.2 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/sai2fast/zword) |

> [!info]- 主要依賴
> `Cargo.toml` 中的核心套件：
> `name` `version` `edition` `rust-version` `default-run` `description` `readme` `keywords` `categories` `license` `exclude` `mimalloc` `unsafe_code` `unsafe_op_in_unsafe_fn` `non_ascii_idents`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Rust" : 83
>     "Python" : 13
>     "C" : 3
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@sai2fast](https://github.com/sai2fast) | 5 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-07 ~ 2026-12-09）
> **活躍天數** 2 天 · **最新 commit** Zword 0.2.0

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#39](https://github.com/sai2fast/zword/issues/39) | Large PE analysis on Chrome: string index misses .rdata, qui | 0 | 0 |
> | [#38](https://github.com/sai2fast/zword/issues/38) | Support PDBs larger than 2 GiB (Chrome PDB rejected before p | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> The reverse engineering engine built for AI agents.
>   Decompile whole binaries in seconds. Every answer is backed by the original bytes.
> 
>   
>   
>   
>   
> 
>   Quick start ·
>   Agents ·
>   Terminal ·
>   Formats ·
>   Benchmarks ·
>   Docs
> 
> ---
> 
> Zword reads executables, libraries, firmware and app packages. It finds their functions, follows every reference and decompiles machine code to clean, typed C. Point your agent at a binary and ask what it does. You get the function, its callers, its pseudocode and the evidence behind each answer, all in one call.
> 
> It ships as two binaries with no runtime to install: `zword` for the terminal and scripts, and `zword-mcp`, an MCP server that many agents can share at once.
> 
> 
> ## Quick start
> 
> **Download a prebuilt package.** There is one archive each for Linux, Windows and macOS, on x86-64 and ARM64, with `zword`, `zword-mcp` and the guides inside. [Pick your archive and verify it](docs/install.md#prebuilt-binaries), extract it, and put the folder on your `PATH`.
> 
> ```sh
> zword-mcp setup          # adds Zword to Claude Code, Claude Desktop and Cursor
> ```
> 
> **Or build from source.** This needs Rust 1.98 or newer. On Windows, use the Visual Studio C++ Build Tools or MinGW-w64. Every platform is covered in [docs/install.md](docs/install.md).
> 
> ```sh
> cargo install --locked --path . --bin zword --bin zword-mcp
> zword-mcp setup
> ```
> 
> Then ask your agent: *"What does the function that calls `CreateFileW` in app.exe do?"*
> 
> Not sure what a file is? [Start with an unfamiliar file](docs/quickstart.md#start-with-an-unfamiliar-file) shows how to inspect it before choosing an analysis tool.
> 
> 
> ## What it reads
> 
> | Area | Supported |
> | --- | --- |
> | **Executables and libraries** | ELF and `.so`; PE/PE32+ `.exe`, `.dll`, `.sys`, `.efi` and friends; Mach-O thin, universal and fileset |
> | **Instruction sets** | x86-64, i386, AArch64 (including arm64e), ARM32 and Thumb, RISC-V, PowerPC, MIPS32/64, R5900, Cell PPU and SPU |
> | **Apple** | IPSW, kernelcaches, dyld shared caches with subcaches, chained fixups, Objective-C and Swift metadata, IMG4/IM4P, iBoot, SEP, RTKit, DeviceTree, APFS, OTA and cryptex archives |
> | **Managed and bytecode** | .NET CIL, Android DEX, Java class, JAR and JMOD, WebAssembly |
> | **Containers** | ZIP, IPA, APK, UDIF disk images, HFS+, APFS, static archives (`.a`, `.lib`) and objects |
> | **Consoles** | PS1, PS2 and PS3 executables, original Xbox XBE, and PlayStation 1–5 disc and package formats |
> | **Analysis** | Whole-binary function discovery; typed C pseudocode with recovered structs, arrays, switches and loops; cross-references; callers and callees; strings and their users; imports and exports; C++ classes and vtables; Go runtime tables; MSVC, Itanium, Rust and Swift demangling |
> 
> [Apple platform](docs/apple-platform.md) · [Kernelcache](docs/kernelcache.md) · [dyld shared cache](docs/dyld-shared-cache.md) · [Objective-C and Swift](docs/objc-swift-metadata.md)
> 
> 
> ## Why Zword
> 
> **⚡ Whole-binary speed.** Zword decompiles every function in a 12,000-function binary in under 7 seconds. Across five real-world binaries it turned 34,063 functions into pseudocode in 18 seconds, and not one failed.
> 
> **🧠 Built for agents from day one.** MCP is native here, not bolted on. Agents get one-call tools for find, decompile, callers, strings and diffs. Answers are compact and come back in pages, so even huge functions fit a model's context. Many agents can share one server, and an interrupted sweep picks up where it stopped.
> 
> **🔍 Answers you can trust.** Every answer says what was read directly from the file and what was inferred. Each function carries an explicit `complete` or `partial` status, and pseudocode cites the original instructions. On every gate run, more than 300 decompiled functions are recompiled and executed against the original binaries.
> 
> **📖 Pseudocode people actually read.** Measured function by function against Ghidra 12.2, Zword's output wins **53 to 33**, with 18 ties. It has 35% fewer `goto`s, 78% fewer unknown values and no `DAT_` placeholder names. It names imports, strings and globals, prints recovered struct definitions, and infers `void` returns.
> 
> **📦 Goes where the code lives.** Zword works inside IPSWs, kernelcaches, dyld shared caches, APKs, IPAs, disk images and console packages. It keeps each piece's original coordinates, so every answer points back to the exact bytes.
> 
> **🦀 One Rust binary.** No JVM, no Python and no project setup. Run it on Linux, macOS or Windows, on a laptop, in CI or in a container.
> 
> 
> ## Benchmarks
> 
>   
> 
> The task was to analyse each binary and decompile every function in it. Across eight real binaries, Zword finished all of them in **61 seconds**. Ghidra 12.2, in its fastest headless configuration, took **39 minutes**. Zword never needed more than 57 MB of memory; Ghidra peaked at 2.9 GB. Both ran on the same machine, sandboxed and pinned to one CPU core. The full table is in [benchmarks/results/ghidra-compare-3](benchmarks/results/ghidra-compare-3/summary.md); those runs used the November 2026 build `3a7c67b8`, and measurements of the 0.2 releases are in progress.
> 
> The other open-source decompilers are slower still. Decompiling every function took radare2 and rizin between 34 seconds and 15 minutes of CPU time per binary; Zword took 0.4 to 20 seconds on the same binaries ([full comparison](benchmarks/results/mainstream-compare-3/summary.md)).
> 
> 
> ### Zword vs Borer vs Ghidra
> 
>   
> 
> Same eight binaries, same machine, same sandbox, one core each. Zword decompiles every function **5.4 times faster than Borer and 39 times faster than Ghidra**, with **a fifth of Borer's memory and a fortieth of Ghidra's**. It also produces more correct code: when decompiled functions are recompiled and run against the original machine code, 1,203 of 1,600 of Zword's agree on every input, against Ghidra's 974 and Borer's 918. On the agent questions (find a function, follow cross-references, decompile), Zword answers all 47 correctly, each in a single call.
> 
> 
> ### What this changes in a real engagement
> 
> - **Triage a whole target before your coffee cools.** shell32.dll has 34,000 functions. Zword decompiles all of them in 21 seconds; Ghidra takes 11 minutes. Your first look at a new firmware image, app or malware family starts with every function already readable.
> - **Answers while you're still thinking.** Zword answers its first question on a fresh binary in about a tenth of a second, with no project to create and no auto-analysis to wait for. An agent can ask hundreds of questions in the time a GUI tool spends loading.
> - **Run it anywhere, many at once.** At about 60 MB a binary, a laptop runs dozens of analyses side by side, and a standard CI runner can check every build. Ghidra needs between half a gigabyte and 3 GB for each one.
> - **Diff every release, not just the big ones.** Re-decompiling a new version takes seconds, so patch diffing and regression hunting can cover every build.
> - **Lower bills at scale.** 39 times less CPU time means 39 times fewer machine-hours when you sweep thousands of samples in the cloud.
> 
> **Pseudocode readability against Ghidra 12.2.** The test set is 105 functions from five real binaries: GNU tar, Python 3.12, notepad.exe, ntdll.dll and an Apple arm64 Mach-O. Each function is scored on lines, `goto`s, casts, untyped declarations, raw addresses and unknown values.
> 
> | | Zword | Ghidra 12.2 |
> | --- | ---: | ---: |
> | **Functions won** | **53** | 33 |
> | Ties | 18 | 18 |
> | `goto` statements | **92** | 142 |
> | Labels | **36** | 100 |
> | Unknown values | **22** | 102 |
> | `DAT_` placeholder names | **0** | 248 |
> | Total nesting depth | **159** | 244 |
> | Median function length (lines) | **17** | 21.5 |
> 
> **Whole-binary decompilation.** Every function, one command, timed end to end:
> 
> | Binary | Functions | Time | Failed |
> | --- | ---: | ---: | ---: |
> | GNU tar (ELF x64) | 1,038 | 0.96 s | 0 |
> | notepad.exe (PE x64) | 522 | 0.61 s | 0 |
> | ntdll.dll (PE x64) | 6,351 | 4.12 s | 0 |
> | Python 3.12 (ELF x6

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/sai2fast/zword) · [官方網站](https://zword.to/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "sai2fast--zword"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "sai2fast--zword" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "sai2fast--zword"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/sai2fast--zword");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "sai2fast--zword" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "sai2fast" AND file.name != "sai2fast--zword"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/sai2fast--zword");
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
> const me = dv.page("Repos/sai2fast--zword");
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
> const me = dv.page("Repos/sai2fast--zword");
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
> const me = dv.page("Repos/sai2fast--zword");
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
> const me = dv.page("Repos/sai2fast--zword");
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

> **2026-12-09** — 首次收錄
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

- [[2026-12-14|2026-12-14]] — 再次上榜，2.9k stars
- [[2026-12-13|2026-12-13]] — 再次上榜，2.7k stars
- [[2026-12-10|2026-12-10]] — 再次上榜，2.0k stars
- [[2026-12-09|2026-12-09]] — 首次收錄，1.6k stars
