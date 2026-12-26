---
repo: Sudhendra/pretrain-index
url: https://github.com/Sudhendra/pretrain-index
owner: Sudhendra
owner_type: User
language: TypeScript
license: NOASSERTION
description: "Markdown-first pre-training knowledge base & lite-graph: 354 specs, 1,450 edges, 24 frontier lab fleets, 1,104 live-verified sources, REST/Scalar API & MCP"
homepage: "https://pretrainindex.org"
stars: 1810
stars_per_day: 302
forks: 472
open_issues: 3
created: 2026-12-19
pushed_at: 2026-12-24
first_seen: 2026-12-24
week: "2026-W52"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.7.1"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-24
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2026-12-29"
contributor_count: 5
engagement: "medium"
issue_close_rate: 25
repo_size_kb: 3464
readme_length: 6805
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-24"
star_history: "2026-12-24:1781,2026-12-25:1800,2026-12-26:1810"
tags:
  - github
  - "category/other"
  - "lang/typescript"
  - "topic/ai_agents"
  - "topic/cloudflare_pages"
  - "topic/foundation_models"
  - "topic/knowledge_base"
  - "topic/llm"
aliases:
  - "pretrain-index"
  - "Sudhendra/pretrain-index"
---

# pretrain-index

**1.8k** stars · **445** stars/天 · 建立 4 天前 · TypeScript · NOASSERTION

