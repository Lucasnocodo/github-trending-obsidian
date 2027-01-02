---
repo: mino-minomushi/NatuPy
url: https://github.com/mino-minomushi/NatuPy
owner: mino-minomushi
owner_type: User
language: Python
license: MIT
description: "自然な乳揺れを、科学する。Natural Breast Motion Physics in Python"
homepage: ""
stars: 2732
stars_per_day: 683
forks: 260
open_issues: 2
created: 2026-12-29
pushed_at: 2027-01-01
first_seen: 2027-01-02
week: "2027-W01"
month: "2027-01"
category: "Other"
subcategory: ""
release_tag: ""
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2027-01-02
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2027-01-05"
contributor_count: 4
engagement: "low"
issue_close_rate: 0
repo_size_kb: 10437
readme_length: 7652
bus_factor: 1
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2027-01-02"
star_history: "2027-01-02:2732"
tags:
  - github
  - "category/other"
  - "lang/python"
aliases:
  - "NatuPy"
  - "mino-minomushi/NatuPy"
---

# NatuPy

**2.7k** stars · **683** stars/天 · 建立 4 天前 · Python · MIT

```dataviewjs
const me = dv.page("Repos/mino-minomushi--NatuPy");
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

> [!summary] 一句話摘要
> 自然な乳揺れを、科学する。Natural Breast Motion Physics in Python

## 專案簡介

自然な乳揺れを、科学する。Natural Breast Motion Physics in Python

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/mino-minomushi--NatuPy");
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
> const me = dv.page("Repos/mino-minomushi--NatuPy");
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
| Forks | 260 |
| Open Issues | 2 |
| Issue 解決率 | 0% (0 closed) |
| 最後推送 | 2027-01-01 |
| 建立日期 | 2026-12-29 |
| Repo 大小 | 10.2 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/mino-minomushi/NatuPy) |

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@mino-minomushi](https://github.com/mino-minomushi) | 9 |
> | [@claude](https://github.com/claude) | 5 |
> | [@yanboishere](https://github.com/yanboishere) | 2 |
> | [@Beey1234567](https://github.com/Beey1234567) | 1 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-31 ~ 2027-01-01）
> **活躍天數** 2 天 · **最新 commit** Merge pull request #6 from mino-minomushi/fix/offline-install

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#8](https://github.com/mino-minomushi/NatuPy/issues/8) | 胸 | 0 | 0 |
> | [#7](https://github.com/mino-minomushi/NatuPy/issues/7) | 胸最初 | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> # NatuPy
> 
> **Natural Breast Motion Physics in Python**
> 
> The science of natural breast motion. NatuPy is a Python library that reproduces the natural breast motion of 3D avatars
> with lightweight equations, based on finite-deformation finite element analysis (FEM).
> 
> Give it the motion of the thorax; it returns the displacement of 19 points on the breast surface. It replaces minutes of
> FEM with about 1 ms per frame. For adult bodies only.
> 
> [日本語の説明](README.ja.md) · [简体中文说明](README.zh-CN.md) · **[How to use it](docs/USAGE.md)** · [Equations](docs/MODEL.md) · **[Paper (PDF)](paper/NatuPy_paper_en.pdf)** ([Japanese](paper/NatuPy_paper_ja.pdf))
> 
> - Pure Python (3.9+), standard library only, no display needed
> - 9 sizes from 100 mL to **984.55 mL per breast (the largest size)** x 4 conditions (`none`, `bra`, `sports`, `bikini`)
> - `softness` and `damping` parameters for a stronger, longer sway
> - Causal: one call per frame, so it can run during playback
> 
> > **Status: experimental (0.1.0).** The model was compared with FEM, **not with measurements on people**.
> > Do not use it for medical decisions or to claim the performance of a garment.
> 
> ## Install
> 
> ```bash
> pip install git+https://github.com/mino-minomushi/NatuPy
> ```
> 
> To run the examples and the validation, clone the repository and run `pip install .` in it.
> 
> ## Use
> 
> ```python
> from natupy import SwayModel, drive_from_poses
> 
> drives = drive_from_poses(positions, rotations, fps=60, loop=True)   # animated thorax
> model = SwayModel(400, "sports", adult=True, side="L")
> for d in drives:
>     moved = model.step(1 / 60, d, arm=0.0)      # metres, thorax frame
>     print(moved["N3"])                          # tip: (left, up, forward)
> ```
> 
> `python examples/character.py` runs the whole path from a chest bone to moved vertices. **[docs/USAGE.md](docs/USAGE.md)**
> explains every step: axes for Blender, Unity, Unreal and glTF, bone offsets, loops, applying the result, and
> troubleshooting. From the command line, a CSV goes in and a CSV comes out:
> 
> ```bash
> natupy validation/run_unseen.csv --volume 400 --condition bra --adult -o out.csv
> ```
> 
> ### Input
> 
> | Value | Meaning |
> |---|---|
> | `drive[0:3]` | gravity minus acceleration of the thorax, m/s². Standing still is `(0, -9.80665, 0)` |
> | `drive[3:6]` | angular velocity, rad/s |
> | `drive[6:9]` | angular acceleration, rad/s² |
> | `arm` | arm swing, −1 to 1. `arm_swing(left_deg, right_deg)` computes it from the upper-arm angles |
> 
> All in the thorax frame: x = body's left, y = up, z = forward. Put the origin on the midline of the trunk so that the
> standing tip lands at `model.rest["N3"]`. Use one instance per side and per motion, or call `reset()`.
> Smooth captured motion first: the input contains second derivatives.
> 
> ### Sizes
> 
> One breast, in mL: 100, 200, 300, 400, 534.21, 635.07, 743.54, 859.93, **984.55 (largest)**. Other values raise an error.
> 
> As a rough guide, the table below maps each single-breast volume to its FEM tissue mass (at 0.935 g/mL) and
> approximate JP/EU single-letter cup sizes (where E ≈ US DD and F ≈ US DDD), based on standard single-breast
> cup-volume tables (~240 mL for 70A/32A up to ~1,000 mL for 70H/32H). Cup letters shift by about one letter per
> band size (band 75 / US 34 is roughly one letter smaller) and vary by brand and shape, so use them for
> orientation only — the model itself knows nothing but the volume. Every size runs in all four conditions
> (`none`, `bra`, `sports`, `bikini`).
> 
> | Volume of one breast (mL) | FEM mass (g) | ≈ Cup (band 70 / US 32) | ≈ Cup (band 65 / US 30) |
> |---|---|---|---|
> | 100 | 94 | ≤ A | AA–A |
> | 200 | 187 | A | A–B |
> | 300 | 281 | B | C |
> | 400 | 374 | C | D |
> | 534.21 | 499 | D–E | E–F |
> | 635.07 | 594 | E | F |
> | 743.54 | 695 | F | G |
> | 859.93 | 804 | G | H |
> | **984.55 (largest)** | 921 | H | I |
> 
> ### Stronger sway
> 
> ```python
> SwayModel(400, "bra", adult=True, softness=1.5, damping=0.5)
> ```
> 
> | Parameter | Range | Effect |
> |---|---|---|
> | `softness` | 1 (standard) to 2 | larger = wider sway, by roughly the same factor |
> | `damping` | 1 (standard) down to 0.25 | smaller = the sway lasts longer after a stop |
> 
> They are for the look: only the standard values were compared with FEM. [How much they change](docs/USAGE.md#6-make-the-sway-stronger)
> 
> ## How close is it to FEM?
> 
> Vertical range of the tip in one running cycle (mm, FEM → model). Only the "unseen" run says how the model does on new motion.
> 
> | Volume | Condition | Unseen run | Run used for fitting |
> |---|---|---|---|
> | 400 mL | none | 57.4 → 61.1 (+6%) | 52.7 → 54.4 |
> | 400 mL | bra | 37.1 → 33.3 (−10%) | 22.4 → 22.5 |
> | 400 mL | bikini | 49.4 → 42.9 (−13%) | 37.7 → 34.5 |
> | 400 mL | sports | 30.2 → 18.5 (−39%) * | 18.9 → 13.9 * |
> | 743.54 mL | none | 84.8 → 97.2 (+15%) * | 84.8 → 84.2 |
> | 743.54 mL | bra | 73.7 → 60.3 (−18%) | 51.8 → 50.8 |
> | 743.54 mL | bikini | 73.8 → 74.4 (+1%) * | 65.9 → 66.5 |
> | 743.54 mL | sports | 54.8 → 46.5 (−15%) * | 39.7 → 38.1 * |
> 
> \* The FEM run itself is doubtful (crushed elements or cloth passing through itself).
> 
> In a gentle dance, all nine sizes were compared. Over the 21 size and condition pairs that had not been evaluated before
> on motion outside the fit, the mean error was 0.61 mm (RMSE over 19 points) and 0.59 mm (tip range).
> 
> `python validation/validate.py` recomputes all 52 comparisons from the FEM displacements in `validation/fem/`
> ([results](validation/results.csv)).
> 
> ### Limits
> 
> - **Sports bra results are not reliable yet.** In running, the model moves too little.
> - Nothing above 984.55 mL, and no sizes in between. The two largest sizes were compared with FEM in the dance only.
> - The right side is an exact mirror image of the left. No separate FEM was run for it.
> - Raising the arms, touching, lying down and being upside down are not modelled.
> - Large rotation jumps and impacts beyond running are not part of the checks in this package.
> - Frame rate matters. Compared with 167 fps input, the tip range in running was 1 to 4% smaller at 60 fps and 4 to 12%
>   smaller at 30 fps. Use 60 fps or more.
> - The FEM used one adult body shape, one set of material values and a coarse mesh. People differ.
> 
> ## Paper
> 
> The derivation, the fitting procedure and the full validation are described in a three-page report, in English and in Japanese:
> 
> > るー, "Nonlinear Reduced-Order Fitting and Verification of FEM-Based Breast Surface Displacement for 3D Avatars",
> > 29 December 2026. [English](paper/NatuPy_paper_en.pdf) · [Japanese](paper/NatuPy_paper_ja.pdf)
> 
> | In the paper | In NatuPy |
> |---|---|
> | individual formula (個別式) | `SwayModel` with the standard `softness=1`, `damping=1` |
> | new / legacy running input | `validation/run_unseen.csv` / `run_fitted.csv` |
> | first-eval; tuned; additional and previously evaluated (dance) | `unseen`; `fitted`; `development` in `validation/results.csv` |
> | bare, bra, sports bra, bikini | `none`, `bra`, `sports`, `bikini` |
> 
> The interpolation between the nine sizes (`coeff_root`) in the paper is not part of NatuPy.
> 
> ## Adults only
> 
> The model describes an adult body. The constructor requires `adult=True`; please attach it to adult characters only.
> This is a request from the authors and not an extra condition on the license.
> 
> ## Development
> 
> ```bash
> pip install pytest
> pytest
> python validation/validate.py --check
> ```
> 
> The tests compare all 36 cases with the output of the original research code (agreement within 1e-6 mm).
> 
> ## License
> 
> [MIT](LICENSE), for the code, the coefficients and the FEM displacements.
> Copyright (c) 2026 るー ([@ru__ru__ru__ru](https://x.com/ru__ru__ru__ru) on X)
> 
> One validation motion is based on another MIT project: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/mino-minomushi/NatuPy)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "mino-minomushi--NatuPy"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Python" AND file.name != "mino-minomushi--NatuPy" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2027-W01" AND file.name != "mino-minomushi--NatuPy"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/mino-minomushi--NatuPy");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "mino-minomushi--NatuPy" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "mino-minomushi" AND file.name != "mino-minomushi--NatuPy"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/mino-minomushi--NatuPy");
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
> const me = dv.page("Repos/mino-minomushi--NatuPy");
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
> const me = dv.page("Repos/mino-minomushi--NatuPy");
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
> const me = dv.page("Repos/mino-minomushi--NatuPy");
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
> const me = dv.page("Repos/mino-minomushi--NatuPy");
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

> **2027-01-02** — 首次收錄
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

- [[2027-01-02|2027-01-02]] — 首次收錄，2.7k stars
