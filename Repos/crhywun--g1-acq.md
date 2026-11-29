---
repo: crhywun/g1-acq
url: https://github.com/crhywun/g1-acq
owner: crhywun
owner_type: User
language: JavaScript
license: N/A
description: ""
homepage: ""
stars: 1875
stars_per_day: 313
forks: 430
open_issues: 10
created: 2026-11-22
pushed_at: 2026-11-26
first_seen: 2026-11-29
week: "2026-W49"
month: "2026-11"
category: "Other"
subcategory: ""
release_tag: "v7.13.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-11-29
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-02"
contributor_count: 3
engagement: "medium"
issue_close_rate: 0
repo_size_kb: 2009
readme_length: 9571
bus_factor: 1
last_release_days: 2
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-11-29"
star_history: "2026-11-29:1875"
tags:
  - github
  - "category/other"
  - "lang/javascript"
aliases:
  - "g1-acq"
  - "crhywun/g1-acq"
---

# g1-acq

**1.9k** stars · **313** stars/天 · 建立 6 天前 · JavaScript · 未標註授權

```dataviewjs
const me = dv.page("Repos/crhywun--g1-acq");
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

`v7.13.0`

> [!summary] 一句話摘要
> No description

## 專案簡介

No description available.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/crhywun--g1-acq");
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
> const me = dv.page("Repos/crhywun--g1-acq");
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
| Forks | 430 |
| Open Issues | 10 |
| Issue 解決率 | 0% (0 closed) |
| 最後推送 | 2026-11-26 |
| 建立日期 | 2026-11-22 |
| Repo 大小 | 2.0 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/crhywun/g1-acq) |

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@crhywun](https://github.com/crhywun) | 30 |
> | [@duwqijlk](https://github.com/duwqijlk) | 1 |
> | [@cehomecambodia-lang](https://github.com/cehomecambodia-lang) | 1 |

**最新版本**：v7.13.0 — v7.13.0 · Pro月付源修正与命中诊断 (2026-11-27)

> [!info]- Release Notes
> ## 收窄1元Pro来源，逐模板核对实际命中
> 
> v7.13.0 修正 v7.12.0 将整个 `g1.ios.2tb.` 前缀作为1元Pro来源的问题：旧前缀覆盖了非已证Pro的2TB编号，同时漏掉了实际下发的 AI 月付候选。本版使用两条明确的月付编号，并在每张模板卡片显示本模板与每个源的最近响应命中次数。
> 
> 这次更新验证 HTTP 商品编号改写与配置行为；购买面板、StoreKit 产品查询和购买结果仍由手机端确认。
> 
> ### 固定安装地址
> 
> ```text
> https://cdn.jsdelivr.net/gh/crhywun/g1-acq@v7.13.0/g1-acq-ultra-discount.sgmodule
> ```
> 
> 1. 关闭旧 G1 改写模块，导入上述地址，只启用新版 **G1 ACQ SKU 管理**，重新连接 Shadowrocket。
> 2. 在 Safari 打开 [SKU管理页](https://one.google.com/g1-sku-report)，核对 **v7.13.0**，在 **1 元 Pro · 月付源核对** 卡片点击 **应用模板**。
> 3. 重新进入 Google App 的月付方案页，再刷新管理页，查看两个源各自的命中次数。
> 4. 核对最近执行版本 `g1-acq-v7.13-mappings`、配置修订、实际 `matchedFrom.id` 与 `to`；其他套餐指向同一目标的记录，不计作本模板命中。
> 
> 安装升级保留现有配置，点击应用才保存本版规则；原始采集与历史执行记录继续保留。
> 
> ### 两条月付精确映射
> 
> | 原始编号 | 目标 | 证据范围 |
> |---|---|---|
> | `g1.ios.2tb.ai.m` | `com.google.gemini.2tb.ai.m.3month_ip_99p` | 旧 Pro 月付编号有公开固定源码标签支持 |
> | `g1.ios.ai.2tb.m.ip_3mo_75p.acq` | `com.google.gemini.2tb.ai.m.3month_ip_99p` | 实际下发的 AI 月付候选，套餐身份仍待实机核对 |
> 
> 1元模板没有加入年度、helium、普通2TB、20TB或30TB来源。默认规则和其他手动规则按原策略执行；土区20TB、30TB模板保持原值。
> 
> 应用时仅停用两类指向同一Gemini目标的旧规则：`prefix g1.ios.2tb.` 与 `exact g1.ios.20tb.m.v2`，保留它们的ID、顺序与目标；两条月付exact合并启用。其他目标和来源保留，容量超限、配置冲突时不保存部分结果。
> 

## 開發動態

> [!abstract] 最近 10 次 commit（2026-11-25 ~ 2026-11-26）
> **活躍天數** 2 天 · **最新 commit** fix: narrow Pro preset sources and report per-preset hits

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#12](https://github.com/crhywun/g1-acq/issues/12) | 这是我见过最烂的github readme，没有之一 | 2 | 0 |
> | [#11](https://github.com/crhywun/g1-acq/issues/11) | 这个可以模拟吗？已经点过取消了 | 0 | 1 |
> | [#10](https://github.com/crhywun/g1-acq/issues/10) | 没有 iOS 能做到吗？ | 0 | 0 |
> | [#7](https://github.com/crhywun/g1-acq/issues/7) | 使用 V7.9 订阅时显示交易未完成，没有唤起支付 | 0 | 3 |

## README 摘錄

> [!info]- 展開查看原文 README
> # g1-acq
> 
> [](https://t.me/muihbb)
> 
> > 💬 **AI羊毛交流群**:https://t.me/muihbb —— 交流 AI 优惠、订阅羊毛
> 
> Google One（iOS）订阅入口的商品 ID 改写与采集工具，适用于 **Shadowrocket / 小火箭**。
> 
> **v7.13.0 主模块为 G1 ACQ SKU 管理，共五套预制模板；「1 元 Pro · 月付源核对」改用两条月付 `exact`：旧 Pro 月付 `g1.ios.2tb.ai.m` 与已采集的 AI 月付候选 `g1.ios.ai.2tb.m.ip_3mo_75p.acq`，目标均为裸 ID `com.google.gemini.2tb.ai.m.3month_ip_99p`。** 新候选尚缺官方 iOS 同字段商品绑定和实机身份记录，套餐归属待核对；“1 元”为模板名称，金额、周期和可售状态以本次购买面板为准，不保证该价格。安装升级保留现有配置，**还需打开[本地报告页](https://one.google.com/g1-sku-report)，在所需模板卡片点击「应用模板」**。同次保存仅停用仍启用的旧 `prefix` `g1.ios.2tb.` → 同一 Gemini 目标与旧 `exact` `g1.ios.20tb.m.v2` → 同一 Gemini 目标，保留其他目标、规则 ID、顺序和历史；Pro 与土区 20TB / 30TB 可同时使用。**下一次 `/ai?` 响应才使用新规则；重新进入实际提供的 Pro / AI 月付方案后，核对卡片的本模板及每个源命中数**。这些数值只记录 HTTP 字符串改写，不证明购买调用或 App Store 面板已出现。页面继续支持手动编辑、启停、恢复默认、采集源预填和 SKU 候选输入。
> 
> 默认模式 `discount75` 保留 20TB / 30TB 三个月 75p 和原始 iOS 2TB → `g1.2tb.ai.12months_ip_90p`；应用模板或保存手动规则后为 `custom`，即使模板目标恰好与默认相同。**75p = 75% off、实付 25%、2.5折**。当前改写运行版本为 `g1-acq-v7.13-mappings`，保留原始 SKU 采集、最近 10 次响应、重复诊断与 JSON 导出，无需另装扫描器；完整步骤见 [SKU 管理、Pro 12个月优惠测试与采集](docs/pro-annual-test.md)。
> 
> 采集只读取手机实际收到的匹配响应，**不会主动查询全量 SKU**；旧 ID 再次出现时累加次数。字符串改写与 App Store 商品返回分别记录，商品名称、周期、初次与续费金额按收银台实际显示核对，权益按 Google One 账户实际状态记录。
> 
> 
> ## 主模块安装地址
> 
> **G1 ACQ SKU 管理 — 五套预制模板与本地手动映射，保留默认 75p 与 2TB 目标**
> 
> ```text
> https://cdn.jsdelivr.net/gh/crhywun/g1-acq@v7.13.0/g1-acq-ultra-discount.sgmodule
> ```
> 
> | 项目 | 当前主入口 |
> |---|---|
> | 当前配置 `configuredMode` | 默认 `discount75`；应用模板或保存手动规则后 `custom` |
> | 响应脚本 | [g1-acq-discount.js](g1-acq-discount.js)，与 [g1-acq.js](g1-acq.js) 实现相同 |
> | 响应运行版本 | `g1-acq-v7.13-mappings` |
> | 报告脚本 | [g1-sku-report-discount.js](g1-sku-report-discount.js)，与 [g1-sku-report.js](g1-sku-report.js) 实现相同 |
> | 报告版本 | `v7.13.0` |
> | 默认 2TB 目标 | `g1.2tb.ai.12months_ip_90p`，无 `.acq` |
> | 本地数据 | 沿用 v7.9 的三个 schema 1 键；模板结果仍保存在 `g1.sku.mappings.v1`，无数据迁移 |
> 
> 首次安装时在小火箭模块管理中添加上方地址并启用。升级顺序为：**关闭旧模块 → 安装新地址 → 只开启 G1 ACQ SKU 管理一个改写入口 → 重新连接小火箭 → 打开报告并应用所需模板 → 重新进入对应方案页 → 核对最近执行**。使用「1 元 Pro · 月付源核对」时进入实际提供的 **Pro / AI 月付方案页**，按完整源核对，20TB / 30TB 入口仅供各自模板使用。曾安装 **G1 ACQ Ultra 75p**、**G1 ACQ**、**G1 ACQ Ultra 一折**、**G1 ACQ Ultra 试用**、独立 **G1 SKU Scan**、**G1 Pro Annual Test** 或其它改写副本时，停用旧副本，避免重复计数或改写。
> 
> 安装入口与四个模块的 **8 个内部 `script-path`** 固定引用 `@v7.13.0`，无需单独添加脚本。**旧固定链接需换成新地址，不会自动更新；安装也不会自动应用模板。** 当前树保留四个模块，试用模块仍缺席；历史 `v7.12.0` / `v7.11.0` / `v7.10.0` / `v7.9.0` / `v7.8.0` / `v7.7.0` / `v7.6.0` / `v7.5.0` / `v7.4.0` / `v7.3.0` / `v7.2.0` / `v7.1.0` / `v7.0.0` 与 `pro-annual-test-v1` / `pro-annual-test-v2` 标签保持原样，旧试用链接仍指向原内容。
> 
> 升级沿用 `g1.sku.scan.v1`、`g1.pro.annual.test.v1`、`g1.sku.mappings.v1`，三个键的 `schemaVersion=1` 保持不变，无自动配置迁移；v7.9 已保存的手动规则、累计 SKU、次数、最近 10 次响应和旧执行记录继续保留。当前配置与实际采集、执行记录分别显示，应用模板、保存或恢复规则不重写历史版本、模式、目标与时间。
> 
> [g1-acq-v7.sgmodule](g1-acq-v7.sgmodule) 保留名称 **G1 ACQ**；[g1-pro-annual-test.sgmodule](g1-pro-annual-test.sgmodule) 保留名称 **G1 Pro Annual Test** 和仅 `/ai?` 的响应范围，二者引用当前共享响应脚本与同一本地映射配置。[g1-sku-scan.sgmodule](g1-sku-scan.sgmodule) 更新下载 pin 并保留报告请求体配置，独立扫描实现仍为 `pro-annual-test-v2`，只识别原有 `g1.*` / `com.google.one.*`，保持响应原文，没有模式或响应事件字段；报告保留其真实旧版本、空模式与缺失历史。[g1-pro-annual-test.js](g1-pro-annual-test.js) 也保留历史独立实现。主响应脚本的 Gemini 支持不改变这两个 legacy 文件。四个报告 `http-request` 均设置 `requires-body=1,max-size=0`，供本地表单提交使用。
> 
> 
> ## 五套预制映射模板
> 
> 报告的 **预制映射模板** 位于手动规则前，按以下顺序展示；点击卡片的 **应用模板** 即提交原生 POST，成功后以 **303** 返回报告，并提示模板已保存到本机、下一次匹配响应读取新配置。
> 
> | 模板 | 匹配方式 | 完整源 → 目标 |
> |---|---|---|
> | **1 元 Pro · 月付源核对**（`pro-1yuan`） | 两条精确 `exact` | 旧 Pro 月付 `g1.ios.2tb.ai.m` → `com.google.gemini.2tb.ai.m.3month_ip_99p`AI 月付候选 `g1.ios.ai.2tb.m.ip_3mo_75p.acq` → `com.google.gemini.2tb.ai.m.3month_ip_99p` |
> | **土区 20TB · 1989.99 里拉记录**（`tr-ultra-20tb`） | 精确 `exact` | `g1.ios.20tb.m.v2` → `g1.ios.20tb.m` |
> | **土区 30TB · 2949.99 里拉记录**（`tr-ultra-30tb`） | 精确 `exact` | `g1.ios.30tb.ai.pro.m` → `g1.ios.30tb.m` |
> | **Ultra 20TB / 30TB · 三个月 75p**（`ultra-75p`） | 两条精确 `exact` | `g1.ios.20tb.m.v2` → `g1.20tb.3months_ip_75p.acq``g1.ios.30tb.ai.pro.m` → `g1.ai.ultra.3months_ip_75p.acq` |
> | **2TB / Pro · 12个月 90p**（`pro-12months-90p`） | 前缀 `prefix` | `g1.ios.2tb.` → `g1.2tb.ai.12months_ip_90p` |
> 
> 「1 元 Pro · 月付源核对」的说明为：**匹配旧 Pro 月付编号与已采集的 AI 月付候选；新候选的套餐归属待实机核对，金额与周期查看购买面板。** 两条规则只匹配上表完整月付源，年度、`helium`、历史普通 2TB 优惠、20TB / 30TB 均未加入此模板；默认三条和土区两个模板目标保持原样。
> 
> 旧月付源 `g1.ios.2tb.ai.m` 的 Pro 标签见早于 PR #8 的 [cuongpv88 固定脚本](https://github.com/cuongpv88/g1-ultra-free/blob/3a4c8864a064a04402a4cddfa79150fa1e7e3869/g1-ultra-free.js#L13-L25)，[Dgkncn 固定脚本](https://github.com/Dgkncn/g1-acq-plus/blob/e4280c20c69fe9dc2d8458de1b652b2a92d7d741/g1-acq.js#L37-L51)也明确列为 Pro 月付。[Google 官方套餐页](https://one.google.com/about/plans?hl=en&gl=US)将 web 商品族 `g1.2tb.ai` 标为 Pro 5TB、`g1.2tb` 标为 Plus 2TB，为旧命名族提供佐证，但未直接给出同一 iOS 字段绑定。新源 `g1.ios.ai.2tb.m.ip_3mo_75p.acq` 已在设备原始采集中出现，也见于[固定公开清单](https://github.com/deveappcool-sys/g1-acq/blob/45091b639646dadb9470138743dcab00fc5258f3/docs/sku-atlas.md#L18-L23)；它仍是 **AI 月付候选**，尚缺官方 iOS 商品名绑定和实机身份记录，不能按字序接近判为已证实 Pro。
> 
> 目标沿用裸 `com.google.gemini.2tb.ai.m.3month_ip_99p`，没有 `https://` 前缀。[公开订阅管理截图](https://pbs.twimg.com/media/HYC1ZlybcAEMNPQ.jpg?name=orig)显示 Google App 下 Pro 5TB、前三个月 `£0.29/月` 与后续 `£18.99/月`；[原帖](https://x.com/radishzz_/status/2125898543567442351)和[印度计价面板截图](https://pbs.twimg.com/media/HYEQZrSbcAAGc8Z.jpg?name=orig)支持低价 Pro 面板或订阅状态存在，图片没有完整 productId 与 StoreKit 交易链，不证明本账号可售或这两条源已购买成功。[Apple QA1329](https://developer.apple.com/library/archive/qa/qa1329/_index.html)区分商品 ID 与 App ID，`com.google.gemini` 命名本身不足以判定在 Google App 中不可用。HTTP 改写、原生购买调用、面板显示和账户权益分别记录。
> 
> [@duwqijlk](https://github.com/duwqijlk) 在 [PR #8](https://github.com/crhywun/g1-acq/pull/8) 提供的目标与购买记录来自旧 `g1.ios.20tb.m.v2` → Gemini 入口，仅保留为历史贡献引用；本模板使用两条月付 exact，不借用 Ultra 20TB / 30TB 源，旧记录不作为这两条源的实机购买证明。
> 
> 土区 20TB 的说明为：**旧 iOS 20TB 编号；公开记录报价为 1989.99 里拉，实际金额与周期查看 App Store。** [Dgkncn 固定提交](https://github.com/Dgkncn/g1-acq-plus/blob/f0f86c4dc955fcb35aad9c882e60deaf08db4d1f/g1-acq.js#L48-L54) 同时记录完整映射与 **₺1,989.99/月**；[RealTong 固定提交](https://github.com/RealTong/surge-rules/blob/4268e75ddb72411582d5491e3e1b587f3021c49d/g1.js#L13-L18) 也列出同一完整映射。[土耳其 App Store 公开列表](https://apps.apple.com/tr/app/google/id284815942)列出 **Google AI Ultra (20 TB) ₺1.989,99**，只提供商品名称与金额，未提供 productId 或周期。月付表述属于公开脚本记录，本项目未据此完成购买、周期或权益验证。
> 
> 土区 30TB 的[公开历史记录](https://github.com/kawhaiyoung/rule/blob/b9ce20bc11a77762216fb9f1ab0f04371f943290/G1_ACQ_Egern_README.md#L75)记载 `g1.ios.30tb.m` 曾调起 **2949.99 TRY** 报价；同一 Apple 公开列表列出 **Google AI Ultra (30 TB) ₺2.949,99**。两个土区模板的公开报价均与当前账号的实际结算分开记录：金额、周期与续费看 App Store 面板，权益看 Google One 账户。
> 
> **Pro 与土区 20TB / 30TB 可同时使用。** Ultra 75p 同时切换 20TB / 30TB，土区 20TB、土区 30TB 各自只切换对应的精确源，均保留两条月付 exact。「2TB / Pro · 12个月 90p」仍使用宽 `prefix` `g1.ios.2tb.` → `g1.2tb.ai.12months_ip_90p`，不覆盖新增月付 exact：旧月付源按精确规则优先，新 AI 月付候选也不属于这个前缀。**切回旧前缀行为时，在管理页停用 `g1.ios.2tb.ai.m` 与 `g1.ios.ai.2tb.m.ip_3mo_75p.acq` 两条月付 exact，再应用 Pro 12个月模板**；前缀只匹配其自身源族，新 AI 月付候选仍按其他已启用规则处理。75p 表示减免 75%、实付 25%；默认三条保持不变，预制目录没有过期 `trial` 或 Ultra 90p 模板，也不重新开启旧试用或 Ultra 一折模式。
> 
> - **合并并启用**：按 `(match, from)` 查找已有规则，更新目标并设为启用，保留该条 `id` 和顺序；缺少时追加新规则。其他手动规则、禁用规则与更窄前缀 / 精确覆盖均保留，仍按精确优先、最长前缀决定实际匹配。
> - **应用 Pro 修正旧入口**：仅在点击 `pro-1yuan` 时，同一次保存会将仍启用的两种旧规则设为 `enabled=false`：`prefix` `g1.ios.2tb.` → `com.google.gemini.2tb.ai.m.3month_ip_99p`、`exact` `g1.ios.20tb.m.v2` → 同一 Gemini 目标；保留原 ID、顺序和目标，已禁用项保持原样。随后合并启用两条月付 exact，已有条目保留 ID / 顺序，缺少时按模板顺序追加。停用只针对上述匹配方式 / 源 / 同一 Gemini 目标组合；旧来源采用其他目标时保留其值与启用状态，包括旧 2TB 前缀 90p、土区 20TB、75p 与手动 20TB 目标，未参与月付 exact 合并的其他规则保持原样。安装升级、普通 GET 不执行该修正；随后应用土区 20TB 可按同源合并，原位启用并切换旧 20TB 条目。
> - **重复点击与容量**：重复应用不新增重复规则，但成功保存仍生成新修订。禁用规则也计入 **30 条**上限；已有 30 条时仍可更新同源规则。合并与停用旧入口先在副本中统一校验，超过 30 条或修订冲突时整次失败、零写入，不留下部分模板或单独停用的旧规则。
> - **冲突与存储失败**：旧页面或保存前配置已变化时返回 409，刷新核对再提交；读取、写入或回读失败返回 503，不显示保存成功，刷新后核对实际配置。损坏或不可读取的配置会禁用模板控件；缺少写入接口时也停用模板操作。
> - **状态与执行分开**：卡片的 **当前规则一致** 比较当前启用规则；Pro 卡片要求两条月付 exact 均以模板目标启用，且旧 2TB 前缀 → Gemini、旧 exact 20TB → Gemini 均未启用。内建默认满足 Ultra 75p 与 Pro 12个月两张卡片，POST 成功提示才表示本次已保存。重开方案后核对 **`test.version=g1-acq-v7.13-mappings`**、`test.mappingRevision`、`test.mappingUpdatedAt`、`test.mappingStatus` 与当前配置一致，并查看执行时间 `test.updatedAt`

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/crhywun/g1-acq)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "crhywun--g1-acq"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "JavaScript" AND file.name != "crhywun--g1-acq" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "crhywun--g1-acq"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/crhywun--g1-acq");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "crhywun--g1-acq" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "crhywun" AND file.name != "crhywun--g1-acq"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/crhywun--g1-acq");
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
> const me = dv.page("Repos/crhywun--g1-acq");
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
> const me = dv.page("Repos/crhywun--g1-acq");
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
> const me = dv.page("Repos/crhywun--g1-acq");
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
> const me = dv.page("Repos/crhywun--g1-acq");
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

> **2026-11-29** — 首次收錄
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

- [[2026-11-29|2026-11-29]] — 首次收錄，1.9k stars
