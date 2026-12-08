---
repo: paipiange/uncensored-nsfw-ai-zh
url: https://github.com/paipiange/uncensored-nsfw-ai-zh
owner: paipiange
owner_type: User
language: HTML
license: MIT
description: "无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+）"
homepage: "https://paipiange.github.io/uncensored-nsfw-ai-zh/"
stars: 1395
stars_per_day: 233
forks: 289
open_issues: 1
created: 2026-12-01
pushed_at: 2026-12-06
first_seen: 2026-12-04
week: "2026-W49"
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
last_reviewed: 2026-12-04
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 5
next_review: "2026-12-11"
contributor_count: 0
engagement: "medium"
issue_close_rate: -1
repo_size_kb: 2564
readme_length: 4748
bus_factor: 0
last_release_days: -1
release_cadence: "never"
verdict: ""
ring_history: "assess@2026-12-04"
star_history: "2026-12-04:1103,2026-12-05:1236,2026-12-06:1272,2026-12-07:1318,2026-12-08:1395"
tags:
  - github
  - "category/other"
  - "lang/html"
aliases:
  - "uncensored-nsfw-ai-zh"
  - "paipiange/uncensored-nsfw-ai-zh"
---

# uncensored-nsfw-ai-zh

**1.1k** stars · **552** stars/天 · 建立 2 天前 · HTML · MIT

```dataviewjs
const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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
> 无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+）

## 專案簡介

无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+）

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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
| Forks | 230 |
| Open Issues | 0 |
| 最後推送 | 2026-12-02 |
| 建立日期 | 2026-12-01 |
| 官方網站 | [Link](https://paipiange.github.io/uncensored-nsfw-ai-zh/) |
| Repo 大小 | 2.5 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/paipiange/uncensored-nsfw-ai-zh) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "HTML" : 92
>     "JavaScript" : 8
> ```

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-01 ~ 2026-12-02）
> **活躍天數** 2 天 · **最新 commit** fix: 替换为标准 GA4 gtag.js 统计代码 (G-N3EFBMCX65)

## README 摘錄

