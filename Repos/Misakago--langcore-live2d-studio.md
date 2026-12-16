---
repo: Misakago/langcore-live2d-studio
url: https://github.com/Misakago/langcore-live2d-studio
owner: Misakago
owner_type: User
language: TypeScript
license: AGPL-3.0
description: "Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking, 5-language desktop & mobile UI + Agent Skill)"
homepage: "https://langcore-live2d-studio.togetherconsider.workers.dev"
stars: 3499
stars_per_day: 583
forks: 393
open_issues: 69
created: 2026-12-09
pushed_at: 2026-12-15
first_seen: 2026-12-12
week: "2026-W50"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v1.1.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-12
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 5
next_review: "2026-12-19"
contributor_count: 5
engagement: "medium"
issue_close_rate: 69
repo_size_kb: 224346
readme_length: 9779
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-12"
star_history: "2026-12-12:2833,2026-12-13:3034,2026-12-14:3238,2026-12-15:3426,2026-12-16:3499"
tags:
  - github
  - "category/other"
  - "lang/typescript"
  - "topic/2d_animation"
  - "topic/agent_skills"
  - "topic/ai_agent"
  - "topic/anime"
  - "topic/arkit"
aliases:
  - "langcore-live2d-studio"
  - "Misakago/langcore-live2d-studio"
---

# langcore-live2d-studio

**2.8k** stars · **944** stars/天 · 建立 3 天前 · TypeScript · AGPL-3.0

