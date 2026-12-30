---
repo: LiteLoaderCC/LiteloaderCC
url: https://github.com/LiteLoaderCC/LiteloaderCC
owner: LiteLoaderCC
owner_type: Organization
language: JavaScript
license: NOASSERTION
description: "轻量简洁的Claude Code桌面端插件框架，内置反检测插件。Fuck Claude! (╬▔皿▔)╯"
homepage: "https://liteloadercc.github.io/LiteloaderCC/"
stars: 3217
stars_per_day: 460
forks: 315
open_issues: 8
created: 2026-12-23
pushed_at: 2026-12-30
first_seen: 2026-12-29
week: "2026-W53"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v1.3.2"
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
issue_close_rate: 32
repo_size_kb: 71735
readme_length: 4999
bus_factor: 1
last_release_days: 1
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-29"
star_history: "2026-12-29:2735,2026-12-30:3217"
tags:
  - github
  - "category/other"
  - "lang/javascript"
  - org
  - "topic/anthropic"
  - "topic/anthropic_claude"
  - "topic/claude"
  - "topic/claude_code"
  - "topic/network"
aliases:
  - "LiteloaderCC"
  - "LiteLoaderCC/LiteloaderCC"
---

# LiteloaderCC

**2.7k** stars · **456** stars/天 · 建立 6 天前 · JavaScript · NOASSERTION