> [!info]- 展開查看原文 README
> # 无审查 NSFW AI 工具导航（八语完整开源版）
> 
> [](https://linux.do/)
> [](https://paipiange.github.io/uncensored-nsfw-ai-zh/)
> [](#多语言直达)
> [](#8-款精选开源模型显存速查)
> [](./LICENSE)
> 
> > **18+ 提示与底线说明**：本项目面向成年开发者与 AI 创作者，收录 **54 款**无审查 AI 图像、视频与大语言模型工具，以及 **8 款**主流开源模型的本地部署参数与示例教程。**不收录**任何涉及未成年人、未经同意的真实人物换脸/深度伪造（Deepfake）、脱衣（Undress / Nudify）应用及盗版内容。
> 
> - **在线体验（GitHub Pages）**：https://paipiange.github.io/uncensored-nsfw-ai-zh/
> - **开源仓库**：https://github.com/paipiange/uncensored-nsfw-ai-zh（**全部代码、语言包与静态资源 100% 完整开源，无任何未开源后端或付费限制**）
> - **特别致谢社区**：感谢 **[LINUX DO](https://linux.do/)** 社区与各位佬友的支持与反馈，本项目遵循社区开源精神完整开放，欢迎 Fork、魔改与二开。
> - **英文原站致谢**：原始内容清单与原始视觉设计来自 [@alannnfx](https://x.com/alannnfx) 的 [uncensored-nsfw-ai.pages.dev](https://uncensored-nsfw-ai.pages.dev/)，本项目在其基础上完成了离线镜像化与八语工程改造。
> 
> ---
> 
> ## 相比原站做了哪些二次增强
> 
> | 对比维度 | 英文原站 | 本开源版 |
> | :--- | :--- | :--- |
> | **多语言支持** | 仅英文单页 | **8 国语言实时无缝切换**（中/英/西/日/韩/法/越/阿），含**阿拉伯语完整 RTL 布局** |
> | **搜索检索** | 仅英文关键词 | **本土语言 + 英文双语混合检索**（切到任意语言都能用本地词或英文原名搜） |
> | **静态资源** | 仅在线站点 | **60 个媒体文件全量离线镜像**（56 WebP + 1 PNG + 3 MP4，总计仅 `2.29 MB`） |
> | **开源与自部署** | 无公开仓库 | **零依赖纯静态完整开源**，无需打包构建，Fork 后 30 秒即可上线 GitHub / Cloudflare Pages |
> | **中文与多语细节** | 无 | 年龄弹窗按语言自动重排年月日/日月年；提示词代码块保留英文原词方便直接复制进 ComfyUI / Forge |
> 
> ---
> 
> ## 核心数据一览
> 
> - **54 款工具全收录**：`32` 款可在本地 PC 离线运行 · `36` 款完全免费 · `26` 款支持视频生成
> - **8 款主流模型保姆级教程**：覆盖 SDXL、Pony、Illustrious、Chroma、Wan 2.2，附显存门槛、采样器/CFG 参数和一键复制 Prompt
> - **12 张快速上手卡片**：8 款免安装在线平台 3 步指引 + 4 款本地一键/进阶方案
> 
> ### 多语言直达（支持 `?lang=` 参数与自动记忆）
> 
> | 中文（默认） | English | Español | 日本語 | 한국어 | Français | Tiếng Việt | العربية (RTL) |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | [打开](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=zh) | [Open](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=en) | [Abrir](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=es) | [開く](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=ja) | [열기](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=ko) | [Ouvrir](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=fr) | [Mở](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=vi) | [فتح](https://paipiange.github.io/uncensored-nsfw-ai-zh/?lang=ar) |
> 
> ---
> 
> ## 8 款精选开源模型显存速查
> 
> | # | 模型 | 类型 | 建议显存（VRAM） | 推荐前端 | 核心特点 |
> | :---: | :--- | :--- | :--- | :--- | :--- |
> | 01 | **Lustify SDXL** | 图像 · 写实 | 6–8 GB（v10 需 8–24 GB） | Forge Neo / ComfyUI | 写实人像与光影自然，提示词门槛低 |
> | 02 | **Juggernaut XL Ragnarok** | 图像 · 写实 | 6–8 GB | Forge Neo / ComfyUI | 经典 SDXL 写实底模，电影氛围感强 |
> | 03 | **RealVisXL V5** | 图像 · 写实 | 6–8 GB | Forge Neo / ComfyUI | 人脸肤质干净，提供 Lightning 极速版 |
> | 04 | **Pony Realism** | 图像 · 写实 Pony | 8 GB | Forge Neo / ComfyUI | 兼容全套 Pony 标签与海量 LoRA |
> | 05 | **CyberRealistic Pony** | 图像 · 写实 Pony | 8 GB | Forge Neo / ComfyUI | 五官细腻，可省略 score 评分标签 |
> | 06 | **CyberRealistic CyberIllustrious** | 图像 · 写实 Illustrious | 8 GB | Forge Neo / ComfyUI | Illustrious 标签控制 + 相机实拍质感 |
> | 07 | **UnCanny Chroma** | 图像 · 写实 Chroma | 8 GB (GGUF) / 12 GB (fp8) / 24 GB | ComfyUI | 无审查 Chroma1 HD 微调，自然语言直出 |
> | 08 | **Smooth Mix Wan 2.2** | 视频 · Wan 2.2 | 8–12 GB (GGUF) / 16 GB+ (fp16) | ComfyUI | 内置 Lightx2v 加速 LoRA，4–6 步出视频 |
> 
> ---
> 
> ## 本地运行与一键自部署
> 
> ### 本地预览
> 由于首页维纳斯点阵画布（`media/venus-dots.png`）使用 `` 读取像素，且多语言包通过 `fetch()` 按需加载，请通过本地 HTTP 服务打开（不要直接双击 `file://`）：
> 
> ```bash
> git clone https://github.com/paipiange/uncensored-nsfw-ai-zh.git
> cd uncensored-nsfw-ai-zh
> python -m http.server 18080
> ```
> 
> 浏览器访问 `http://127.0.0.1:18080/` 即可。
> 
> ### 一键自建（零构建）
> - **GitHub Pages**：Fork 本仓库 → 进入 `Settings` → `Pages` → Source 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)` 保存即可上线。
> - **Cloudflare Pages**：直接关联 Fork 后的仓库，构建命令留空、输出目录填 `.` 即可部署。
> 
> ---
> 
> ## 参与贡献（欢迎提 PR / Issue）
> 
> - **新增语言**：复制 `locales/en.json` 为 `locales/.json` 完成翻译，在 `i18n.js` 的 `SUPPORTED` / `HTML_LANG` 及 `index.html` 的两处 `.lang-sel` 下拉框中登记即可。
> - **补充工具或反馈失效链接**：直接提 Issue 或 PR，欢迎各位佬友一起维护。
> 
> ## 目录结构
> 
> ```text
> .
> ├── index.html          # 单页静态站点（默认简体中文，内联 CSS 与核心逻辑）
> ├── i18n.js             # 八语实时切换、双语搜索与 RTL 引擎
> ├── locales/            # 八语完整翻译包（zh / en / es / ja / ko / fr / vi / ar）
> ├── media/              # 60 个本地化静态图像与示例视频（总计 2.29 MB）
> ├── .nojekyll           # 禁用 GitHub Pages 的 Jekyll 构建
> ├── LICENSE             # MIT 开源协议
> └── README.md
> ```
> 
> ## 作者其他开源项目
> 
> - **[paipiange/nvzhuang](https://github.com/paipiange/nvzhuang)** — AI 服装参考图集与虚拟试穿项目（支持多模型 API 与本地 ComfyUI，MIT 开源）
> 
> ## 协议与版权致谢
> 
> - 本项目的代码改造、八语切换引擎（`i18n.js`）与多语言翻译包（`locales/*.json`）基于 **[MIT License](./LICENSE)** 开源。
> - 原始工具清单与初始页面设计归属原作者 [@alannnfx](https://x.com/alannnfx)（[uncensored-nsfw-ai.pages.dev](https://uncensored-nsfw-ai.pages.dev/)）。
> - 页面展示图片与视频均为各开源/在线项目的官方示例图、OG 预览图或应用截图，本项目与所列工具无商业关联。
> - 主视觉素材：米洛的维纳斯（卢浮宫，公有领域照片）；波浪背景图：Christian Ferrer，CC BY-SA 4.0，Wikimedia Commons。
> - 特别致谢 **[LINUX DO](https://linux.do/)** 社区。
> 
> ## Star History

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/paipiange/uncensored-nsfw-ai-zh) · [官方網站](https://paipiange.github.io/uncensored-nsfw-ai-zh/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "paipiange--uncensored-nsfw-ai-zh"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "HTML" AND file.name != "paipiange--uncensored-nsfw-ai-zh" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "paipiange--uncensored-nsfw-ai-zh"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "paipiange--uncensored-nsfw-ai-zh" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "paipiange" AND file.name != "paipiange--uncensored-nsfw-ai-zh"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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
> const me = dv.page("Repos/paipiange--uncensored-nsfw-ai-zh");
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

- [[2026-12-08|2026-12-08]] — 再次上榜，1.4k stars
- [[2026-12-07|2026-12-07]] — 再次上榜，1.3k stars
- [[2026-12-06|2026-12-06]] — 再次上榜，1.3k stars
- [[2026-12-05|2026-12-05]] — 再次上榜，1.2k stars
- [[2026-12-04|2026-12-04]] — 首次收錄，1.1k stars