```dataviewjs
const me = dv.page("Repos/Sudhendra--pretrain-index");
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

`v0.7.1`

`ai-agents` `cloudflare-pages` `foundation-models` `knowledge-base` `llm` `machine-learning` `mcp` `mcp-server` `multimodal` `pretraining`

> [!summary] 一句話摘要
> Markdown-first pre-training knowledge base & lite-graph: 354 specs, 1,450 edges, 24 frontier lab fleets, 1,104 live-verified sources, REST/Scalar API & MCP

## 專案簡介

Markdown-first pre-training knowledge base & lite-graph: 354 specs, 1,450 edges, 24 frontier lab fleets, 1,104 live-verified sources, REST/Scalar API & MCP

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/Sudhendra--pretrain-index");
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
> const me = dv.page("Repos/Sudhendra--pretrain-index");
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
| Forks | 470 |
| Open Issues | 3 |
| Issue 解決率 | 25% (1 closed) |
| 最後推送 | 2026-12-23 |
| 建立日期 | 2026-12-19 |
| 官方網站 | [Link](https://pretrainindex.org) |
| Repo 大小 | 3.4 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/Sudhendra/pretrain-index) |
| Topics | `ai-agents` `cloudflare-pages` `foundation-models` `knowledge-base` `llm` `machine-learning` `mcp` `mcp-server` |

> [!info]- 主要依賴
> `package.json` 中的核心套件：
> `@hono/node-server` `@hono/zod-openapi` `@modelcontextprotocol/sdk` `@scalar/hono-api-reference` `hono` `yaml` `zod` `@cloudflare/vite-plugin` `@types/node` `cf` `tsx` `typescript` `vite`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "TypeScript" : 78
>     "JavaScript" : 12
>     "HTML" : 5
>     "CSS" : 4
>     "Python" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@Sudhendra](https://github.com/Sudhendra) | 64 |
> | [@eatingDream](https://github.com/eatingDream) | 2 |
> | [@nickfast2025](https://github.com/nickfast2025) | 2 |
> | [@Bortlesboat](https://github.com/Bortlesboat) | 1 |
> | [@brixtonpham](https://github.com/brixtonpham) | 1 |

**最新版本**：v0.7.1 — v0.7.1 — Multi-Agent Exploration Controls, Observation Outcomes, Reverted WSD+Muon Log & CI Fix (2026-12-23)

> [!info]- Release Notes
> ## What's New in `v0.7.1`
> 
> ### 1. Multi-Agent Exploration Controls (`recommend_for_setup`, REST, CLI)
> - Added **`exclude_ids`** so parallel agents or iterative sessions can skip techniques already tried by themselves or sibling agents instead of converging on the same top schedule.
> - Added **`diverse_categories: true`** to sample across distinct primary categories on the first pass (optimizer, architecture, norm/init, schedule, objective) before filling remaining slots.
> - Normalized common wall-clock budget aliases (`fixed-wallclock`, `fixed_wall_clock`, `wallclock` -> `wall-clock`) with transparent `resolved_aliases` reporting.
> 
> ### 2. Negative/Mixed Observation Transparency & Live WSD+Muon Log
> - Surfaced **`observation_outcomes`** (non-zero `positive`/`negative`/`mixed`/`neutral` counts) on `TechniqueCard`, compact MCP responses, and `index.jsonl` so agents see mixed/negative ablations before trusting a `synergizes_with` edge.
> - Logged our verified 3-seed **WSD-on-Muon** comparison from the INTELLECT-4 paired study (`30005`, `40051`, `40052` — search win `2.528 -> 2.481` that reversed on both fresh seeds `2.578 vs 2.664` and `2.577 vs 2.689`) into `techniques/schedules-batching/wsd-schedule.md` (`{ positive: 2, mixed: 1 }`).
> - Added a direct reverted-run / negative-result PR callout to `README.md`.
> 
> ### 3. `check_stack` Ergonomics & CI Fix
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-23 ~ 2026-12-23）
> **活躍天數** 1 天 · **最新 commit** Fix Codeberg mirror fetch on annotated tag pushes

## README 摘錄

> [!info]- 展開查看原文 README
> # pretrain-index
> 
> [](https://doi.org/10.5281/zenodo.25500092)
> 
> **Live:** [https://pretrainindex.org](https://pretrainindex.org) · **Scalar API Docs:** [/docs/](https://pretrainindex.org/docs/) · **Remote MCP:** `https://pretrainindex.org/mcp` · **HF Dataset:** [Sudhendra/pretrain-index](https://huggingface.co/datasets/Sudhendra/pretrain-index) · **Codeberg Mirror:** [Sudhendra/pretrain-index](https://codeberg.org/Sudhendra/pretrain-index) · **Agent Playbook:** [/AGENTS.md](https://pretrainindex.org/AGENTS.md)
> 
> A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foundations to bleeding-edge methods and practitioner lore, across all **8 pillars (27 categories)**, **9 modalities** (text, vision, audio, video, native multimodal, world models, robotics/VLA, bio/scientific), and **all scale regimes** (`/README.md` + **15** modular model sub-dossiers) tracking accelerator fleets (NVIDIA H100/H200/H800/GB200/GB300/Vera Rubin, Google TPU v4–v7 Ironwood & TPU 8t/8i, AWS Trainium1/2/3, AMD MI250X/MI300X, Microsoft Maia 200), interconnect topologies (InfiniBand, RoCEv2/MetaRoCE/Spectrum-X/HPN 7.0, 3D Torus ICI & Virgo DCN, NeuronLink-v2–v4, Slingshot), failure ops, and lab-specific pre-training alchemy through Dec 2026 across Google DeepMind, Anthropic, OpenAI, NVIDIA, Meta FAIR/MSL, DeepSeek, Moonshot Kimi, Prime Intellect, Hugging Face, Mistral, Zhipu GLM, MiniMax, Alibaba Qwen, xAI/SpaceXSI, ByteDance Seed, AllenAI OLMo, Apple, Microsoft, Cohere, Swiss AI, AWS, IBM, TII, Databricks, and Open Speedruns
> - **39** end-to-end composed milestone recipes (2017 Transformer & BERT through GPT-3, Chinchilla, PaLM, Llama 3/4, DeepSeek-V3/V3.2/V4, Qwen 3, Kimi K2/K3, Gemma 3/4, MiniMax-01/M2, GLM-4.5/5, Apertus, Nemotron-H/3, OLMo 2/3, SmolLM 3, modded-nanogpt 2026, SD3/Flux, Wan 2.1, HunyuanVideo, LTX-2, SolarWM, V-JEPA 2, DINOv3, Moshi, π0 VLA, ESM3, AlphaFold 3, Evo 2)
> - **14** symptom-driven triage & engineering playbooks
> - **17** active frontier open problems & expired-bottleneck hypotheses
> - **1,121** live-verified canonicalized primary sources (`npm run verify:sources`, browseable in [SOURCES.md](SOURCES.md) or `/api/v1/sources`)
> 
> > **Reverted a run or had an ablation fail?** Share the baseline, training budget, and result so others can learn from it.\
> > Submit an [observation patch](templates/observation-patch.yaml) or open an issue with the [Negative / Reverted Result template](.github/ISSUE_TEMPLATE/negative-result.md).
> 
> ## Sources, Methodology & Attribution
> 
> Transparency about where information comes from and how reliable each claim is sits at the core of `pretrain-index`:
> 
> - **Primary sources only:** Every technique (`360/360`), frontier lab dossier (`25/25`), and composed recipe cites verifiable, publicly accessible literature — peer-reviewed papers (`doi.org`, PMLR, USENIX), arXiv preprints and frontier technical reports (`arxiv.org`), and public open-source training codebases/logs (`github.com`, e.g., `KellerJordan/modded-nanogpt`, `karpathy/nanochat`, `ArcInstitute/evo2`, OLMo, DeepSeek, Meta, NVIDIA, Google DeepMind, Moonshot/Kimi, Prime Intellect, Physical Intelligence, Kyutai, Thinking Machines). See the complete auto-generated bibliography in [SOURCES.md](SOURCES.md) or browse interactively at [pretrainindex.org/#sources](https://pretrainindex.org/#sources).
> - **Schema-enforced provenance:** Every empirical metric in `observations[]` is validated by [src/schema.ts](src/schema.ts) to require a valid `source_url` and a specific `locator` (`Table`, `Section`, `Fig.`, or `PR`).
> - **Honest epistemic tiers (`T1`–`T5`):** Claims are explicitly separated into replicated controlled ablations (`T1`), single controlled ablations (`T2`), unablated frontier production adoption (`T3`), practitioner lore (`T4`), and untested hypotheses (`T5`) so tribal knowledge is never disguised as controlled proof.
> - **How the initial corpus was compiled:** The v0.1 corpus was authored as clean-room original synthesis (CC0 1.0) using AI-assisted literature research grounded in primary sources, with zero copy-pasted paper text, zero NDA/proprietary material, and independent minimal pseudocode. Like any living technical reference, errors or stale verdicts can happen — if you spot a broken link, misattributed metric, or outdated scaling claim, please open a [Citation Audit issue](.github/ISSUE_TEMPLATE/broken-citation.md) or submit a PR.
> - **Inspiration & credits:** Inspired in part by [lxe/inference-optimization](https://github.com/lxe/inference-optimization) for the agent-first knowledge-base format. All scientific credit belongs to the researchers and open-source engineers behind the cited papers, technical reports, and repositories listed in [SOURCES.md](SOURCES.md).
> 
> ## What Makes It Different
> 
> - **Scale-regime explicit:** Every observation tracks parameter count, token horizon, and whether gains scale up or invert between `/.md` — Canonical technique entries (Markdown + YAML frontmatter).
> - `recipes/.md` — End-to-end composed pre-training stacks across eras, scales, and modalities.
> - `labs//README.md` (+ optional `models/*.md`, `hardware.md`, `ops.md`) — Per-lab folders tracking hardware fleets, interconnect topologies, model-specific pre-training breakdowns, failure ops, and disclosure boundaries.
> - `playbooks/.md` — Symptom-driven diagnostic trees and hill-climbing workflows.
> - `open-problems/.md` — Active bottlenecks, expired assumptions, and candidate hypotheses.
> - `SOURCES.md` — Auto-generated bibliography of all canonical primary sources (`npm run generate:sources`).
> - `templates/` — Copy-paste templates for low-friction PRs.
> - `src/` — Zero-bloat TypeScript validator, SQLite FTS5 + in-memory Worker compiler, Hono + Scalar API, MCP server, and CLI.
> - `web/` — Zero-framework vanilla HTML/CSS/JS workbench.
> - `tests/` — Automated `node:test` suite verifying schema, graph invariants, store parity, REST API, and MCP tools.
> 
> ## Citing pretrain-index
> 
> `pretrain-index` is permanently archived on Zenodo (CERN). Please cite the **Concept DOI** (`10.5281/zenodo.25500092`), which always resolves to the latest version, or use GitHub's **Cite this repository** button backed by [CITATION.cff](CITATION.cff):
> 
> ```bibtex
> @dataset{kambhamettu2026pretrainindex,
>   author       = {Kambhamettu, Sudhendra},
>   title        = {pretrain-index: Foundation Model Pre-Training Knowledge Base \& Lite-Graph},
>   year         = {2026},
>   publisher    = {Zenodo},
>   doi          = {10.5281/zenodo.25500092},
>   url          = {https://doi.org/10.5281/zenodo.25500092}
> }
> ```
> 
> ## License
> 
> Original prose, schemas, and code are dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Cited papers, repositories, and external material remain under their respective licenses.

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/Sudhendra/pretrain-index) · [官方網站](https://pretrainindex.org)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "Sudhendra--pretrain-index"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "TypeScript" AND file.name != "Sudhendra--pretrain-index" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W52" AND file.name != "Sudhendra--pretrain-index"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/Sudhendra--pretrain-index");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "Sudhendra--pretrain-index" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "Sudhendra" AND file.name != "Sudhendra--pretrain-index"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/Sudhendra--pretrain-index");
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
> const me = dv.page("Repos/Sudhendra--pretrain-index");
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
> const me = dv.page("Repos/Sudhendra--pretrain-index");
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
> const me = dv.page("Repos/Sudhendra--pretrain-index");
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
> const me = dv.page("Repos/Sudhendra--pretrain-index");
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

> **2026-12-24** — 首次收錄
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

- [[2026-12-26|2026-12-26]] — 再次上榜，1.8k stars
- [[2026-12-25|2026-12-25]] — 再次上榜，1.8k stars
- [[2026-12-24|2026-12-24]] — 首次收錄，1.8k stars
