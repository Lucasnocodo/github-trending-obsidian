---
repo: canaone-ca/canada-one
url: https://github.com/canaone-ca/canada-one
owner: canaone-ca
owner_type: User
language: JavaScript
license: CC-BY-4.0
description: "Explore nine mini apps for life in Canada, with English and Russian guides to transit, weather and local services."
homepage: "https://canaone.ca/demo/"
stars: 1954
stars_per_day: 391
forks: 6
open_issues: 0
created: 2026-12-24
pushed_at: 2026-12-29
first_seen: 2026-12-29
week: "2026-W53"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v1.3.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-29
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 2
next_review: "2027-01-02"
contributor_count: 1
engagement: "low"
issue_close_rate: -1
repo_size_kb: 55501
readme_length: 8289
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-29"
star_history: "2026-12-29:1959,2026-12-30:1954"
tags:
  - github
  - "category/other"
  - "lang/javascript"
  - "topic/accessibility"
  - "topic/canada"
  - "topic/city_guide"
  - "topic/classifieds"
  - "topic/english_language"
aliases:
  - "canada-one"
  - "canaone-ca/canada-one"
---

# canada-one

**2.0k** stars · **490** stars/天 · 建立 4 天前 · JavaScript · CC-BY-4.0

```dataviewjs
const me = dv.page("Repos/canaone-ca--canada-one");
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

`個人專案` `v1.3.0`

`accessibility` `canada` `city-guide` `classifieds` `english-language` `local-news` `newcomers` `offline-first` `progressive-web-app` `public-transit` `russian-language` `toronto` `weather`

> [!summary] 一句話摘要
> Explore nine mini apps for life in Canada, with English and Russian guides to transit, weather and local services.

## 專案簡介

Explore nine mini apps for life in Canada, with English and Russian guides to transit, weather and local services.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/canaone-ca--canada-one");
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
> const me = dv.page("Repos/canaone-ca--canada-one");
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
| Forks | 4 |
| Open Issues | 0 |
| 最後推送 | 2026-12-29 |
| 建立日期 | 2026-12-24 |
| 官方網站 | [Link](https://canaone.ca/demo/) |
| Repo 大小 | 54.2 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/canaone-ca/canada-one) |
| Topics | `accessibility` `canada` `city-guide` `classifieds` `english-language` `local-news` `newcomers` `offline-first` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "JavaScript" : 79
>     "CSS" : 11
>     "HTML" : 8
>     "Python" : 2
>     "Dockerfile" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@canaone-ca](https://github.com/canaone-ca) | 3 |

**最新版本**：v1.3.0 — Canada One v1.3.0 (2026-12-29)

> [!info]- Release Notes
> - Compare seven days of weather in two cities. See the difference in daily highs and chance of precipitation. Your browser remembers the pair.
> - Pick phrases for a doctor’s visit. The English translation appears below each Russian phrase on phones and beside it on larger screens. Use the labelled lines on the printout to fill in details by hand. Print the card or reopen it offline after the first visit.
> 
> ## Try it
> 
> Extract the app archive and start a local server as described in its README. In Weather, select Toronto, open Compare and choose Calgary. On day one Calgary is 9 °C colder and its chance of precipitation is 80 percentage points lower. Older datasets without precipitation probabilities now show a dash for missing values.
> 
> In Health navigator, open Call phrases, select three phrases and choose Show doctor. Print the card to see just the heading and selected pairs. On a shared device, use Edit selection and Clear selection after the visit.
> 
> [City comparison](https://github.com/canaone-ca/canada-one/releases/download/v1.3.0/weather-en-1440.png) · [Phrase card](https://github.com/canaone-ca/canada-one/releases/download/v1.3.0/health-en-390.png)
> 
> Weather uses demo data. The phrase list is fixed. Saving requires local browser storage. For offline use, let the service worker install on the first visit over HTTPS or localhost.
> 
> 
> Live demo: https://canaone.ca/demo/?lang=en
> 
> ---
> 
> ## На русском
> 
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-24 ~ 2026-12-28）
> **活躍天數** 4 天 · **最新 commit** Compare weekly weather in two cities and print bilingual phrase cards

## README 摘錄

> [!info]- 展開查看原文 README
> # Canada One · Guides and mini apps
> 
> Plan your first weeks in Canada with a checklist for your province, then explore housing, jobs and local services in English or Russian.
> 
> **[Try the nine mini apps](https://canaone.ca/demo/?lang=en)** · [Читать по-русски](README_RU.md) · [Visit Canada One](https://canaone.ca/en/)
> 
> [](LICENSE) [](apps/canada-newcomer/LICENSE) [](https://github.com/canaone-ca/canada-one/releases/tag/v1.3.0)
> 
> ## What’s new in 1.3.0
> 
> Compare seven days of weather in two cities, with daily differences in temperature and chance of precipitation.
> 
> Select phrases to show a doctor in Russian and English on one screen. Print the card or use it offline after the first visit.
> 
> ## Quick start
> 
> 1. Open **New to Canada** in the demo and select your province.
> 2. Check off a task and watch your progress change. You can try the apps without signing in or installing anything.
> 3. For current listings and events, visit [Canada One](https://canaone.ca/en/). The demos use sample data.
> 
> ## Download everything in one file
> 
> **[Download the guide (PDF, English)](downloads/Canada-One-guide.pdf?raw=true)** — opens on a phone or computer; print it or send it to someone who needs it.
> 
> [Инструкция на русском (PDF)](downloads/Canada-One-instruktsiya.pdf?raw=true) · All files at once: the green **Code** button at the top of the page → **Download ZIP**. No GitHub account needed.
> 
> ## Video guide: Toronto road map
> 
> [](https://youtu.be/LsD3dI9nVEg)
> 
> Plan a trip, check road closures and cameras before you leave. [Open the map](https://canaone.ca/en/toronto/probki/) · step by step — [Toronto road map](en/15-toronto-road-map.md).
> 
> Short version — [Shorts](https://youtube.com/shorts/njPnJ9Bk-Zo) · all video guides — [playlist "How to use Canada One"](https://www.youtube.com/playlist?list=PLCbx2kI2X7A4).
> 
> ## What do you need to do?
> 
> | Task | Guide |
> |---|---|
> | Get to know the site | [Start in 5 minutes](en/01-start.md) |
> | Rent an apartment, room or basement | [Find a place to live](en/02-housing.md) |
> | Find work or say you're looking | [Find a job](en/03-jobs.md) |
> | Buy something or hire someone | [Buy or find a service](en/04-buy-or-hire.md) |
> | Sell, rent out or offer a service | [Post an ad](en/05-post-an-ad.md) |
> | Fix or take down your ad | [Edit or remove an ad](en/06-edit-or-remove.md) |
> | Keep your money safe | [Protect yourself from scams](en/07-avoid-scams.md) |
> | Settle in after moving | [Your first weeks in Canada](en/08-first-weeks.md) |
> | Find a doctor, pharmacy or hospital in Toronto | [Doctors and pharmacies](en/09-health.md) |
> | Check the subway, elevators or airport | [Getting around](en/10-transport.md) |
> | Find out when to leave and check traffic | [Toronto road map](en/15-toronto-road-map.md) |
> | Follow news and events | [News, events, weather](en/11-news-events-weather.md) |
> | Tell people about your business | [For businesses](en/12-business.md) |
> | Jump to a section | [Site map](en/13-site-map.md) |
> | Get a quick answer | [Questions and answers](en/14-faq.md) |
> 
> ## Other open tools
> 
> - **[Express Entry CRS calculator](https://github.com/canaone-ca/express-entry-crs-calculator)**: runs in the browser and sends nothing to a server. [Try it](https://canaone.ca/demo/crs/).
> - **[cityguide-mcp](https://github.com/canaone-ca/cityguide-mcp)**: for developers and site owners. It lets AI assistants answer from your own city guide, with a link to the page.
> 
> ## Who it is for
> 
> - **People who have just arrived or plan to move.** Documents, health care, housing, work and first steps, in order and in plain language.
> - **People who have lived in Canada for years.** Ads, trades, events in Russian and local news.
> - **Anyone helping parents, friends or clients.** Download the PDF and go through a section together.
> - **Businesses and landlords.** Posting an ad is free.
> 
> ## What Canada One can do
> 
> - **Classifieds:** jobs, housing, cars, items and services. Search in Russian or English; filter by city and price. Filters depend on the category.
> - **Free ads** with up to 6 photos. Every ad is reviewed before it goes live.
> - **A directory** of Russian-speaking businesses and specialists.
> - **City guides** for Toronto, Vancouver, Montreal, Calgary, Edmonton, Ottawa, Winnipeg and Halifax.
> - **A guide to Canada:** immigration, taxes, renting, health care, schools, driver's licences, banks.
> - **Toronto doctors, pharmacies and hospitals** with phone numbers and a short script for your call.
> - **Toronto subway:** stations, line status, elevators and what is nearby.
> - **Scam protection:** how to spot a scam and what to do if the money is already gone.
> - **News, events in Russian, weather, holidays and consulates.**
> - **Just for fun:** horoscopes, tarot and numerology, in Russian.
> 
> Not everything is in English yet. Some ads and articles are only in Russian.
> 
> ## Contact Canada One
> 
> | | |
> |---|---|
> | Website | [canaone.ca/en](https://canaone.ca/en/) |
> | Help | [canaone.ca/en/pomosh](https://canaone.ca/en/pomosh/) |
> | Phone | +1 416 876-7544 |
> | Email | privacy@canaone.ca |
> | Social | [Instagram](https://www.instagram.com/canada__one/) · [Facebook](https://www.facebook.com/canaone.ca) · [YouTube](https://www.youtube.com/@canaone_ca) |
> 
> > **Watch out for copies.** Never share your password, SMS codes or card details, even with someone who says they are Canada One support. Anyone can copy this repository, so check addresses and phone numbers on [canaone.ca](https://canaone.ca/en/o-proekte/) itself.
> 
> ## About this repository
> 
> It holds guides for people and nine small demo apps. The website's own source code is not here, and we don't take questions through GitHub: please email or call.
> 
> The guides were checked against the site on **December 23, 2026**. If a button on the site has a different name, trust the site.
> 
> You may copy, print and translate the text under the [CC BY 4.0 licence](LICENSE): credit Canada One and canaone.ca, link to the licence and say if you changed anything. The name, logo and pictures are not included, but you may share and print the whole PDF unchanged: [details](TRADEMARK_EN.md).
> 
> ## Mini apps
> 
> Run the command in a terminal in the app folder. [Download one app and test it offline](apps/README_EN.md).
> 
> | Screen | App and local launch command (Python 3) |
> | --- | --- |
> | [](apps/canada-traffic/docs/screenshots/en-390-now.png) | **[Traffic](apps/canada-traffic/)**Compare travel times by car and subway.`python3 -m http.server 18744 --bind localhost` |
> | [](apps/canada-classifieds/docs/screenshots/en-390-home.png) | **[Classifieds](apps/canada-classifieds/)**Filter listings by city and price.`python3 -m http.server 18774 --bind localhost` |
> | [](apps/canada-news/docs/screenshots/en-390-saved.png) | **[News](apps/canada-news/)**Save articles to read offline.`python3 -m http.server 18754 --bind localhost` |
> | [](apps/canada-events/docs/screenshots/en-390-detail.png) | **[Events](apps/canada-events/)**Pick an event and add it to your calendar.`python3 -m http.server 18784 --bind localhost` |
> | [](apps/canada-weather/docs/screenshots/en-390-week.png) | **[Weather](apps/canada-weather/)**Check the weekly forecast and plan what to wear.`python3 -m http.server 18734 --bind localhost` |
> | [](apps/canada-social/docs/screenshots/en-390-now.png) | **[Find support](apps/canada-social/)**Find a support program and print a document checklist.`python3 -m http.server 18764 --bind localhost` |
> | [](apps/canada-directory/docs/screenshots/en-390-favorites.png) | **[Business directory](apps/canada-directory/)**Find services in your language and save a contact.`python3 -m http.server 18794 --bind localhost` |
> | [](apps/canada-newcomer/docs/screenshots/en-390-progress.png) | **[New to Canada](apps/canada-newcomer/)**Choose your province and check off completed tasks.`python3 -m http.server 18804 --bind localhost` |
> | [](apps/canada-health/docs/screenshots/en-390-guide.png) | **[Health](apps/canada-health/)**Find where to get care and prepare for a phone call.`python3 -m http.server 1881

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/canaone-ca/canada-one) · [官方網站](https://canaone.ca/demo/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "canaone-ca--canada-one"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "JavaScript" AND file.name != "canaone-ca--canada-one" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "canaone-ca--canada-one"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/canaone-ca--canada-one");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "canaone-ca--canada-one" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "canaone-ca" AND file.name != "canaone-ca--canada-one"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/canaone-ca--canada-one");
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
> const me = dv.page("Repos/canaone-ca--canada-one");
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
> const me = dv.page("Repos/canaone-ca--canada-one");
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
> const me = dv.page("Repos/canaone-ca--canada-one");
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
> const me = dv.page("Repos/canaone-ca--canada-one");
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

> **2026-12-29** — 首次收錄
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

- [[2026-12-30|2026-12-30]] — 再次上榜，2.0k stars
- [[2026-12-29|2026-12-29]] — 首次收錄，2.0k stars
