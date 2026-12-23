---
repo: SirilLM/siri-llm
url: https://github.com/SirilLM/siri-llm
owner: SirilLM
owner_type: Organization
language: JavaScript
license: MIT
description: "Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型"
homepage: "https://github.com/SirilLM/siri-llm"
stars: 2646
stars_per_day: 441
forks: 310
open_issues: 28
created: 2026-12-16
pushed_at: 2026-12-20
first_seen: 2026-12-18
week: "2026-W51"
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
last_reviewed: 2026-12-18
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 6
next_review: "2026-12-26"
contributor_count: 5
engagement: "medium"
issue_close_rate: 15
repo_size_kb: 1166
readme_length: 3423
bus_factor: 2
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-18"
star_history: "2026-12-18:1732,2026-12-19:2100,2026-12-20:2297,2026-12-21:2422,2026-12-22:2554,2026-12-23:2646"
tags:
  - github
  - "category/other"
  - "lang/javascript"
  - org
aliases:
  - "siri-llm"
  - "SirilLM/siri-llm"
---

# siri-llm

**1.7k** stars · **1.7k** stars/天 · 建立 1 天前 · JavaScript · MIT

```dataviewjs
const me = dv.page("Repos/SirilLM--siri-llm");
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

`ORG`

> [!summary] 一句話摘要
> Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型

## 專案簡介

Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/SirilLM--siri-llm");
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
> const me = dv.page("Repos/SirilLM--siri-llm");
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
| Forks | 217 |
| Open Issues | 17 |
| Issue 解決率 | 15% (3 closed) |
| 最後推送 | 2026-12-18 |
| 建立日期 | 2026-12-16 |
| 官方網站 | [Link](https://github.com/SirilLM/siri-llm) |
| Repo 大小 | 1.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/SirilLM/siri-llm) |

> [!info]- 主要依賴
> `package.json` 中的核心套件：
> `@nsnanocat/util` `esbuild`

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@githubdulong](https://github.com/githubdulong) | 17 |
> | [@Yuu9191](https://github.com/Yuu9191) | 14 |
> | [@BlankShuvi](https://github.com/BlankShuvi) | 9 |
> | [@52Lxcloud](https://github.com/52Lxcloud) | 6 |
> | [@Gary4j](https://github.com/Gary4j) | 3 |

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-18 ~ 2026-12-18）
> **活躍天數** 1 天 · **最新 commit** docs(readme):致谢补充

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#31](https://github.com/SirilLM/siri-llm/issues/31) | iOS27.3 Loon Gemini API连接不上 deepseek正常 | 0 | 0 |
> | [#29](https://github.com/SirilLM/siri-llm/issues/29) | 端侧的图乐园消除功能会有异常退出的状况 | 0 | 0 |
> | [#24](https://github.com/SirilLM/siri-llm/issues/24) | Shadowrocket 最新版模块已启用，设置面板仍报「返回的内容看不懂」，脚本日志无记录 | 0 | 4 |
> | [#18](https://github.com/SirilLM/siri-llm/issues/18) | app打开且完全设置好，提示shadowrocket无法连接 | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> Siri 大模型
> 
>   
>   
>   
>   
>   
>   
> 
> 简体中文 · English
> 
> > 作者：baby。当前由 [SirilLM/siri-llm]() 仓库维护。
> 
> Surge、Loon、Quantumult X、Stash、Shadowrocket 通用：把 Siri 的通用问答和画图改成用你自己的大模型，不需要服务器。
> 
> 写作工具的「撰写」和视觉智能也一并接管，每一项都能单独开关，关掉的原样交给千问。
> 支持 Grok、Claude、GPT、Gemini、DeepSeek，以及 OpenAI 兼容和 Claude 格式的中转，还能添加自己的服务商。
> Grok、ChatGPT、Gemini、Claude、DeepSeek，以及 Responses、Claude 格式的中转可以打开联网搜索，回答附来源卡片。
> Gemini、ChatGPT 和 Grok 可以基于你发来的照片或刚画的图改图。
> 
> ## 打开方法
> 
> 装好并开启 MITM 后，打开 iOS 设置 → 千问 → 反馈与申诉，浏览器会直接打开设置面板。
> 模型、密钥、提示词和每一项开关都在里面改，Surge、Loon、Stash 也可以在模块 / 插件 / 覆写参数里填。
> 
> ## 安装
> 
> 先开启 MITM 并信任证书，再按你用的工具安装。
> 
> ### Surge/Egern 模块
> 
> https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.sgmodule
> 
> ### Loon 插件
> 
> https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.lpx
> 
> ### Quantumult X 远程重写
> 
> https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.quanx.conf
> 
> ### Stash 覆写
> 
> https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.stoverride
> 
> 覆写参数需要 Stash 5.0 及以上。
> 
> ### Shadowrocket 模块
> 
> https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.shadowrocket.sgmodule
> 
> 脚本用 WebView 引擎，需要 Shadowrocket 2.2.78 及以上。
> 
> Surge 和 Stash 的脚本默认一天更新一次，想马上用新版，在工具里手动更新。
> 
> 参数、画图、自定义服务商等见[使用说明](docs/USAGE.md)，自己构建见[开发说明](docs/DEVELOPMENT.md)。
> 
> > 真机验证过：Surge 和 Loon 的文字回答，视觉智能；续聊和 Gemini 画图的写法由 [@Rabbit-Spec](https://github.com/Rabbit-Spec) 在 iOS 和 Mac 上测试过；Quantumult X 的远程重写导入由 [@macdaox](https://github.com/macdaox) 在真机上测试过。
> > Shadowrocket 没有官方的模块文档，写法依据官方更新日志和 [@lijedi](https://github.com/lijedi) 在真机上跑通的配置；[@find-deer-by-dust](https://github.com/find-deer-by-dust) 在 2.2.93、iOS 27.3 上实测，Siri 对话、写作工具、视觉智能、设置页账号名、画图、自定义提示词都被接管，DeepSeek 的余额和联网搜索正常。
> > 其余的 Quantumult X 导入之后的运行，以及 Stash 没在真机上用过，依据抓包、官方文档和自动测试编写；设置面板换了新界面，还没有在真机上看过。
> 
> ## 免责声明
> 
> 本项目仅供学习交流使用，请在合法合规的前提下使用。
> 与千问及其关联公司无关，使用产生的任何后果由使用者自行承担。
> 
> ## License
> 
> [MIT license](LICENSE)
> 
> 脚本里打包了 [@nsnanocat/util](https://github.com/NSNanoCat/util)（Apache-2.0），见 [NOTICE](NOTICE)。
> 
> ## 致谢
> 
> 感谢所有贡献者：
> 
>                  
> 
> - [@imbbbbb](https://github.com/imbbbbb)：提供了情感支持和精神鼓励。
> - [@githubdulong](https://github.com/githubdulong)（MuTu）：SirilLM 组织的创建者。
> - [@Rabbit-Spec](https://github.com/Rabbit-Spec)：提交了续聊、Gemini 原生画图和断流重试的修复，重做了设置面板的界面，并在 iOS 和 Mac 上测试。
> - [@macdaox](https://github.com/macdaox)：提交了 Quantumult X 远程重写导入报错的修复（去掉配置文件的段头），并在真机上测试。
> - [@leozvc](https://github.com/leozvc)：提交了 Shadowrocket 的支持（专用模块、存储删除和平台识别）。
> - [@lijedi](https://github.com/lijedi)：提供了小火箭真机跑通文字问答的配置（WebView 引擎、读请求体），脚本引擎的写法参照了它。
> - [@shine1973](https://github.com/shine1973)：提交了 DeepSeek 联网搜索和来源引用卡片的实现。
> - [@flipped0119](https://github.com/flipped0119)：提交了中转的 Responses 格式、Responses 与 Claude 格式的联网搜索，以及 gpt-image 画图默认 JPEG，并在自己的中转上测试。
> - [@BlankShuvi](https://github.com/BlankShuvi)：提交了基于原图改图（Gemini、ChatGPT、Grok）、连续改图、视觉智能的联网搜索、联网与画图的自动切换和思考强度设置，并在 Gemini 上用真实接口测试。
> - [@yilee](https://github.com/yilee)：提交了填写完整对话接口地址时绘图路径的修复。
> - [@find-deer-by-dust](https://github.com/find-deer-by-dust)：在 Shadowrocket 2.2.93、iOS 27.3 的真机上测试了各项功能，并反馈了账号名刷新和更新模块后失效的问题。
> - [@TFOjojo](https://github.com/TFOjojo)：用 DeepSeek 的真实接口测出联网搜索和画图同发的限制，并提出了改进建议。
> - [@NSRingo](https://github.com/NSRingo)：让作者充满了动力。
> - [@52Lxcloud](https://github.com/52Lxcloud)：他比较帅。
> - [@xuhl945](https://github.com/xuhl945)：反馈了 macOS 上证书要信任到系统级的问题。
> - [@HankGrimm](https://github.com/HankGrimm)：补全了开发说明的目录。
> - [@XueCL-lionger](https://github.com/XueCL-lionger)：报告并修复了切换绘图模型后残留思考强度的问题。
> - [@Gary4j](https://github.com/Gary4j)：提交了中转改图和 Sub2API 异步绘图。
> 
> 由衷感谢点亮 Star 的朋友和所有粉丝，谢谢大家。

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/SirilLM/siri-llm) · [官方網站](https://github.com/SirilLM/siri-llm)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "SirilLM--siri-llm"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "JavaScript" AND file.name != "SirilLM--siri-llm" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "SirilLM--siri-llm"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/SirilLM--siri-llm");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "SirilLM--siri-llm" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "SirilLM" AND file.name != "SirilLM--siri-llm"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/SirilLM--siri-llm");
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
> const me = dv.page("Repos/SirilLM--siri-llm");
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
> const me = dv.page("Repos/SirilLM--siri-llm");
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
> const me = dv.page("Repos/SirilLM--siri-llm");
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
> const me = dv.page("Repos/SirilLM--siri-llm");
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

- [[2026-12-23|2026-12-23]] — 再次上榜，2.6k stars
- [[2026-12-22|2026-12-22]] — 再次上榜，2.6k stars
- [[2026-12-21|2026-12-21]] — 再次上榜，2.4k stars
- [[2026-12-20|2026-12-20]] — 再次上榜，2.3k stars
- [[2026-12-19|2026-12-19]] — 再次上榜，2.1k stars
- [[2026-12-18|2026-12-18]] — 首次收錄，1.7k stars
