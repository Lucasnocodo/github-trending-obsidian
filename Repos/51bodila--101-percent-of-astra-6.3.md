---
repo: 51bodila/101-percent-of-astra-6.3
url: https://github.com/51bodila/101-percent-of-astra-6.3
owner: 51bodila
owner_type: User
language: PowerShell
license: MIT
description: "unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full AGENTS.md, one install"
homepage: ""
stars: 1564
stars_per_day: 261
forks: 92
open_issues: 0
created: 2026-12-17
pushed_at: 2026-12-18
first_seen: 2026-12-24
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
last_reviewed: 2026-12-24
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-27"
contributor_count: 1
engagement: "low"
issue_close_rate: -1
repo_size_kb: 5223
readme_length: 9906
bus_factor: 1
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-24"
star_history: "2026-12-24:1564"
tags:
  - github
  - "category/other"
  - "lang/powershell"
aliases:
  - "101-percent-of-astra-6.3"
  - "51bodila/101-percent-of-astra-6.3"
---

# 101-percent-of-astra-6.3

**1.6k** stars · **261** stars/天 · 建立 6 天前 · PowerShell · MIT

```dataviewjs
const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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
> unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full AGENTS.md, one install

## 專案簡介

unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full AGENTS.md, one install

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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
| Forks | 92 |
| Open Issues | 0 |
| 最後推送 | 2026-12-18 |
| 建立日期 | 2026-12-17 |
| Repo 大小 | 5.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/51bodila/101-percent-of-astra-6.3) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "PowerShell" : 46
>     "Shell" : 38
>     "Python" : 16
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@51bodila](https://github.com/51bodila) | 20 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-17 ~ 2026-12-18）
> **活躍天數** 2 天 · **最新 commit** Skills Codex opens on its own no longer say you must call them by name

## README 摘錄

> [!info]- 展開查看原文 README
> [](https://github.com/51bodila/101-percent-of-astra-6.3/actions/workflows/test.yml)
> [](#-the-16-skills)
> [](#-install)
> [](#-check-the-repo)
> [](SOURCES.md)
> [](https://github.com/51bodila/101-percent-of-astra-6.3/stargazers)
> [](LICENSE)
> 
> [](#-install)
> [](https://x.com/intent/follow?screen_name=0xCodila)
> 
> **[🚀&nbsp;Install](#-install)** &nbsp;·&nbsp;
> **[🧭&nbsp;Pick a skill](#-pick-a-skill)** &nbsp;·&nbsp;
> **[🧰&nbsp;The 16 skills](#-the-16-skills)** &nbsp;·&nbsp;
> **[📜&nbsp;Rules](#-the-agentsmd-rules)** &nbsp;·&nbsp;
> **[🔍&nbsp;Sources](SOURCES.md)** &nbsp;·&nbsp;
> **[🧹&nbsp;Uninstall](#-uninstall)**
> 
> ⭐ If this helps you, star the repo so others can find it, and follow @0xCodila for more Codex setups.
> 
> ---
> 
> 
> ## 🚀 Install
> 
> **Let Codex do it.** Paste this into Codex:
> 
> ```
> Install the skills from github.com/51bodila/101-percent-of-astra-6.3: clone it to a temporary folder, read install.sh (macOS or Linux) or install.ps1 (Windows) before you run it, run it (on Windows: powershell -ExecutionPolicy Bypass -File install.ps1), and show me what it changed. Don't change anything else.
> ```
> 
> **macOS or Linux:**
> 
> ```
> git clone https://github.com/51bodila/101-percent-of-astra-6.3
> cd 101-percent-of-astra-6.3
> bash install.sh
> ```
> 
> **Windows (PowerShell):**
> 
> ```
> git clone https://github.com/51bodila/101-percent-of-astra-6.3
> cd 101-percent-of-astra-6.3
> powershell -ExecutionPolicy Bypass -File .\install.ps1
> ```
> 
> `-ExecutionPolicy Bypass` applies only to this one run. It does not change your settings.
> 
> **As a Codex plugin (skills only).** This adds the 16 skills, without the AGENTS.md rules and the profile:
> 
> ```
> codex plugin marketplace add 51bodila/101-percent-of-astra-6.3
> codex plugin add 101-percent-of-astra@51bodila
> ```
> 
> Codex then lists the skills as `101-percent-of-astra:astra-ui` and so on. Pick one way to install, not both, or every skill shows up twice.
> 
> **Requirements:** Codex CLI or the desktop app with access to GPT-6.3 Astra. `codex -p astra` needs Codex 0.134.0 or newer, which reads the separate profile file this repo installs. `/goal` needs Codex 0.178.0 or newer. The plugin route was tested with Codex 0.178.0.
> 
> 
> ## 🔧 What the installer changes
> 
> - Copies the 16 skills to `~/.agents/skills/`. A different folder with the same name is moved to `~/.agents/skills-backup/` first.
> - Writes the profile to `~/.codex/astra.config.toml` (or to `$CODEX_HOME` if you set it). A different existing file is backed up first.
> - Adds one block to `~/.codex/AGENTS.md` between `` and ``. Your own lines stay. The old file is saved as `AGENTS.md.bak-101-percent-of-astra-6.3-...`.
> - Never touches `config.toml`. Never uses sudo.
> - Running it again changes nothing.
> - If `~/.codex/AGENTS.override.md` exists, it tells you, because Codex reads that file instead of AGENTS.md.
> 
> 
> ## 🧹 Uninstall
> 
> From the repo folder (clone it again if you deleted it):
> 
> ```
> bash uninstall.sh
> ```
> 
> On Windows: `powershell -ExecutionPolicy Bypass -File .\uninstall.ps1`
> 
> It removes the 16 skills, the profile and the rules block, and backs up AGENTS.md first. Your own lines in AGENTS.md stay. A skill or profile that you changed is moved aside, not deleted. Running it again changes nothing.
> 
> Backups stay until you delete them: `~/.agents/skills-backup/` and the `*.bak-101-percent-of-astra-6.3-*` files next to `~/.codex/AGENTS.md` and `astra.config.toml`.
> 
> Plugin route: `codex plugin remove 101-percent-of-astra@51bodila`, then `codex plugin marketplace remove 51bodila`.
> 
> 
> ## 💡 Why
> 
> - **Effort.** OpenAI's launch page: "At medium effort, a setting people more commonly use for day-to-day work, GPT-6.3 Astra achieves the highest scores and the lowest cost per task across key benchmarks." The profile here runs Astra at medium.
> - **Scope.** The system card says that "when permission was required, GPT-6.3 Astra was also more likely to proceed without asking." The AGENTS.md rules here set clear limits on what it may do on its own.
> - **Old prompts.** OpenAI's 6.3 guide: "Try removing broad instructions about formatting, coding style, and frontend design one at a time." `$astra-tune-instructions` does that, with backups and a diff.
> - **Cost.** OpenAI's prompting guide: "Start with GPT-6.2 Sol for everyday coding." `$astra-pick-effort` tells you when Astra is worth it, and at which effort.
> - **Skills.** Since Codex 0.176.0 the model sees only skill names and locations, not descriptions. Each skill here has a name that says what it does. Codex can open 7 of them on its own, and AGENTS.md says when. You call the other 9 by name.
> 
> 
> ## ⚡ What is this?
> 
> GPT-6.3 Astra, set up the way OpenAI's own docs and engineers recommend: **16 Agent Skills, one block of AGENTS.md rules and one Codex profile**, in one install.
> 
> - 🧰 **16 skills that stay out of the way.** On a small task Codex opens none of them. On big work, AGENTS.md points Codex to the matching skill: a UI, motion, a big refactor, a PR review, a security check, a big new build, or a split across subagents when you ask for one. Codex doesn't list or open the other 9 until you call them by name. Trim old prompts, brief a task, plan a big build, run a long task in Persistent mode, push one number overnight, pick the effort, check the result, stop repeat mistakes, keep a project wiki, split work across agents, build a UI, check motion, refactor safely, review with your own rules, test your rules and skills, and find security holes.
> - 📜 **10 short rules for AGENTS.md**, added as one marked block. Short on purpose, because Codex reads AGENTS.md on every request. Your own lines stay.
> - 🧩 **A Codex profile**: `codex -p astra` runs `gpt-6.3-astra` at medium effort, which OpenAI's launch page says "achieves the highest scores and the lowest cost per task across key benchmarks". Your `config.toml` is never touched.
> - 🔍 **Every rule has a source** in [SOURCES.md](SOURCES.md), with a link. The few rules that are our own are marked OURS there.
> - 🧪 **Tested** on Ubuntu and Windows on every push, and on macOS 15 (Intel) by hand. Running the installer twice changes nothing, and the uninstaller removes what it added.
> 
> > [!TIP]
> > **Fastest way in:** paste the prompt from [Install](#-install) into Codex. It reads the installer before it runs it, then shows you what changed.
> 
> [](https://chatgpt.com/?q=Read%20github.com%2F51bodila%2F101-percent-of-astra-6.3%20and%20help%20me%20pick%20which%20of%20its%2016%20Codex%20skills%20to%20use%20with%20GPT-6.3%20Astra.%20Ask%20me%202%20short%20questions%2C%20one%20at%20a%20time%20%28what%20I%20am%20working%20on%2C%20and%20what%20goes%20wrong%20now%29%2C%20then%20name%20the%20skill%20and%20the%20exact%20%24%20command%20to%20type%20in%20Codex.)
> 
> ---
> 
> 
> ## 🧭 Pick a skill
> 
> | You want to… | Type this in Codex |
> | --- | --- |
> | Clean up an AGENTS.md or prompts written for older models | `$astra-tune-instructions` |
> | Turn a rough request into a clear brief before a real task | `$astra-task-brief fix the failing login test` |
> | Build something new or big without a mess | `$astra-spec-first` |
> | Run a long, hard task that checks its own progress | `$astra-persistent-mode` |
> | Leave Codex working overnight to push one number: speed, size or a score | `$astra-overnight` |
> | Pick the model, effort and speed, or find out why a task cost so much | `$astra-pick-effort` |
> | Make sure "done" really means done | `$astra-verify-done` |
> | Stop Codex from making the same mistake twice | `$astra-retro` |
> | Make each new chat start with what the last one learned | `$astra-wiki` |
> | Split a big task across several agents without a mess | `$astra-subagents` |
> | Build or fix a UI that matches a design | `$astra-ui` |
> | Make an animation or a video and check it frame by frame | `$astra-motion` |
> | Refactor or migrate code without breaking it | `$astra-refactor` |
> | Review a PR with your project's own rules | `$astra-code-review` |
> | Check that a rule or a skill actually helps | `$astra-evals` |
> | Find security holes and keep secrets away from the agent | `$astra-security` 

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]]

[GitHub](https://github.com/51bodila/101-percent-of-astra-6.3)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "51bodila--101-percent-of-astra-6.3"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "PowerShell" AND file.name != "51bodila--101-percent-of-astra-6.3" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W52" AND file.name != "51bodila--101-percent-of-astra-6.3"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "51bodila--101-percent-of-astra-6.3" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "51bodila" AND file.name != "51bodila--101-percent-of-astra-6.3"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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
> const me = dv.page("Repos/51bodila--101-percent-of-astra-6.3");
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

- [[2026-12-24|2026-12-24]] — 首次收錄，1.6k stars
