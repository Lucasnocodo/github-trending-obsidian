---
repo: GuangYiDing/OPPO-Pad-Mini-macOS-Release
url: https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release
owner: GuangYiDing
owner_type: User
language: C++
license: NOASSERTION
description: "Native macOS 27.3 on OPPO Pad Mini (OPD2515, 8.8-inch 2.5K 144Hz OLED) with iPadOS-grade touch UX, boot images & dual-boot guides"
homepage: ""
stars: 3404
stars_per_day: 567
forks: 509
open_issues: 23
created: 2026-12-16
pushed_at: 2026-12-23
first_seen: 2026-12-22
week: "2026-W52"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.5.1"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-22
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 2
next_review: "2026-12-26"
contributor_count: 5
engagement: "medium"
issue_close_rate: 64
repo_size_kb: 53029
readme_length: 9986
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-22"
star_history: "2026-12-22:3028,2026-12-23:3404"
tags:
  - github
  - "category/other"
  - "lang/c++"
aliases:
  - "OPPO-Pad-Mini-macOS-Release"
  - "GuangYiDing/OPPO-Pad-Mini-macOS-Release"
---

# OPPO-Pad-Mini-macOS-Release

**3.0k** stars · **606** stars/天 · 建立 5 天前 · C++ · NOASSERTION