```dataviewjs
const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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

`v1.1.0`

`2d-animation` `agent-skills` `ai-agent` `anime` `arkit` `avatar` `cloudflare-workers` `face-tracking` `gemini` `live2d` `mediapipe` `nano-banana-3` `physics` `react` `typescript` `vtuber` `webgl2` `zero-sdk`

> [!summary] 一句話摘要
> Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking, 5-language desktop & mobile UI + Agent Skill)

## 專案簡介

Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking, 5-language desktop & mobile UI + Agent Skill)

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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
| Forks | 323 |
| Open Issues | 40 |
| Issue 解決率 | 69% (88 closed) |
| 最後推送 | 2026-12-12 |
| 建立日期 | 2026-12-09 |
| 官方網站 | [Link](https://langcore-live2d-studio.togetherconsider.workers.dev) |
| Repo 大小 | 219.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/Misakago/langcore-live2d-studio) |
| Topics | `2d-animation` `agent-skills` `ai-agent` `anime` `arkit` `avatar` `cloudflare-workers` `face-tracking` |

> [!info]- 主要依賴
> `package.json` 中的核心套件：
> `@mediapipe/tasks-vision` `lucide-react` `mediabunny` `pinyin-pro` `react` `react-dom` `@tailwindcss/vite` `@types/node` `@types/react` `@types/react-dom` `@types/ws` `@vitejs/plugin-react` `pngjs` `tailwindcss` `typescript`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "TypeScript" : 74
>     "JavaScript" : 19
>     "CSS" : 3
>     "Python" : 2
>     "GLSL" : 2
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@Misakago](https://github.com/Misakago) | 152 |
> | [@cyxc1124](https://github.com/cyxc1124) | 31 |
> | [@2217173240](https://github.com/2217173240) | 23 |
> | [@BEIzzI-awa](https://github.com/BEIzzI-awa) | 18 |
> | [@r-earth-or](https://github.com/r-earth-or) | 9 |

**最新版本**：v1.1.0 — v1.1.0 — 2K Stars Milestone: Multi-Character Stage, 2.5D Holo Card, Agent MCP & Export to VTS (2026-12-11)

> [!info]- Release Notes
> ## 🎉 2,000+ Stars Community Milestone Release · v1.1.0
> 
> Thank you to everyone who starred, forked, built characters, and shipped PRs over the past 48 hours! **LangCore Live2D Studio** has crossed **2,000+ GitHub Stars** and **13 verified Community Workshop creations**.
> 
> 感谢所有在 48 小时内点赞、二创与贡献 PR 的社区伙伴！**LangCore Live2D Studio** 已突破 **2,000+ Stars**，创意工坊已收录 **13 个社区实机作品**。
> 
> ---
> 
> ### ✨ Highlights / 核心新特性
> 
> - **Multi-Character Stage (`Cast`) · 多人同台演出** (#92 by @BEIzzI-awa): Place up to 4 characters on stage with shared or individual control, front/back layering, mirroring, composite snapshots, and `cast=` share links.
> - **2.5D Holo Card & 3D Transparent Acrylic Brick Showcase · 2.5D 全息卡 & 3D 透明亚克力砖** (#95 by @monologue1555): Interactive collectible showcase + zero-CDN offline `.html` export and CLI (`npm run build:card`).
> - **Local-First Agent Driver & Zero-Dep MCP Server · AI Agent 中之人驱动与零依赖 MCP** (#79 by @2217173240, inspired by @Molinzzj): Drive any character in Studio, OBS, or Desktop Pet via local HTTP/WS or stdio JSON-RPC MCP (`npm run mcp:agent`).
> - **Export to VTube Studio (Zero-SDK Browser PSD/ZIP) · 一键导出 VTS 分层 PSD** (#78 by @BEIzzI-awa): Pure-TypeScript browser-side layered PSD, `expressions/*.exp3.json`, `parts.json`, and decoupled `langcore-vts-kit` bootstrapper.
> - **Privacy Mode by Default · 全场景默认隐私面捕** (#103 by @cyxc1124): Defaults to Mesh-Only Privacy Mode everywhere, auto-restores on stop/mode-switch, and prompts before exposing live camera video.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-12 ~ 2026-12-12）
> **活躍天數** 1 天 · **最新 commit** fix(characters): update Idunn (伊登) eye textures and rig (#237)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#235](https://github.com/Misakago/langcore-live2d-studio/issues/235) | [Feature]: Translate developer-facing Chinese text to Englis | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> 简体中文 ·
>   English ·
>   日本語 ·
>   한국어
> 
> 
> # 语核酱 Live2D Studio
> 
> 转头、眨眼、微笑，浏览器里的语核酱会跟着你动。她由一张设定图拆成 47 个图层。
> 
> **[▶ 打开工作台](https://langcore-live2d-studio.togetherconsider.workers.dev/)**　·　[选择角色](#角色胶囊)　·　[AI 娘合集](#ai-娘合集)　·　[快速开始](#快速开始)　·　[Discord](https://discord.gg/8xuhXXWG8)
> 
> **[点击加入 QQ 交流群 · 1137322972](https://qm.qq.com/q/y1q9qcWsQa)**　·　**[微信好友 · 支持 Live2D 和闪卡有偿定制](./docs/wechat-contact.jpg)**
> 
>   
>   
>   
> 
> 用微信扫码添加「绿蚁」。手机可点开好友码保存原图，再从微信「扫一扫」的相册中选取。
> 
> 
> ## 实机预览（桌面端 & 移动端）
> 
>   
>   
> 
> 桌面端点左上角头像选角色，试试眨眼，再按 **W** 查看线框。手机端点底部的「表情」，可以边切换口型边看效果。
> 
> 高清截图 · [桌面端工作台](./docs/studio-desktop.png)　/　[移动端工作台](./docs/studio-mobile.png)
> 
> 
> ### 语核酱 · 城市全息闪卡
> 
>   
>   ▶ 观看完整演示（12 秒 · MP4）
> 
> 桌宠模式 · 鼠标跟随
> 
>   
>   
> 
> 桌宠模式 · Windows 无边框透明浮窗，支持鼠标穿透和等比缩放 · 鼠标跟随 · 模拟指针输入
> 
> 
> ## 角色胶囊
> 
> 点击动图，在 Studio 中试玩对应角色。 [作者署名与素材来源](./public/characters/CREDITS.md) · [CC BY-NC-ND 4.0](./docs/ASSETS_LICENSE.md)
> 
>   
>   
>   
>   
>   
> 
>   
>   
>   
>   
>   
> 
> 角色投稿与宣传授权
> 
> **投稿到顶栏胶囊：** 通过[角色胶囊申请表](https://github.com/Misakago/langcore-live2d-studio/issues/new?template=05-capsule-slot.yml)提交完整人设、设定图和原作者授权声明，获维护者特批后再开 PR。 胶囊角色可署名用于非商业宣传。商业推广及其他商用须事先取得原作者书面授权。 [CC BY-NC-ND 4.0](./docs/ASSETS_LICENSE.md)
> 
> 
> ## AI 娘合集
> 
> 点击工作台顶部头像，切换到「AI 娘合集」，即可选择 17 套角色造型。选中角色后，可以在「表情」里试试眨眼、星芒惊喜和不同口型。要直接打开某套造型，在工作台地址后加上 `?char=ai-deepseek` 等角色参数。
> 
>   
>   
>   
>   
>   
>   
> 
> 合集使用社区作者创作的拟人立绘。各角色沿用原作者的授权，详见[署名与逐包许可](./public/characters/CREDITS.md#ai-娘合集--ai-girls-collection)。仓库包含 [17 张原图及离线还原完整图层的说明](./artwork/ai-girls/README.md)。
> 
> 
> ### 语核酱 · 角色设定图
> 
> 
> ## 快速开始
> 
> 第一次使用可以直接[打开在线工作室](https://langcore-live2d-studio.togetherconsider.workers.dev/)。舞台默认静音。点 **界面导览** 熟悉布局，稍后也可以从 **更多 → 界面导览** 重看。
> 
> 1. **选角色**。点左上角的角色头像切换，角色卡下方可查看原作者。手机在底栏打开表情、面捕、说话、参数、图层和物理面板，点同一项可收起。
> 2. **调画面**。电脑上拖动画面、滚轮缩放，手机用双指缩放和平移，切到 **手动** 后也能单指拖动。双击舞台或按 `0` 居中。按 `R` 重置参数，按 `Ctrl/⌘ + Z` 撤销。点顶部的 **命令菜单**，或按 `⌘K` / `Ctrl+K`，按分类浏览工具。在「全部」或「编辑」输入参数名或 ID，按回车直达滑杆。
> 3. **试面捕或说话**。首次开启相机或麦克风时按浏览器提示授权。隐私模式会遮住预览，停止采集请关闭相应设备。选用云端朗读前请核对接口地址，文本和密钥会发送给选定的服务。
> 4. **保存作品**。用 **快照** 保存 PNG，用 **更多 → 导出造型** 留下可再次导入的编辑数据。分享链接能还原角色、视角和内置卡片样式，本机上传的图片、音乐和配饰需另存。全息卡可以导出离线 HTML，SAR 闪卡可以[导出、发布与分享](./docs/SAR_CARD_PUBLISHING.md)。
> 5. **提意见或求助**。点顶部的 **框选提意见**，在模型上拖框、写下建议，复制图文或下载标注图。点旁边的 **QQ 群** 可扫码进群、打开邀请或复制群号 `1137322972`。标注由你手动分享，不会自动发到群里。
> 
> 
> ### 本地运行
> 
> ```bash
> npm install
> npm run dev
> ```
> 
> 构建 100% 离线自包含静态产物（`base: './'`，零外部 CDN 依赖）：
> 
> ```bash
> npm run build
> ```
> 
> 一键部署至 Cloudflare Workers Static Assets：
> 
> ```bash
> npm run deploy
> ```
> 
> 正式发版会走 GitHub Actions：发布 **Release** 即自动部署（`.github/workflows/deploy.yml`）。仓库 Secrets 需配置 `CLOUDFLARE_API_TOKEN`（Workers Scripts Edit）和 `CLOUDFLARE_ACCOUNT_ID`，然后 `gh release create`。也可在 **Actions → Deploy Cloudflare Workers → Run workflow** 手动跑。
> 
> 如需在本地显示大肥鱼，请在项目根目录的 `.env.local` 中设置 `VITE_SHOW_DAFEIYU=true`，再启动 Vite。
> 
> 
> ## 制作角色
> 
> 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> 
> [Agent Skill](./.agents/skills/nb3-live2d-studio/SKILL.md) · [FAQ](./docs/FAQ_REMAKE.md) · [WebGL2](./src/engine/webglRenderer.ts) · [Physics3](./src/engine/physics.ts)
> 
> 
> ### [四轮拆件与检查](./scripts/nb3-batch-split/README.md)
> 
> 1. 准备一张正面全身立绘。已有对齐的透明分层时，可跳过生成步骤。
> 2. 身体 → 脸与头发并行 → 眼睛。最多生成 21 个角色部件和 1 张背景，空部件会跳过。
> 3. 首轮补齐遮挡区，脸后发色与后颈暗部保持一致。先看 `rear_hair.png`，再看 `compare.jpg`，核对发根、肩颈和眼睫毛。左右眼以整对眼睛的中心分界，角色右眼 `_R` 在画面左侧。每次替换部件后重新检查转头效果。
> 
> **[全息卡](https://langcore-live2d-studio.togetherconsider.workers.dev/?card=1)** · 切换平面卡或立体砖，调整样式后导出离线 HTML。
> 
> **[SAR 闪卡](./docs/SAR_CARD_PUBLISHING.md)** · 在闪卡库选择卡面与特效，在「使用中」保存整卡。视频优先导出 MP4，支持 VP9 的浏览器可回退到 WebM。继续编辑或分享用 `.sarcard.json`。
> 
> 核心特性
> 
> - **Nano Banana 3 47 层精细拆件**：每眼 7 层果冻眼结构（眼白 Stencil 蒙版、虹膜、双层高光、星星眼、上下睫毛、双眼皮、微笑闭眼）、6 层 AIUEO + VBridger 口腔、无耳脸模 + 反视差双耳 + 高视差鼻尖、分层刘海/侧发/后发/呆毛、发光机械猫耳、独立双臂、百褶裙摆与垂坠飘带。
> - **零 SDK 自研 WebGL2 2.5D 引擎**（`src/engine/`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Neck → Head` 统一前向运动学（大幅转头零头颈错位），以及地道二次元渲染约定（**透眉、透眼、动态刘海额头投影**）。
> - **Physics3 耦合多段摆锤物理**（`src/engine/physics.ts`）：10 组耦合摆锤实时驱动刘海、三段侧发/后发、高弹呆毛、机械猫耳、2D 果冻眼高光晃动、外眼角睫毛微颤、百褶裙摆与机能飘带。
> - **纯本地隐私面捕**（`src/engine/faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（默认开启，隐藏摄像头画面，仅渲染暗色面部捕捉点云）。
> - **单图层独立放大预览**：点击任意拆件缩略图即可在灯箱中 `50%–500%` 缩放平移、切换亮暗透明棋盘格底色，并支持单层 PNG 下载。
> - **真·透明桌面浮窗（桌宠模式）**（本地开发可用）：在 `npm run dev` 启动后点击顶部工具栏「桌宠」按钮，即可将当前角色（含自行导入的 Live2D 角色）抠出为无边框透明置顶桌宠，支持透明区像素级穿透、`Ctrl + 左键` 快速切换穿透、120Hz 跟手拖拽与滚轮/角标等比缩放、右键与系统托盘菜单，以及全屏/遮挡不中断的独立面捕与口型同步。
> - **全端适配与 5 语言切换**：遵循 Material Design 3 + Apple HIG 毛玻璃设计规范，内置 **简体中文 / 繁體中文 / English / 日本語 / 한국어** 一键切换、明暗双主题、移动端多点触控捏合缩放与非阻塞半高抽屉。
> 
> 附带可复用 Agent Skill（`nb3-live2d-studio`）
> 
> 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：[`.agents/skills/nb3-live2d-studio/SKILL.md`](./.agents/skills/nb3-live2d-studio/SKILL.md)。任何支持 Skill 的 AI Coding Agent（如 Antigravity、Claude Code、Cursor 等）都可以直接读取它，将**任意一张角色设定图**端到端复现为商用级 Web Live2D Studio：
> 
> - **主流程入口**：[`.agents/skills/nb3-live2d-studio/SKILL.md`](./.agents/skills/nb3-live2d-studio/SKILL.md) — 6 阶段。用户喜欢结果之后，可以建议一段 [创意工坊](https://github.com/Misakago/langcore-live2d-studio/discussions/49) 回复。
> - **4 份模块化技术参考（按需渐进式加载）**：
>   - [`nb3-part-decomposition.md`](./.agents/skills/nb3-live2d-studio/references/nb3-part-decomposition.md) — 商用 47 层拆件 `zIndex` 规范、Nano Banana 3 提示词策略与 `pngjs` 像素对齐提取。
>   - [`webgl2-rig-physics-anime.md`](./.agents/skills/nb3-live2d-studio/references/webgl2-rig-physics-anime.md) — 零 SDK WebGL2 贝塞尔曲面变形、硬件 Stencil 蒙版、`Body → Neck → Head` 防头颈错位、防斜眼畸变与二次元透眉/透眼/刘海投影。
>   - [`studio-ui-tracking-mobile.md`](./.agents/skills/nb3-live2d-studio/references/studio-ui-tracking-mobile.md) — MD3 + Apple HIG 桌面/移动端双工作台、纯本地 MediaPipe ARKit 52 + One-Euro 滤波、隐私点云模式与多点触控交互。
>   - [`packaging-qa-cloudflare.md`](./.agents/skills/nb3-live2d-studio/references/packaging-qa-cloudflare.md) — 零外部 CDN 静态打包、Playwright WebGL 视觉验收、演示录屏与 Cloudflare Workers Static Assets 部署。
> 
> **复用方式**：将 `.agents/skills/nb3-live2d-studio/` 复制到你的项目 `.agents/skills/`（或全局 `~/.gemini/config/skills/`）目录，发给 Agent 一张人设图并让它按 `nb3-live2d-studio` 执行即可。
> 
> 
> ## 去中心化 GitHub 扩展包与插件体系（`?pkg=owner/repo`）
> 
> 无需提 PR、无需 Fork 重新部署，任何公开 GitHub 仓库都可以作为纯前端扩展源，通过一条链接一键分享 **全量 Live2D 角色、自定义配饰、声明式表情/动作/背景主题包，以及沙箱交互小插件**：
> 
> - **官方三合一模板仓库**：**[Misakago/langcore-live2d-package-template](https://github.com/Misakago/langcore-live2d-package-template)**（点击 **Use this template** 即可创建自己的仓库）
> - **线上直接体验**：https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Misakago/langcore-live2d-package-template
> 
> 官方模板仓库开箱内置完整 `langcore.json`（schema v1）示例：
> 1. **全量 Live2D 角色（`characters/`）**：47 层完整角色直接通过 jsDelivr / GitHub Raw 远程加载，支持切换为主角或加入多角色舞台。
> 2. **自定义配饰挂件（`assets/octocat-headband.png`）**：512×320 透明 RGBA 章鱼猫头饰，同时向后兼容 `?accessories=owner/repo` 链接与本地 PNG 试戴。
> 3. **声明式插件（`plugins/cyber-vibes/`）**：零代码扩展自定义表情、循环动作时间轴与舞台渐变背景主题（默认安全）。
> 4. **沙箱脚本小插件（`plugins/pomodoro-buddy/`）**：专注番茄钟互动挂件，运行在禁止 `allow-same-origin` 且注入严格 CSP（`default-src 'none'`）的隔离 `iframe` 中，需用户显式点击「信任并运行」授权后通过受控 `postMessage` RPC 驱动角色。
> 
> SAR 立体闪卡（卡面、镭射特效、整卡）也走同一套：在 `langcore.json` 的 `sarCards` 里列出 `.sarcard.json` 文件，再分享 `?pkg=owner/repo&sar=`。详见 [docs/SAR_CARD_PUBLISHING.md](docs/SAR_CARD_PUBLISHING.md)。
> 
> > **第三方内容免责声明**：第三方 GitHub 仓库的角色、配饰与插件均由各自作者托管与维护，本项目不对第三方仓库内容负责；沙箱脚本插件绝不随 URL 静默执行，必须经用户二次授权后运行。
> 
> 
> ## 创意工坊
> 
> 用本仓库做出的角色。作者、出处和致谢见 **[创意工坊](https://github.com/Misakago/langcore-live2d-studio/discussions/49)**。
> 
>   
>   
>   
>   
> 
>   
>   
>   
> 
>   
>   
>   
>   
> 
>   
>   
>   
> 
>   
>   
>   
>   
> 
>   
>   
>   
> 
> 作品与创作者 (21)
> 
>   唐奶蛙 · @YoloEster114
>   一张设定图 · @zhu12588768
>   本地 Qwen · @bei351009016
>   制作过程 · 叫她小仙女以冬
>   直出大肥鱼 · 银河系第三旋臂交通委
>   双子座 · Viderkiher1124
>   小太阳 2K · @Molinzzj
>   诗音 Sion · 刀鸽
>   星月魔女 · 梦凛Estrella
>   大肥鱼 WebGL2 · 奶茶味的香草
>   清原星罗 360° · @rascal8023
>   龙角修女（移动端） · @yukidaruma05329
>   手绘精修 OC · 一只星立
>   小草喵 · @cyxc1124
>   Zankou · @ChifungHui
>   吸血鬼小姐 Seria · 87 层 · YOUTH_TH
>   斩魔大圣 · 艾尔・阿吉芙 · Kamishiroアリス
>   艾比希斯 · 三形态切换 · 冥花Lotus
>   米基哈基米 · Gemini 网页版 · 狸猫戴礼帽
>   四角色精选包 · @liuzi226308-ai
>   绫濑沙季 · 48 层拆件记录 · @zhuiyingzi
> 
> 如何投稿
> 
> 请在[创意工坊 #49](https://github.com/Misakago/langcore-live2d-studio/discussions/49) 回复作品名、署名与原帖或项目链接。也可以在 [B 站](https://www.bilibili.com/video/BV1vgCez2Ekv/) 或 [X](https://x.com/misakagogogo/status/2130546112713179347) 评论区分享。封面请使用有权展示的图片。工坊展示与[角色胶

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官方網站](https://langcore-live2d-studio.togetherconsider.workers.dev)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "Misakago--langcore-live2d-studio"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "TypeScript" AND file.name != "Misakago--langcore-live2d-studio" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "Misakago--langcore-live2d-studio"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "Misakago--langcore-live2d-studio" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "Misakago" AND file.name != "Misakago--langcore-live2d-studio"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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
> const me = dv.page("Repos/Misakago--langcore-live2d-studio");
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

> **2026-12-12** — 首次收錄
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

- [[2026-12-16|2026-12-16]] — 再次上榜，3.5k stars
- [[2026-12-15|2026-12-15]] — 再次上榜，3.4k stars
- [[2026-12-14|2026-12-14]] — 再次上榜，3.2k stars
- [[2026-12-13|2026-12-13]] — 再次上榜，3.0k stars
- [[2026-12-12|2026-12-12]] — 首次收錄，2.8k stars