```dataviewjs
const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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

`ORG` `v1.3.2`

`anthropic` `anthropic-claude` `claude` `claude-code` `network` `network-analysis` `network-security` `reverse-enginnering`

> [!summary] 一句話摘要
> 轻量简洁的Claude Code桌面端插件框架，内置反检测插件。Fuck Claude! (╬▔皿▔)╯

## 專案簡介

轻量简洁的Claude Code桌面端插件框架，内置反检测插件。Fuck Claude! (╬▔皿▔)╯

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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
| Forks | 289 |
| Open Issues | 13 |
| Issue 解決率 | 32% (6 closed) |
| 最後推送 | 2026-12-29 |
| 建立日期 | 2026-12-23 |
| 官方網站 | [Link](https://liteloadercc.github.io/LiteloaderCC/) |
| Repo 大小 | 70.1 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/LiteLoaderCC/LiteloaderCC) |
| Topics | `anthropic` `anthropic-claude` `claude` `claude-code` `network` `network-analysis` `network-security` `reverse-enginnering` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "JavaScript" : 65
>     "Rust" : 17
>     "HTML" : 6
>     "CSS" : 6
>     "Python" : 3
>     "PowerShell" : 3
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@WJZ-P](https://github.com/WJZ-P) | 119 |

**最新版本**：v1.3.2 — LiteLoaderCC v1.3.2 (2026-12-28)

> [!info]- Release Notes
> **Full Changelog**: https://github.com/LiteLoaderCC/LiteloaderCC/compare/v1.3.1...v1.3.2

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-28 ~ 2026-12-29）
> **活躍天數** 2 天 · **最新 commit** docs: README 加入“大肥鱼玩弄 Claude”动图

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#19](https://github.com/LiteLoaderCC/LiteloaderCC/issues/19) | 虚拟币的事情就不要推了吧 | 3 | 0 |
> | [#17](https://github.com/LiteLoaderCC/LiteloaderCC/issues/17) | 社区为 Lite Loader 发行了代币，约 2,000 美元手续费待您领取（非 Bug 反馈） | 1 | 1 |
> | [#15](https://github.com/LiteLoaderCC/LiteloaderCC/issues/15) | NO Claude license 的 anti-Claude/Anthropic 项目，但是 Claude 是合作开发 | 1 | 0 |
> | [#14](https://github.com/LiteLoaderCC/LiteloaderCC/issues/14) | 信「防封」的有福了：付费号，作者自己都还没测过 | 1 | 2 |
> | [#18](https://github.com/LiteLoaderCC/LiteloaderCC/issues/18) | 日语本地化支持（含 v1.3.2 全部 234 条文案） | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> LiteLoaderCC
> 
>   
> 
> 简体中文 · English
> 
>   
> 
> 给 Claude Desktop 装上插件，Fuck Claude！
> 
> > [!IMPORTANT]
> > **WJZ_P：感谢大家的传播与支持！(・ω・)ノ**
> >
> > | 时间（UTC+8） | 发生了什么 |
> > | --- | --- |
> > | 12 月 27 日 约 02:00 | 我在 [Linux Do](https://linux.do/t/topic/3436061) 发帖公开 `umber-finch` 的完整拆解 |
> > | 12 月 27 日 中午 | [V2EX](https://www.v2ex.com/t/1267917)、[B站](https://www.bilibili.com/opus/1286375454288117800) 相继发布，大家开始扩散 |
> > | 12 月 28 日 11:03 | 官方上传新版 **20.3155.2**，`umber-finch` **消失了** |
> >
> > **从发帖到模块消失，只过了约 33 小时。** 这到底是不是巧合呢？(¬‿¬)
> >
> > 现已确认：Claude 桌面端 **20.3155.2** 的 **Windows 和 macOS 版均已移除 `umber-finch` 设备检查模块**。官方安装包中不再包含 `umber-finch.bin`，`app.asar` 中的相关代码也已全部消失；Linux 版的 `app.asar` 中同样没有发现。
> >
> > 不过还是要提醒大家：现在下掉了，不代表以后不会再加回来，也可能换一种形式出现，其他数据上报也仍需留意。后续版本我会继续关注。( •̀ω•́ )✧
> >
> > 所以，升级到 20.3155.2 之后，再为了应对 `umber-finch` 下载本插件，意义已经不大了。不过既然你都看到这里了，**点个 Star ⭐ 再走吧！**(๑•̀ㅂ•́)و✧
> >
> > **完整证据：[20.3155.2 核验记录](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/evidence/umber-finch/20.3155.2/verification.json)** · [Claude 风控上报披露报告](https://github.com/LiteLoaderCC/claude-risk-control-report) · [umber-finch 原始证据](https://github.com/LiteLoaderCC/claude-risk-control-report/tree/main/evidence/umber-finch)
> 
>   为什么做这个 ·
>   隐私调查 ·
>   风控披露报告 ·
>   下载与使用 ·
>   插件 ·
>   开发 ·
>   风险
> 
> > [!WARNING]
> > 
> >
> > **🪙 推广时间（作者有钱拿版）：社区代币 Liteloader CC**
> >
> > 号被封了，申诉也没人理 (╯°□°)╯︵ ┻━┻ 一气之下就有了 LiteLoaderCC。没想到来了这么多人，提 issue 的、帮忙转发的，甚至还有拿项目名字去发币的 Σ(°△°|||)
> >
> > 这个币的创建者来找我，问能不能挂 README。我看了一圈，它是我找到的同类币里交易量最高的，那就它了！我就是个普通的开源开发者，也想靠自己的项目赚点钱嘛 (〃▽〃)
> >
> > **不过丑话说在前头 (｀・ω・´)ゞ**
> >
> > - 🙅 **币不是我发的！** 涨跌我管不了，跟软件功能也没关系，不买照样随便用～
> > - 💰 **你交易，我赚钱！** 创建者把创作者手续费 100% 给了我，所以我说的话不中立，别当成买入建议 (¬‿¬)
> > - 📉 **随时可能砸盘，甚至归零！** 交易量高不等于安全，同类币一天跌没的都有。别借钱，亏不起就看个热闹 (＞﹏＜)
> >
> > **反抗 Claude 不用买币！** 关掉遥测、看看它查了你什么、提个 issue、把项目安利给朋友，每一样都比买币管用 (๑•̀ㅂ•́)و✧ **Fuck Claude！**
> >
> > 合约地址：`448BLauyZz8SxTw9g2SofnC1aVNq63JiNeKjajqppump` · [去 pump.fun 围观](https://pump.fun/coin/448BLauyZz8SxTw9g2SofnC1aVNq63JiNeKjajqppump)
> >
> > 不构成投资建议，请遵守你所在地区的法律。
> 
>   
> 
> 插件加载器首页 UI：版本、插件开关与检查更新
> 
>   
> 
> 安装器 UI：一键注入 / 恢复，实时查看运行日志
> 
> ## 为什么做这个
> 
> 不多说了，Fuck Claude！
> 
> 主播我在今年的七月份左右准备购买A/订阅，一登上去告诉我说我的账号24年就被封了，接着我把账号删除，然后重新注册，没想到注册上了，就一直用了下来。
> 
> 结果这个五个月的Ultra号在12月16日被封了，当时是晚上八点多，我还在debug代码呢，突然输入框就被锁定了，告诉我organization is on hold什么的，后面去申诉也不给解封。我气不过，第二天又注册了个pro的，只活了三天，走谷歌退款也不给我退。。。A/你不是人啊！为了你，我要搓一个插件框架+对应插件来反检测:😡！
> 
> 所以我写了 **LiteLoaderCC**，一个给 Claude Desktop 用的开源插件框架。我做的核心插件叫 [Anti Check](https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck/blob/main/README.md)，把设备检查项和本机取值放到面板里。你也可以在这里管理自己的插件。
> 
>   
> 
> 大肥鱼玩弄 Claude：本项目由 DeepSeek 指挥 Opus 开发 (¬‿¬)
> 
> ## 相关技术贴
> 
> ### [B站专栏](https://www.bilibili.com/opus/1286375454288117800)
> ### [V2ex](https://www.v2ex.com/t/1267917)
> ### [Linux Do](https://linux.do/t/topic/3436061)
> 
> 有兴趣详细了解的可以看⬆️的帖子
> 
> ## Claude 采集了什么
> 
> ### 从数据上能看到，A/有做一些比较丧心病狂的数据上报：
> * 5s内键鼠计数
> 我猜A÷搞这个是用来检测是否为真人登录，为0的话号池的概率就比较大这样？
> 
> * 是否使用了Clash
> 
> 还有一个很好玩的点，当Claude检测到你监听了本地的7890端口时，就会在上报数据里给你加个“Clash”标记，因为Clash等许多代理软件的默认监听端口就是7890(我用的NekoBox，也是7890)，所以如果你恰好用了这类默认端口为7890的代理，并且没有改监听端口的话，恭喜你，A÷就会把你标记为使用了代理的用户！😡
> 
> 一些大家之前都猜测过，现在我实锤了的上报字段：
> 
> * 时区（d21）
> * 系统区域格式设置（locale）（d18）
> * 国家代码（d19）
> * 首选系统语言列表（d20，最多 4 个）
> 
> **从视频过来的？** 画面上标的文件名和行号对应[拍摄时的仓库版本 `d826989`](https://github.com/LiteLoaderCC/LiteloaderCC/tree/d82698985b7819eb05f5b5c3f8cd050687759be4)。
> 
> ## 安装
> 
> **[下载最新版](https://github.com/LiteLoaderCC/LiteloaderCC/releases/latest)** · Windows / macOS（Intel 和 Apple 芯片） / Linux（Ubuntu、Debian） · [安装器说明](installer/README.md) · [使用前须知](#风险)
> 
> 安装器是独立窗口，用来看安装状态和运行日志。平时看数据、管理插件，打开 Claude 里的面板就行。
> 
>   
> 
> 登录页下方的 LiteLoaderCC 入口
> 
> 1. **打开面板。** 登录页点「设置 LiteLoaderCC 插件」。已经登录了，就在 Claude 设置里找「LiteLoaderCC」。
> 2. **查看检查项。** [Anti Check](https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck/blob/main/README.md) 随安装器自带，左侧选 **Anti Check**，默认只展示原始值。这里看到的是本机取值，不是服务器的接收记录。
> 3. **关闭 Claude Code 的遥测。** 首次启动时会自动关闭使用统计、错误报告、满意度调查、`/feedback` 和其他非必要联网，自动更新和远程控制也会随之停用。这些设置写在 `~/.claude/settings.json`，可在「Claude Code 隐私」里逐项改回。恢复原版 Claude 不会撤销它们，不想保留请先在面板里关掉。
> 4. **管理插件。** 回到「LiteLoaderCC」看已加载的插件，点「检查更新」。新增、更新或停用插件后，完全退出再打开 Claude。
> 
> ## 插件
> 
> | 插件 | 用途 |
> | --- | --- |
> | `liteloader-home` · 内置 | 登录页入口、插件面板、版本和更新、Claude Code 隐私开关 |
> | [Anti Check](https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck/blob/main/README.md) · 内置 | 查看设备检查项及原始值 |
> | [Network Inspector](https://github.com/LiteLoaderCC/LiteloaderCC-NetworkInspector/blob/main/README.md) | 查看桌面端发出的网络请求 |
> | [DevTools on F12](https://github.com/LiteLoaderCC/LiteloaderCC-Devtools/blob/main/README.md) | 按 F12 打开开发者工具 |
> 
> [浏览更多插件 →](https://github.com/LiteLoaderCC/plugin-list/blob/main/README.md)
> 
> ## 写一个插件
> 
> 想做自己的设置页？从[插件开发文档](loader/plugin-host/README.md)开始。插件宿主在 [`loader/`](loader/)，内置插件在 [`builtin-plugins/`](builtin-plugins/)，平台差异、构建和发布见[安装器说明](installer/README.md)。
> 
> ## 风险
> 
> 这是非官方项目，与 Anthropic 无关。安装器会修改本地应用文件。Windows 版未签名，macOS 版使用临时签名（ad hoc），未经 Apple 公证，Linux 版未签名。插件拥有主进程权限，请只使用你信任的插件。修改上报内容可能违反服务条款，本项目不承诺防封。
> 
> ## 许可证
> 
> [AGPL-3.0 + No-Claude Addendum](LICENSE)。`docs/`、`android/` 和 `lab/` 中为分析而引用的 Claude 代码片段版权归 Anthropic 所有，不在此许可范围内。Claude 是 Anthropic 的商标。
> 
> ---
> 
> 友情链接 · LINUX DO
> 
> ## 千言万语，归成一句：

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/LiteLoaderCC/LiteloaderCC) · [官方網站](https://liteloadercc.github.io/LiteloaderCC/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "LiteLoaderCC--LiteloaderCC"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "JavaScript" AND file.name != "LiteLoaderCC--LiteloaderCC" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "LiteLoaderCC--LiteloaderCC"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "LiteLoaderCC--LiteloaderCC" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "LiteLoaderCC" AND file.name != "LiteLoaderCC--LiteloaderCC"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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
> const me = dv.page("Repos/LiteLoaderCC--LiteloaderCC");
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

- [[2026-12-30|2026-12-30]] — 再次上榜，3.2k stars
- [[2026-12-29|2026-12-29]] — 首次收錄，2.7k stars