```dataviewjs
const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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

`v0.5.1`

> [!summary] 一句話摘要
> Native macOS 27.3 on OPPO Pad Mini (OPD2515, 8.8-inch 2.5K 144Hz OLED) with iPadOS-grade touch UX, boot images & dual-boot guides

## 專案簡介

Native macOS 27.3 on OPPO Pad Mini (OPD2515, 8.8-inch 2.5K 144Hz OLED) with iPadOS-grade touch UX, boot images & dual-boot guides

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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
| Forks | 466 |
| Open Issues | 10 |
| Issue 解決率 | 64% (18 closed) |
| 最後推送 | 2026-12-22 |
| 建立日期 | 2026-12-16 |
| Repo 大小 | 51.8 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release) |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "C++" : 50
>     "Swift" : 17
>     "Python" : 17
>     "C" : 10
>     "Shell" : 3
>     "Objective-C++" : 3
>     "Objective-C" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@GuangYiDing](https://github.com/GuangYiDing) | 111 |
> | [@hikkiflove](https://github.com/hikkiflove) | 8 |
> | [@NEORUAA](https://github.com/NEORUAA) | 6 |
> | [@Aminark](https://github.com/Aminark) | 3 |
> | [@longdaydream40](https://github.com/longdaydream40) | 2 |

**最新版本**：v0.5.1 — v0.5.1 — OPPO Pad Mini (OPD2515) Native macOS 27.3 (2026-12-22)

> [!info]- Release Notes
> # v0.5.1 — OPPO Pad Mini (OPD2515) 原生 macOS 27.3
> 
> > **100% 无损平滑升级（512 GB 与 12+256 GB 机型通用）**  
> > 本版本继续保持 `16.395 GiB SHNGROOT v2` 系统根盘（`kernel.macho.vroot` SHA-256 `51a95d31…`）、`SHNGDATA` 持久化个人数据卷（512 GB `306 GiB` 与 256 GB `96/128 GiB` 自定义种子）、本机外置固件、GPT/`BOOTENTRIES`、`UniXNU.efi`（`115,712 B`）与 `DarwinBoot.efi`（`60,928 B`）**逐字节兼容**。升级时**严禁**执行 `--init-data`！
> >
> > **100% 开源合规发布说明 & 致谢 [UniXNU](https://github.com/UniXNU/UniXNU)**  
> > 为严格遵守开源许可证（`BSD-2-Clause-Patent`、`GPL-2.0-only`）与第三方版权规范（[#26](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/issues/26)），本 Release **仅分发纯开源源码包、开源 UEFI 引导器、开源随行套件、Ed25519 已签名合规 OTA v2.0 清单及完整许可证文件**，不分发预编译 `boot.img` / `kernel.macho` / `.opdpkg` / `data-*.dbr` 或任何专有固件。
> >
> > **跨版升级提醒**  
> > - 从 **`v0.5.0`** 升级：无需动 `SHNGROOT`/`SHNGDATA`/EFI。**使用「OPPO Pad 控制中心 → 系统更新」前，请先更新本页最新 `OPDTouchControl.app` 并将后台守护进程 `opd-updaterd` 升级至 `v2.0.0`**（打开「系统更新」点顶部橙色 **「一键升级守护进程」**，或终端执行 `sudo /Applications/OPDTouchControl.app/Contents/Helpers/opd-updater install-daemon`）：  
> >   - **推荐（Mac 3 分钟重编 + 拖入双槽 OTA）**：在 Mac 同步 `main` 执行 `build_and_audit.sh`（如需同步获取 `AdrenoMetal@3259f3a` 新特性建议顺带更新 `.gpuaddon`），将生成的 `out/opd2515-stage6b.img` 直接拖入平板「系统更新」自动写入 `macos-next` 并试飞升格；  
> >   - **免电脑本机 `source_build` OTA / 纯随行套件更新**：已在平板配齐本机编译环境并执行过 `sudo opd-updater init-builder`（含 LLVM-23、`dtc`、Apple KernelCache、5 个构建期固件与 `p17` 运行时载荷）的用户可直接在线本机编译升级；未配置本机编译环境时也可在「系统更新」点击 **「仅更新开源随行套件」**，并按需手动更新 `OPDPenBridge-kit.tar.zst`；  
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-21 ~ 2026-12-22）
> **活躍天數** 2 天 · **最新 commit** Merge pull request #43 from longdaydream40/fix/power-12ms-tick-and-clock-probe

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#48](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/issues/48) | [Bug] OPDUnlock 锁屏切 UID 0 后 audiomxd 零退避死循环 (~76% CPU)，连带 co `bug` `has-diag` | 0 | 1 |

## README 摘錄

> [!info]- 展開查看原文 README
> # OPPO Pad Mini (OPD2515) · 原生 macOS 27.3 掌上生产力
> 
> **简体中文** | [English](README_EN.md)
> 
> 
> ## 快速上手路径（新增用户 vs 存量用户分流）
> 
> 
> ### **「Apple 十年不肯造的终极形态，我们亲手把它变成了现实。」**
> 
> **把 iPadOS 灵魂级触控交互，原汁原味注入满血桌面级原生 macOS 27.3**  
> **塞进一台 8.8 英寸 · 2.5K (1680×2520) · 144Hz OLED · 5.39mm 超薄旗舰小平板！**
> 
>   
>     
>       
>       横屏生产力形态（90° · 2520×1680 · 144Hz OLED）
>       屏幕内为实机无损 PNG 直出 · 查看原图
>     
>     
>       
>       竖屏掌持形态（0° · 1680×2520 · 裸机无外设）
>       屏幕内为实机无损 PNG 直出 · 查看原图
>     
>   
> 
>   
>   ADSP 6 轴 IMU 四向自动旋屏动态演示（实机帧缓冲直出：横屏 90° ↔ 竖屏 0° 零拷贝硬件直出 + 竖屏 Liquid Glass 虚拟键盘无缝适配）
> 
> > **不是远程桌面、VNC 或模拟器。**  
> > 这是直接裸金属运行在高通 **骁龙 8 Gen 5（SM8845P / 8 核 Oryon）+ Adreno 829 Metal GPU + 306 GiB UFS 4.0** 上的**原生 ARM64e macOS 27.3（Golden Gate `26C5035r`）**——支持 **60/90/120/144Hz OLED 真高刷与原生亮度滑块**、**原生 AirDrop**、**AV1 10-bit 硬解**、**SuperVOOC 67W + 第三方 USB-PD PPS 快充**、**OPPO Pencil 3 主动笔**、**类 iPadOS 触控/软键盘/自动旋屏/锁屏套件**，以及**脱线无损 Android ↔ macOS 双系统**。
> 
> [更新日志 (v0.5.1)](CHANGELOG.md) · [AI 一句话引导](#ai-agent-一句话自动引导启动) · [降级解锁与 Root](docs/UNLOCK_AND_ROOT_GUIDE.md) · [新增用户从零装机 (0→1)](docs/FIRST_TIME_INSTALL.md) · [存量用户安全升级 (→v0.5.1)](docs/UPGRADE_GUIDE.md) · [从源码构建](docs/BUILD_FROM_SOURCE.md) · [日常启动](docs/BOOT_GUIDE.md) · [无损双系统](docs/DUALBOOT_GUIDE.md) · [风险说明](#风险说明与免责声明) · [校验清单](releases/SHA256SUMS.txt)
> 
> ---
> 
> > **最新版本 [`v0.5.1`](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/releases/tag/v0.5.1)**：合入 **`AdrenoMetal` PRs #3–#6 + `MTLArgumentEncoder`（`UniXNU@d040838`）与 `AGXBoView` `pmap_assert_free` Panic 根治**、**原生 AirDrop 全栈发现与 NECP 独立 `SIGNING_IDENTIFIER` 修复（Closes #25）**、**`OPDPenBridge` Pencil 3 Pro >4095 压感与 `OPDLogSanitizer` 脱敏修复（#29/#30/#31/#36/#39）**、**T0→T1 复现录制与 AI 一键报障**，以及跨平台 `SHNGROOT` 构建器与私有个人 CI 工作流。  
> > 完整版本历史见 **[CHANGELOG.md](CHANGELOG.md)** · 全新用户请看 **[docs/FIRST_TIME_INSTALL.md](docs/FIRST_TIME_INSTALL.md)** · 存量用户（`v0.1.0`–`v0.5.0`）100% 无损升级请看 **[docs/UPGRADE_GUIDE.md](docs/UPGRADE_GUIDE.md)**。
> 
> ---
> 
> 
> ## AI Agent 一句话自动引导启动
> 
> 本仓库内置面向 AI 助手的安全规范 **[AGENTS.md](AGENTS.md)**（只读体检先行、严禁盲刷关键分区与 `EF00` 误设、自动核验 SHA-256 与机型）。用 **Claude Code / Codex / Cursor / Antigravity / T3 Code** 打开本仓库，直接发送以下任意一句话即可自动执行：
> 
> - **① 全新用户从零装机（0→1，构建 16.4 GiB 根盘 + 提取本机固件 + 本地构建镜像 + 首次 `--init-data`）**：
>   > 请严格阅读并遵守本仓库的 `AGENTS.md`、`docs/BUILD_FROM_SOURCE.md` 与 `docs/FIRST_TIME_INSTALL.md`，先运行 `scripts/check_prereqs.sh` 只读体检我这台 OPPO Pad Mini (`OPD2515`) 还缺少哪些前置条件，带我完成 `scripts/build_shngroot.py`、`scripts/extract_vendor_fw.sh --for-build`、`scripts/setup_build.sh`、`scripts/prepare_runtime_inputs.py`（生成 Data 种子与 GPU/TrustCache）和 `scripts/build_and_audit.sh`（涉及写盘的步骤必须先备份并征得我明确确认），就绪后完成首次 `--init-data` 引导并部署外置固件与开源随行套件。
> 
> - **② 日常零写盘纯内存启动**：
>   > 请严格阅读并遵守本仓库的 `AGENTS.md`，先运行 `scripts/check_prereqs.sh` 只读检查环境与 GBL (`canoe`) 状态，全部就绪后用 `scripts/boot_macos.sh`（默认引导本地构建的 `out/opd2515-stage6b.img`，或通过 `--image` 指定）纯内存零写盘启动原生 macOS 27.3。
> 
> - **③ 部署脱离电脑线无损双系统**：
>   > 请严格阅读并遵守本仓库的 `AGENTS.md` 与 `docs/DUALBOOT_GUIDE.md`，先做只读体检和 GPT/`efisp` 完整备份，展示变更清单与 1 分钟回滚方案并经我明确确认后，再部署 `0700` FAT32 双系统引导。
> 
> - **④ 存量用户从旧版无损升级（`v0.1.0`–`v0.4.0` → 最新版，保留全部个人数据，512 GB / 256 GB 通用）**：
>   > 请严格阅读并遵守本仓库的 `AGENTS.md`、`docs/BUILD_FROM_SOURCE.md` 与 `docs/UPGRADE_GUIDE.md`，绝不要使用 `--init-data`。先用 `git fetch origin && git reset --hard origin/main` 对齐最新源码；备份我的 `p17 unixnu_esp` 后，用 `scripts/prepare_runtime_inputs.py import-from-esp` 3 秒导入我现有的 `.gpuaddon`/`.trustcache`/`scratch-data.img`（免编 Mesa/Rust），运行 `scripts/build_and_audit.sh` 编译新版 `out/opd2515-stage6b.img`，经我确认后通过 `OPDTouchControl → 系统更新` 或 `scripts/prepare_esp_upgrade.py` 写入 `next` 槽位验证并升格（或在平板上初始化 `sudo opd-updater init-builder` 开启免电脑双槽 OTA），最后更新开源随行套件。
> 
> - **⑤ 一键采集现场、补齐触发操作并上报 GitHub Issue（100% 只读）**：
>   > 请严格遵守 `AGENTS.md` 与 `.agents/skills/opd2515-report-issue/SKILL.md`（仅只读，绝不写盘、绝不未经我确认自动发帖）。用 `python3 scripts/report_issue.py --json` 采集我这台平板的脱敏现场日志（可现场复现的问题请开启 `--repro` 录制 T0→T1 增量，构建报错请用 `--build-env`），向我补齐触发操作步骤、先做本地自诊与 GitHub 查重，并展示脱敏草稿预览，经我确认后再通过 `gh` 一键提交（或打开预填好的 GitHub Issue 表单）。
> 
> ---
> 
> 
> ## 核心亮点
> 
> 1. **纯触控 + 主动笔的掌上 macOS 生态（无需外接键鼠）**：原生 5 点直触 + 解锁原生「系统设置 → 触控板」11 项多指手势（四指双击毫秒切换）；Liquid Glass 虚拟键盘（6KRO / 悬浮迷你 / 竖屏全宽 / 终端快捷键栏 / 长按变 2D 光标板）+ Rime 中文输入法 + **OPPO Pencil 3 主动笔与磁吸无线充** + 大按钮 PIN / 3×3 手势锁屏 + 四向 IMU 零拷自动旋屏。
> 2. **2.5K 144Hz OLED 视网膜屏 + 真息屏休眠**：`60/90/120/144 Hz` 动态热切、原生控制中心 OLED 亮度滑块、Display P3 广色域持久化 + True Tone + HBM，以及 DSI PHY v7.2 5-lane ULPS 真息屏（息屏低至 `539 mW`）与零闪屏电源键秒醒。
> 3. **满血旗舰硬件 + 苹果生态**：骁龙 8 Gen 5（8 核 Oryon + ARMv8 硬件加密）、Adreno 829 Metal（120 Hz 深度降温稳帧）、Iris 4 全格式含 AV1 10-bit 600 fps 硬解、UFS 4.0（`73,648 IOPS` / `1,079 MB/s`，306 GiB 持久 Data 卷 + ROSV 原生支持 Xcode CLT）、WCN7750 Wi-Fi（WPA3 H2E / HE80 / 定位 / 自恢复）+ **原生 AirDrop** + 原生蓝牙 + **SuperVOOC 67W & 第三方 USB-PD PPS 双快充** + **前后双摄像头 & 后置手电筒** + **USB-C DisplayPort Alt-Mode 原生外接双屏（含 DP 音频 / Type-C 数字音频 / 有源 PD 扩展坞边充边用）**。
> 4. **零写盘尝鲜 + 脱线无损双系统**：支持 `fastboot boot` 零写盘纯内存体验，也支持 LUN0 独立 `512 MiB` 双槽位 ESP——出门不带线，开机按住「音量上键」即可在 macOS 27.3 与原厂 Android 间自由切换。
> 
> ---
> 
> 
> ## 全量适配硬件与功能 · 100% 实机直出截图画廊
> 
> > 以下 **20+ 张实机截图全部采集自实机运行的 OPPO Pad Mini（BOE 2.5K 144Hz OLED 帧缓冲原生直出，无裁剪、零 P 图）**。
> 
> 
> ### 1. 原生系统身份与旗舰算力基座（Snapdragon 8 Gen 5 · 8 核 Oryon · 10.31 GB LPDDR5X）
> 
> | 原生「关于本机」与桌面总览 | 系统设置 · 通用 → 关于（`OPPO Pad Mini 8.8-inch, 2026` & `PROLED XDR`） |
> | :---: | :---: |
> |  |  |
> | **OPPO Pad Mini · Qualcomm Snapdragon 8 Gen 5 · 10.31 GB · macOS Golden Gate 27.3** | 完整识别 `OPPO Pad Mini (8.8-inch, 2026)` 与 `Built-in PROLED XDR Display (2520 × 1680)` |
> 
> | 系统信息 · 完整 OPPO Pad Mini 硬件身份 | 全硬件实机验证终端（Adreno 829 / ARMv8 Crypto / Iris 4 / UFS 4.0 / `smmu_err=0`） |
> | :---: | :---: |
> |  |  |
> | 精准识别 `OPD2515_16.0.8.310(CN01)` 固件版本与 `DarwinBoot-OPD2515` 引导器 | 实时核验 8 核 Oryon 硬件加密 ISA、Adreno 829 Metal、144Hz 档位、Iris 4 与 `smmu_err=0` |
> 
> ---
> 
> 
> ### 2. BOE 8.8 英寸 2.5K 144Hz OLED 视网膜屏 + macOS 27.3 原生控制中心全联动
> 
> | 系统设置 · 原生 `144 / 120 / 90 / 60 Hertz` 四档高刷 + Retina HiDPI | macOS 27.3 原生控制中心全硬件联动 |
> | :---: | :---: |
> |  |  |
> | **`OPPO Pad Mini 8.8 Retina` · `2520×1680` · True Tone · 原生 144Hz 菜单可选** | Wi-Fi + 蓝牙 + AirDrop「所有人」+ BOE OLED 硬件亮度滑块 + 双扬声器音量全联动 |
> 
> ---
> 
> 
> ### 3. iPadOS 灵魂注入：Liquid Glass 多点虚拟键盘（横屏停靠 / 悬浮迷你 / 竖屏全宽三形态）
> 
> | 横屏停靠态 Liquid Glass 虚拟键盘 + Safari / Terminal 多窗口办公 | 悬浮迷你深色虚拟键盘（专属终端快捷键栏 `^C/^D/^L/^R/Home/End`） |
> | :---: | :---: |
> |  |  |
> | 0ms 零延迟直触、6KRO 无冲、Key Flicks 划键、顶部全套日常编辑快捷键 | 像 iPadOS 一样任意拖拽悬浮在屏幕角落，单手拇指敲命令行写代码毫无压力 |
> 
> | 竖屏单手掌持形态 · Safari + 全宽 Liquid Glass 虚拟键盘 | 四向自动旋屏动态演示（横屏 90° ↔ 竖屏 0° 实机帧缓冲） |
> | :---: | :---: |
> |  |  |
> | 竖屏模式下自动重排全宽软键盘，双手握持即可像 iPad mini 一样舒适打字浏览 | ADSP 6 轴 IMU 触发零拷贝硬件旋屏，触控坐标、音量键与虚拟键盘全链路同步 |
> 
> ---
> 
> 
> ### 4. Goodix GT9966 原生 5 点直触 + 解锁原生 macOS 触控板 11 项手势 + 液态玻璃控制中心
> 
> | 解锁原生「系统设置 → 触控板」（11 项全量多指手势） | 1:1 原厂清透 Liquid Glass 触控控制中心（`OPDTouchControl.app` 展开态） |
> | :---: | :---: |
> |  |  |
> | 在 8.8 寸触控屏上原生解锁全套 MacBook 触控板多指手势，四指双击直触↔触控板秒切 | 无边框悬浮清透液态玻璃，直触/触控板/软键盘/锁屏/旋屏/11 项手势一站式调节 |
> 
> ---
> 
> 
> ### 5. 8.8 寸自定义 Liquid Glass 触控锁屏（PIN + 九宫格手势）+ 四向自动旋屏 + 桌面双系统切换
> 
> | 自定义 Liquid Glass 大按钮 PIN 锁屏界面（横屏双栏 + 单手偏置） | 自定义 Liquid Glass 3×3 九宫格手势锁屏界面（一键切换 PIN / 手势 / 密码） |
> | :---: | :---: |
> |  |  |
> | 原生覆盖冷开机与电源键锁屏，大按钮直触输入即自动解锁系统登录钥匙串 | 专属 3×3 液态玻璃九宫格手势锁屏，支持偏左/居中/偏右单手布局与隐私模式 |
> 
> | 类 iPadOS 四向自动旋屏（6 轴 IMU + 动态音量键 + 液态玻璃旋转 HUD） | `OPDTouchControl` 底部双系统一键切换胶囊（+ 触控锁屏快捷配置） |
> | :---: | :---: |
> |  |  |
> | 实拍「`已旋转至 竖屏 (0°) · 自动旋转开启 · 触控与音量已对齐`」清透 HUD 与四向面板 | 桌面直接点「**重启 / 切系统**」或「**GBL Fastboot**」（带二次确认，安全切回 Android） |
> 
> ---
> 
> 
> ### 6. WCN7750 满血 Wi-Fi（38 信道全 DFS / 802.11ax / WPA3）+ 真·原生 AirDrop 隔空投送
> 
> | 原生「系统设置 → Wi-Fi」（WCN7750 2.4/5 GHz 满血连接与扫描） | Finder 真·原生 AirDrop 隔空投送（`OPPO Pad Mini · Everyone`） |
> | :---: | :---: |
> |  |  |
> | 完整支持 802.11 a/b/g/n/ac/ax、38 信道含全 DFS、WPA3-SAE/PMF 与原生菜单栏图标 | 实机 `awdl0` 双向极速互传 Mac/iPhone（实测 105 MiB 文件 SHA-256 逐字节一致） |
> 
> ---
> 
> 
> ### 7. 原生蓝牙（A2DP AAC + HFP 16kHz mSBC 通话麦）+ 双 TFA9866 扬声器 + 内置麦克风
> 
> | 原生「系统设置 → 声音」（双扬声器 + `OPPO Pad Mini Microphone` 实时电平） | 原生「系统设置 → 蓝牙」（可被发现为 `OPPO Pad Mini` + 耳机/iPhone 配对） |
> | :---: | :---: |
> |  |  |
> | 双 TFA9866 立体声外放 + WCD9378 内置麦克风（右上角橙色录音灯与电平条实时响应） | 原生 `bluetoothd`，实测 TWS 蓝牙耳机 A2DP 听歌 + HFP 16kHz mSBC 语音清晰通话 |
> 
> ---
> 
> 
> ### 8. PMIC-GLINK 真实电池遥测（80% 护电池）+ 306 GiB 持久化 UFS 4.0 高速存储
> 
> | 原生「系统设置 → 电池」（实时电量、健康度、24 小时充放电与亮屏曲线） | 原生「系统设置 → 存储空间」（独占 306 GiB / 

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "GuangYiDing--OPPO-Pad-Mini-macOS-Release"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "C++" AND file.name != "GuangYiDing--OPPO-Pad-Mini-macOS-Release" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W52" AND file.name != "GuangYiDing--OPPO-Pad-Mini-macOS-Release"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "GuangYiDing--OPPO-Pad-Mini-macOS-Release" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "GuangYiDing" AND file.name != "GuangYiDing--OPPO-Pad-Mini-macOS-Release"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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
> const me = dv.page("Repos/GuangYiDing--OPPO-Pad-Mini-macOS-Release");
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

> **2026-12-22** — 首次收錄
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

- [[2026-12-23|2026-12-23]] — 再次上榜，3.4k stars
- [[2026-12-22|2026-12-22]] — 首次收錄，3.0k stars
