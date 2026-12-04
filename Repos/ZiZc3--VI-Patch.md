---
repo: ZiZc3/VI-Patch
url: https://github.com/ZiZc3/VI-Patch
owner: ZiZc3
owner_type: User
language: C
license: N/A
description: "VI patches for PS5"
homepage: ""
stars: 1153
stars_per_day: 192
forks: 44
open_issues: 100
created: 2026-11-27
pushed_at: 2026-12-03
first_seen: 2026-12-04
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v1.9.2"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-04
use_case: ""
priority: medium
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-11"
contributor_count: 4
engagement: "low"
issue_close_rate: 31
repo_size_kb: 6399
readme_length: 8353
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-04"
star_history: "2026-12-04:1153"
tags:
  - github
  - "category/other"
  - "lang/c"
aliases:
  - "VI-Patch"
  - "ZiZc3/VI-Patch"
---

# VI-Patch

**1.2k** stars · **192** stars/天 · 建立 6 天前 · C · 未標註授權

```dataviewjs
const me = dv.page("Repos/ZiZc3--VI-Patch");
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

`v1.9.2`

> [!summary] 一句話摘要
> VI patches for PS5

## 專案簡介

VI patches for PS5

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/ZiZc3--VI-Patch");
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
> const me = dv.page("Repos/ZiZc3--VI-Patch");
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
| Forks | 44 |
| Open Issues | 100 |
| Issue 解決率 | 31% (44 closed) |
| 最後推送 | 2026-12-03 |
| 建立日期 | 2026-11-27 |
| Repo 大小 | 6.2 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/ZiZc3/VI-Patch) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "C" : 99
>     "Assembly" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@ZiZc3](https://github.com/ZiZc3) | 103 |
> | [@SoftCastleCode](https://github.com/SoftCastleCode) | 16 |
> | [@TheaCriminal](https://github.com/TheaCriminal) | 3 |
> | [@FranLMSP](https://github.com/FranLMSP) | 1 |

**最新版本**：v1.9.2 — VI-Patch v1.9.2 (2026-12-03)

> [!info]- Release Notes
> ## Patches
> 
> ## Custom radio fixes (payload)
> 
> - **Artist and title:** the wheel shows **Artist - Title** from the song's own tags (MP3 and FLAC). Songs without tags still show the file name.
> - **R2 / L2 skip fixed:** skipping with the wheel open on Custom Before, it often needed 2 or 3 presses.
> - Fixes **Radio Volume** no longer goes silent by itself.
> - **No crash when loading a save** while Custom radio is on #135.
> 
> ## Gyro aim (payload)
> 
> - **Gyro Sensitivity X** and **Gyro Sensitivity Y:** separate sliders for left / right and up / down by [**FranLMSP**](https://github.com/FranLMSP) #151
> - **Gyro Invert X** and **Gyro Invert Y** new rows in the **VI-PATCH** tab → **Camera**.
> 
> ---
> 
> ## Run Payload
> 
> **Use either the XML or the payload, not both.**
> 
> 1. Send `vi-patch.elf` with your payload loader.
> 2. Start the game.
> 3. 60 FPS and Weather fix on by default. you can enable other patches in-game settings or in  `/data/vi-patch/vipatch.txt`
> 
> > [!TIP]
> > **Choose your patches** in `/data/vi-patch/vipatch.txt` (made on the first run). Set a patch to `1` for on or `0` for off, Changes apply the next time you start the game.
> >
> > ```ini
> > 60 FPS=1
> > 40 FPS=0

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-02 ~ 2026-12-03）
> **活躍天數** 2 天 · **最新 commit** 1.9.2

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#136](https://github.com/ZiZc3/VI-Patch/issues/136) | Frame Generation | 7 | 1 |
> | [#116](https://github.com/ZiZc3/VI-Patch/issues/116) | Feature Request: Create a Repo | 4 | 0 |
> | [#123](https://github.com/ZiZc3/VI-Patch/issues/123) | Uncensor patch not working | 3 | 1 |
> | [#92](https://github.com/ZiZc3/VI-Patch/issues/92) | Suggestion for a patch - disable Criminal Profile tiers | 2 | 3 |
> | [#82](https://github.com/ZiZc3/VI-Patch/issues/82) | Softlock in story missions when using "Mandy/Vicky replaces  | 2 | 3 |

## README 摘錄

> [!info]- 展開查看原文 README
> VI-Patch
> 
>   Patches for Grand Theft Auto VI PS5.
> 
>   PPSA38500 &nbsp;&middot;&nbsp;
>   v01.002.001 &nbsp;&middot;&nbsp;
>   v01.002.002
> 
> ---
> 
> VI-Patch is a set of patches for Grand Theft Auto VI. Use them with [PS Patch System](https://github.com/illusionyy/ps-patch-system), or with the **VI-Patch Payload**.
> 
> ---
> 
> ## Patches
> 
> - **Unlock FPS**: 60 FPS at 60 Hz, or 120 FPS at 120 Hz (forced on in PS Patch System settings).
> 
> - **60 FPS**: removes the 30 fps cap. Needs 120 Hz forced on in PS Patch System settings.
> 
> - **40 FPS**: locks the game at a steady 40 FPS. Needs 120 Hz output (forced on in PS Patch System settings).
> 
> - **1080p**: renders the game at 1080p instead of 1440p. Works on its own (30 FPS) or together with 60 FPS.
> 
> - **720p**: renders at 720p instead of 1440p, Use it together with 60 FPS.
> 
> - **PS5 Pro (TAA / PSSR) preset**: The game uses the base PS5 graphics preset, for more FPS. **with TAA** gives the most FPS; **with PSSR** keeps the Pro's PSSR upscaler Use only one. Made By [Criminal](https://github.com/TheaCriminal) and Raul.
> 
> - **Ultrawide 21:9 / 32:9**: for ultrawide monitors. The game renders 21:9 or 32:9 squeezed into the 16:9 signal (the PS5 only outputs 16:9), and your monitor stretches it back. Not compatible with Third person FOV patch.
> 
> - **Weather fix**: on version 01.002.001 the weather gets stuck on sunny days (a game bug). This brings back rain, storms, hurricanes, fog and the four seasons.
> 
> - **Weather fix Classic**: the first Weather fix. Rain, storms, fog and all seasons come back, without following the story chapters. Use this **or** Weather fix, not both.
> 
> - **Uncensored Experimental Patch**: Australia/New Zealand version Restores the removed items and their stamina boost.
> 
> - **Close game fix**: fixes the hang and the `CE-108255-1` error when you close the game. Made by [Eizovoid](https://github.com/Eizovoid/gta-vi-ps5-patches).
> 
> - **First person**: press **R3** + **D-pad Right** to switch between first and third person. FOV can be change using the Unlock hidden settings patch.
> 
> - **Skip intro logos**: the Rockstar logo movie is skipped, so the game goes straight to loading.
> 
> - **Mandy replaces Lucia**: Lucia becomes Mandy, with her own face, body and outfits. Works in a new game and on loaded saves: on a save, Lucia's saved look turns into Mandy a few seconds after loading.
> 
> - **Vicky replaces Lucia**: Lucia becomes Vicky, with her own face and default outfit. Just a model swap, expect bugs. Works in a new game and on loaded saves: on a save, Lucia's saved look turns into Vicky a few seconds after loading.
> 
> - **Custom radio**: a new **Custom** station in the radio wheel that plays **your own music**. Put **MP3, FLAC, OGG or WAV** files in `/data/vi-patch/radio/` or create a folder called `radio` on a USB drive and use it. In a car, open radio menu and pick **Custom** its has [VI icon](https://github.com/ZiZc3/VI-Patch/blob/main/src/icon/custom-icon-flat.png). **L3** + **D-pad Right / Left** = next / previous song. New songs are found every time the game starts.
> 
> - **Unlock hidden settings**: shows the settings game hide in the menu. **Camera → First Person** field of view and in vehicles, head bob, camera auto level, first person in cover / vehicles / ragdoll, hood camera, underwater and **Controller → First Person Aim and Look** first-person look and aim sensitivity and acceleration, plus mouse settings.
> 
> - **Third person FOV**: a wider or closer third-person view, set in `/data/vi-patch/fov.txt` and can be changed while you play.
> 
> - **No clothing**: hold **D-pad Down** and press **R3** to take the clothes off. Do it again to put them back on. Works on Jason and Lucia.
> 
> - **Freecam**: press **R3** + **D-pad Left** to fly the camera freely, and again to go back. **Left stick** moves, **right stick** looks, **R1** / **L1** go up / down, hold **R2** to go faster or **L2** to go slower, **D-pad Up** / **Down** double or halve the speed (with the payload it is kept in `/data/vi-patch/freecam.txt`). The game keeps running and the character stays where it is. Made by [SoftCastleCode](https://github.com/SoftCastleCode).
> 
> - **Gyro aim**: aim by moving your controller. Hold **L2** in third person, first person and when aiming down sights (**R3** while aiming in first person). In the payload it is the **Gyro Aim** row in the **VI-PATCH** tab (off by default). The **Camera** tab has separate **Gyro Sensitivity X** and **Gyro Sensitivity Y** sliders for the left/right and up/down sensitivity.
> 
> - **No Vignette**: no dark corners when you drive fast or aim.
> 
> - **No Dark Edges**: removes the darkening at the top, bottom and sides of the screen.
> 
> - **No Motion Blur**: fully removes the motion blur, The game's own setting only lowers it.
> 
> - **No Bloom**: removes the bloom glow around lights, the sun and the sky.
> 
> - **No depth of field**: turns off the depth of field effect.
> 
> - **No lens flare**: removes lens flares from the sun and lights.
> 
> - **No Camera Shake**: removes the camera shake when shooting, from explosions and while driving fast.
> 
> - **Color filter (payload only)**: give the whole game a color look from the VI-PATCH tab → Picture. Color Filter picks the look Changes live and is kept for the next start; the game's own effects (and cutscenes that use them) take over while they run. **Needs Unlock hidden settings**. Made by [SoftCastleCode](https://github.com/SoftCastleCode).
> 
>   
>   0 Off (the game)1 Vice Neon2 Miami Pink
>   3 Mexico Filter4 Golden Hour5 Synthwave
>   6 Noir7 Old Film8 Night Vision
>   9 Bleach10 Cold Blue11 Matrix
>   
> 
> ---
> 
> Use either the XML or the payload, not both.
> 
> ## Run XML
> 
> You need a PS5 with **[PS Patch System](https://github.com/illusionyy/ps-patch-system)** running.
> 
> 1. Copy `PPSA38500.xml` to `/data/user/patches/xml_prospero/`.
> 2. Turn on the patches you want in PS Patch System.
> 3. Start the game.
> 
> ## Run Payload
> 
> 1. Send `vi-patch.elf` with your payload loader **before** you start the game.
> 2. Start the game.
> 3. 60 FPS and Weather fix on by default. and you can enable other patches in `/data/vi-patch/vipatch.txt`
> 
> > [!TIP]
> > **Choose your patches** in `/data/vi-patch/vipatch.txt` (made on the first run). Set a patch to `1` for on or `0` for off, then send the payload again before you start the game.
> >
> > ```ini
> > 60 FPS=1
> > 40 FPS=0
> > 120 Hz=1
> > 1080p=0
> > 720p=0
> > First person=0
> > No Vignette=0
> > No Dark Edges=0
> > No depth of field=0
> > No lens flare=0
> > No Motion Blur=0
> > No Camera Shake=0
> > No Bloom=0
> > Freecam=0
> > Gyro aim=0
> > Custom radio=1
> > Skip intro logos=0
> > Weather fix=1
> > Weather fix Classic=0
> > No clothing=0
> > Mandy replaces Lucia=0
> > Vicky replaces Lucia=0
> > Close game fix=0
> > Uncensored=0
> > PS5 preset on PS5 Pro with PSSR=0
> > PS5 preset on PS5 Pro with TAA=0
> > Unlock hidden settings=1
> > Ultrawide 21:9=0
> > Ultrawide 32:9=0
> > FOV=1
> > ```
> 
> > [!IMPORTANT]
> > The patches are made for game version **01.002.001** and **01.002.002** only.
> 
> ---
> 
> ## Credits
> 
> - **[PS Patch System](https://github.com/illusionyy/ps-patch-system)** by illusionyy: the patch loader
> - **[Eizovoid](https://github.com/Eizovoid/gta-vi-ps5-patches)**: the Close game fix
> - **[idarius](https://github.com/idarius)** & **[TaPiOn-](https://github.com/TaPiOn-)**: findings behind the Weather fix
> - **Criminal**: the 60 FPS patch, Unlock FPS, the frame-time fix and the PS5 Pro presets
> - **[HSgod](https://github.com/HSgod/ps5-fpsunlocker-gta6)**: research on the 30 FPS cap and the render resolution, and the 120 Hz route
> - **[OverkillLabs3](https://github.com/OverkillLabs3)**: the research and patch behind No Dark Edges
> - **[Kemerd / VIctory](https://github.com/Kemerd/VIctory-NVIDIA-RT)**: the projection method used by the FOV patch
> - **[SoftCastleCode](https://github.com/SoftCastleCode)**: the Freecam, the no clothing fix and the Color filter, Mandy / Vicky on loaded saves
> - **[Swordpdf](https://github.com/Swordpdf/ps5-mvfg)**: the 120 Hz timing used by the payload
> - **[mackron / dr_libs](https://github.com/mackron/dr_libs)** and **Sean B

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/ZiZc3/VI-Patch)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "ZiZc3--VI-Patch"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "C" AND file.name != "ZiZc3--VI-Patch" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "ZiZc3--VI-Patch"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/ZiZc3--VI-Patch");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "ZiZc3--VI-Patch" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "ZiZc3" AND file.name != "ZiZc3--VI-Patch"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/ZiZc3--VI-Patch");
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
> const me = dv.page("Repos/ZiZc3--VI-Patch");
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
> const me = dv.page("Repos/ZiZc3--VI-Patch");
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
> const me = dv.page("Repos/ZiZc3--VI-Patch");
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
> const me = dv.page("Repos/ZiZc3--VI-Patch");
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

> **2026-12-04** — 首次收錄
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

- [[2026-12-04|2026-12-04]] — 首次收錄，1.2k stars
