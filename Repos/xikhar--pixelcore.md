---
repo: xikhar/pixelcore
url: https://github.com/xikhar/pixelcore
owner: xikhar
owner_type: User
language: JavaScript
license: MIT
description: "An Agent Skill for making pixel art games and animations"
homepage: ""
stars: 2543
stars_per_day: 363
forks: 205
open_issues: 5
created: 2026-12-04
pushed_at: 2026-12-05
first_seen: 2026-12-08
week: "2026-W50"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.2.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-08
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 4
next_review: "2026-12-14"
contributor_count: 1
engagement: "low"
issue_close_rate: 0
repo_size_kb: 12572
readme_length: 9450
bus_factor: 1
last_release_days: 3
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-08"
star_history: "2026-12-08:1732,2026-12-09:2149,2026-12-10:2363,2026-12-11:2543"
tags:
  - github
  - "category/other"
  - "lang/javascript"
aliases:
  - "pixelcore"
  - "xikhar/pixelcore"
---

# pixelcore

**1.7k** stars · **433** stars/天 · 建立 4 天前 · JavaScript · MIT

```dataviewjs
const me = dv.page("Repos/xikhar--pixelcore");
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

`個人專案` `v0.2.0`

> [!summary] 一句話摘要
> An Agent Skill for making pixel art games and animations

## 專案簡介

An Agent Skill for making pixel art games and animations

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/xikhar--pixelcore");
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
> const me = dv.page("Repos/xikhar--pixelcore");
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
| Forks | 153 |
| Open Issues | 4 |
| Issue 解決率 | 0% (0 closed) |
| 最後推送 | 2026-12-05 |
| 建立日期 | 2026-12-04 |
| Repo 大小 | 12.3 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/xikhar/pixelcore) |

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@xikhar](https://github.com/xikhar) | 2 |

**最新版本**：v0.2.0 — pixelcore 0.2.0 (2026-12-05)

> [!info]- Release Notes
> A release of fixes. 0.1.0 was used cold for a still, a loop, a small game and a character sheet; what went wrong in
> those builds is fixed here, in the engine, in the scripts and in what the guidance tells an agent to do.
> 
> - **A first page for each kind of work.** `new-project.mjs --kind <still | loop | film | game | character | ui>`
>   starts from a small page that already runs on a template plan, where 0.1.0 handed every job the same game demo to
>   take apart.
> - **Less to read before the first frame.** `ref.mjs --route <kind>` prints what one deliverable reads, step by
>   step: 9 to 66 KB a route, by section, where 0.1.0 mostly named whole reference files.
> - **Shadows and lamps look right by default.** Shadows follow the height of what casts them, short shadows have
>   clean edges, a thin roof can shade what is under it, lamp pools keep their colour, a lamp's own glow is a lamp and
>   not a white disc, and a sky is painted in bands.
> - **Figures read from every side.** Small marks on a body-plan figure no longer shimmer, front and back views are
>   drawn with feet, snout and eyes in place, crossing legs stay two legs, and a model sheet is checked view by view.
> - **Games play from the first frame.** The hero of a level made from a plan no longer stops at a one-tile step, is
>   not cut by the frame at the world's ends and does not flicker at a wall; a game is captured while it plays, not
>   at tick 0.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-04 ~ 2026-12-05）
> **活躍天數** 2 天 · **最新 commit** pixelcore 0.2.0

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#3](https://github.com/xikhar/pixelcore/issues/3) | Windows: "[gl] link failed for composite" on the default D3D | 0 | 2 |
> | [#1](https://github.com/xikhar/pixelcore/issues/1) | Scripts exit 0 with no output when the skill folder is symli | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # pixelcore
> 
> An Agent Skill for making lit, layered, living pixel art: games, films and seamless loops, stills, posters, UI
> screens and animated characters, for any subject, from whatever you bring (words alone, a photo, a painting, pixel
> art, a rough sketch, a screenshot of your own game, a clip), at any frame size and aspect. Nothing is drawn from
> sprite sheets. Every frame is composed from a small set of general primitives: depth planes; surfaces with a shape,
> a form and a material; light operators (key, fill, lamps, cast and contact shadow, haze, reflection, gloss, light
> through, bloom); and motion operators for any painted shape. A bundled zero-dependency WebGL2 engine computes the
> light, so it is never painted in, and snaps the lit frame to a deliberate palette. The skill teaches the method and
> ships the engine plus headless tools for planning from a reference, capturing, recording and checking the work. The
> subject, palette, layout and size always come from your prompt.
> 
>   
>   
> 
> Made with the engine: each was made by one agent from a short brief, using only the shipped engine and scripts (6 s seamless loops).
> 
> ## Install
> 
> ```sh
> npx skills add xikhar/pixelcore            # into the current project
> npx skills add xikhar/pixelcore -g         # for your user, every project
> npx skills add xikhar/pixelcore -a claude-code
> ```
> 
> Manual install: copy the folder `skills/pixelcore/` to `~/.claude/skills/pixelcore/` (Claude Code) or to your
> agent's skills folder (for example `.agents/skills/pixelcore/`).
> 
> Upgrading: install it again the same way, or replace that folder. A project made with an earlier version holds its
> own copy of the engine and keeps it until you replace the project's `engine/` folder. What changed, what to check
> when upgrading and the known limits: [CHANGELOG.md](CHANGELOG.md).
> 
> ## What you get
> 
> | part | where | what |
> |---|---|---|
> | guidance | `SKILL.md`, `references/*.md` | what a frame is made of (planes, shapes, forms, materials, light operators, motion operators) and how to choose each by a thing's properties; one method from any input to a plan, a blockout and region checks; how to animate any shape; the look's laws with their reasons; a clocked process with look rounds; formats, figures, sound, measurable checks; worked examples, fenced as examples |
> | engine | `assets/engine/` | 146 plain ES modules, WebGL2 + Web Audio, no dependencies. Primitives: a layer stack with depth, parallax and haze per plane; one `paintSurface(shape, form, material)` for any surface on any plane (tilted planes with their own coordinates, round and relief forms, patterns that foreshorten and drop out when small); recipes and receding fields so nothing is stamped twice; material light props (receive, gloss, light through, reflect, unlit); deferred 2D light with a key set by two angles, lamps, bounce, cast and baked contact shadow, haze, shafts, spills from emitters, reflection about a line, bloom and a palette snap; fields, pivoted parts, warps, described and measured motions, cycles and states. Also: a figure kit with body plans and views, physics, cameras, an autopilot, a UI kit, audio with synth voices, an app framework with scripted input and a scriptable page contract. Every default length scales with the frame |
> | first pages | `assets/pages/`, `assets/starter/` | one first page per deliverable (`still.js`, `loop.js`, `game.js`, `character.js`, `ui.js`): the plan as a first lit frame, a loop with its movers, a level that plays, a model sheet, a UI over a backdrop; and a deliberately plain grey demo scene to take apart, every placeholder marked `REPLACE ME` |
> | scripts | `scripts/` | Node tools: `new-project` (`--kind ` for the first page, any `--size WxH`), `ref` (what one deliverable reads: `--route `, `--route  --step `; one section of a reference: ` `), `serve`, `refkit` (a plan from a picture or a brief, a blockout, region-by-material and repeated-object checks, grid, palette, crop, sheet, compare), `round` (one look round: the budget clock and its verdict, the frame with crops, what is open, a look list, and a short NEXT block; `--handover` is the only way to hand over), `shot` (settled PNGs, one debug view per light operator, light sweeps, moments of one run, `--strict` for the error check), `record` (frame-stepped MP4 / GIF with scripted input and sound, a seam verdict and motion measures; `--pix-fmt yuv444p` for full colour per px), `look` (style metrics), `rigid` (background-light check), `node-run` (bake and step a page in Node; `--hold right --trace ` walks a game with one direction held), `build-single` (one HTML file), `harness` (headless Chrome driver), `selftest` |
> | gallery | `assets/gallery/` | engine renders, frames made with the engine, and generated images, each labelled; `references/gallery.md` says what each one teaches |
> 
> ## Gallery
> 
> None of these is a default. They show range and quality; your brief decides what gets made.
> 
> **Engine render**: real frames from a game built on this engine, at the size they were captured (640×360; the engine runs at any size).
> 
> | | | |
> |---|---|---|
> |  |  |  |
> |  |  |  |
> 
> Engine render, debug views of one frame: the albedo is flat mid-tone material and the light view carries the structure.
> 
> **Made with the engine**: stills from the two loops above.
> 
> | | |
> |---|---|
> |  |  |
> 
> **Generated**: made with an image model using engine renders as style-only inputs, then snapped to their pixel grid.
> These are pictures, not engine output; no light was computed. They show the style on subjects far from the engine
> renders.
> 
> | | | |
> |---|---|---|
> |  |  |  |
> |  |  |  |
> |  |  |  |
> 
> ## How to use
> 
> Ask your agent for the work in plain words. The skill triggers on pixel art, retro visuals, 2D games, platformers,
> pixel animation, parallax and 2D lighting. Bring what you have: words alone are enough, and a photo, a painting,
> pixel art, a sketch, a screenshot of your own game or a clip each steer a different part of the result. Say what
> matters to you (subject, mood, palette, size, length, how much time to spend) and leave the rest to the agent.
> Examples:
> 
> - "A 480×270 side-scrolling platformer screen: a hillside lumber camp at noon with hard shadows, one controllable
>   character, and a single HTML file I can share."
> - "A 6-second seamless pixel loop of a cable-car station at dusk, its cars moving and its lamps coming on. Give me
>   an MP4 and a GIF."
> - "A 270×480 pixel-art poster of a quarry lift in fog at night, lit by its work lamps."
> - "Design a small fox-like wanderer in pixel art: a sheet with front, three-quarter, side and back views, plus idle
>   and walk loops as GIFs."
> - "Here is a photo of my street. Build a still of it at dawn in pixel art." / "Here is my sketch of the layout."
> - "Here is a screenshot of my game (256×224, top-down). Add a boiler room in exactly this style."
> 
> The agent starts a budget clock, names the deliverable (still, loop, film, game, character or UI) and reads only
> what that deliverable needs (`scripts/ref.mjs --route `). It turns your input into a plan: one row per visible
> thing, naming its plane, shape, form, material, light and motion, in fractions of the frame. The deliverable's first
> page shows the plan as a first lit frame; from there the agent builds the surfaces, the light (one operator at a
> time) and the motion. Most of the time goes to look rounds: `scripts/round.mjs` shows the frame with close-up crops
> (beside your picture when you gave one), measures it, and prints the time left, what is still open and the next
> step; `scripts/refkit.mjs regions` checks each region for what it is made of, not only its tone. The agent never
> waits for the clock. At about 80 % of the budget the round says CAPTURE NOW: the agent captures once, runs the
> checks and hands over through `round.mjs --handover`, whose line opens its notes with the minutes used and what is
> still open; the notes then say what it checked and what it did not. Without a stated budget it plans about 45
> minutes for a still or 

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/xikhar/pixelcore)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "xikhar--pixelcore"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "JavaScript" AND file.name != "xikhar--pixelcore" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "xikhar--pixelcore"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/xikhar--pixelcore");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "xikhar--pixelcore" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "xikhar" AND file.name != "xikhar--pixelcore"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/xikhar--pixelcore");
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
> const me = dv.page("Repos/xikhar--pixelcore");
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
> const me = dv.page("Repos/xikhar--pixelcore");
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
> const me = dv.page("Repos/xikhar--pixelcore");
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
> const me = dv.page("Repos/xikhar--pixelcore");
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

> **2026-12-08** — 首次收錄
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

- [[2026-12-11|2026-12-11]] — 再次上榜，2.5k stars
- [[2026-12-10|2026-12-10]] — 再次上榜，2.4k stars
- [[2026-12-09|2026-12-09]] — 再次上榜，2.1k stars
- [[2026-12-08|2026-12-08]] — 首次收錄，1.7k stars
