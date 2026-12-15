---
repo: anshpay/simbox
url: https://github.com/anshpay/simbox
owner: anshpay
owner_type: User
language: Python
license: MIT
description: "Run Apple's ecosystem at near-native speed on Linux, zero-VM iOS/iPadOS/watchOS/tvOS 27.2 simulators, Mac-free SwiftUI/XCTest dev, and 316ms instant-wake macOS KVM."
homepage: ""
stars: 3446
stars_per_day: 492
forks: 313
open_issues: 3
created: 2026-12-08
pushed_at: 2026-12-15
first_seen: 2026-12-13
week: "2026-W51"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.1.1"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-13
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2026-12-18"
contributor_count: 3
engagement: "low"
issue_close_rate: 47
repo_size_kb: 7339
readme_length: 10000
bus_factor: 1
last_release_days: 2
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-13"
star_history: "2026-12-13:3050,2026-12-14:3293,2026-12-15:3446"
tags:
  - github
  - "category/other"
  - "lang/python"
  - "topic/apple"
  - "topic/devtools"
  - "topic/ios_simulator"
  - "topic/kvm"
  - "topic/linux"
aliases:
  - "simbox"
  - "anshpay/simbox"
---

# simbox

**3.0k** stars · **610** stars/天 · 建立 5 天前 · Python · MIT

```dataviewjs
const me = dv.page("Repos/anshpay--simbox");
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

`v0.1.1`

`apple` `devtools` `ios-simulator` `kvm` `linux` `macos` `qemu` `swift` `swiftui` `vulkan` `x86sim` `xcode`

> [!summary] 一句話摘要
> Run Apple's ecosystem at near-native speed on Linux, zero-VM iOS/iPadOS/watchOS/tvOS 27.2 simulators, Mac-free SwiftUI/XCTest dev, and 316ms instant-wake macOS KVM.

## 專案簡介

Run Apple's ecosystem at near-native speed on Linux, zero-VM iOS/iPadOS/watchOS/tvOS 27.2 simulators, Mac-free SwiftUI/XCTest dev, and 316ms instant-wake macOS KVM.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/anshpay--simbox");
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
> const me = dv.page("Repos/anshpay--simbox");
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
| Forks | 292 |
| Open Issues | 8 |
| Issue 解決率 | 47% (7 closed) |
| 最後推送 | 2026-12-13 |
| 建立日期 | 2026-12-08 |
| Repo 大小 | 7.2 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/anshpay/simbox) |
| Topics | `apple` `devtools` `ios-simulator` `kvm` `linux` `macos` `qemu` `swift` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Python" : 98
>     "Shell" : 2
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@anshpay](https://github.com/anshpay) | 37 |
> | [@MSedgeMC](https://github.com/MSedgeMC) | 7 |
> | [@tualatrix](https://github.com/tualatrix) | 1 |

**最新版本**：v0.1.1 (2026-12-11)

> [!info]- Release Notes
> **Before downloading simbox**
> 
> Apple restricts Xcode and SDK use to Apple hardware running macOS and prohibits running macOS on non-Apple hosts under its standard terms. These limits apply even to local testing. Violations can lead to app rejection or removal, certificate revocation or loss of Apple Developer Program membership. [Read the risks and Apple terms](https://github.com/anshpay/simbox/blob/18054dfdfa2b3eedd7d199c1e53ea6347388631d/NOTICE.md#apple-licensing-risks).
> 
> ## What's Changed
> * chore: align changelog, narrow trademark scope, and SHA-pin GitHub Actions by @anshpay in https://github.com/anshpay/simbox/pull/24
> * fix(iphone): ignore non-string fields in simctl device listing by @MSedgeMC in https://github.com/anshpay/simbox/pull/22
> * fix(paths): surface invalid SIMBOX_HOME override as structured error by @MSedgeMC in https://github.com/anshpay/simbox/pull/17
> * fix(net): validate HTTP Content-Length to reject truncated downloads by @anshpay in https://github.com/anshpay/simbox/pull/27
> * fix: update compat baselines, wire config.toml into dev/turbo/host/drivers, and check relative imports by @anshpay in https://github.com/anshpay/simbox/pull/26
> * chore(release): prepare v0.1.1 by @anshpay in https://github.com/anshpay/simbox/pull/31
> 
> ## New Contributors
> * @MSedgeMC made their first contribution in https://github.com/anshpay/simbox/pull/22
> 
> **Full Changelog**: https://github.com/anshpay/simbox/compare/v0.1.0...v0.1.1

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-12 ~ 2026-12-13）
> **活躍天數** 3 天 · **最新 commit** Merge pull request #63 from anshpay/fix/dev-metal-and-cocoapods

## README 摘錄

> [!info]- 展開查看原文 README
> # simbox
> 
> **The all-in-one Linux orchestrator & performance layer for Apple’s ecosystem.**
> Built on top of [`x86sim`](https://github.com/x86sim/x86sim), [`reims-vgpu`](https://github.com/steelbrain/reims-vgpu), and [`xtool`](https://github.com/xtool-org/xtool) — unifying unmodified ARM64 **iOS, iPadOS, watchOS, tvOS & visionOS 27.2** simulators (zero macOS VM), full **Mac-free SwiftUI / XCTest / React Native / Flutter** builds, and **instant-wake macOS 26 & 27 KVM** behind one open-source CLI.
> 
> [](https://github.com/anshpay/simbox/actions/workflows/ci.yml)
> [](https://www.python.org/downloads/)
> [](https://github.com/anshpay/simbox/blob/main/LICENSE)
> [](#hardware-portability)
> 
> > **Before you download simbox**
> >
> > Apple restricts Xcode and SDK use to Apple hardware running macOS and prohibits running macOS on non-Apple hosts. These limits apply even to local testing. Violations can put your app and your team's Apple Developer Program membership at risk, including app rejection or removal, certificate revocation and membership termination. [Read the risks and Apple terms](https://github.com/anshpay/simbox/blob/main/NOTICE.md#apple-licensing-risks).
> 
>   Live Demos ·
>   Benchmarks ·
>   Quickstart ·
>   Architecture ·
>   Mac-Free Dev Loop ·
>   Hardware Support ·
>   Cloud Deploy ·
>   Full Matrix
> 
>   
>     
>     
>     
>   
> 
> ---
> 
> 
> ## Quickstart
> 
> 
> ### 1. Install `simbox`
> 
> [Check Apple’s licensing restrictions](https://github.com/anshpay/simbox/blob/main/NOTICE.md#apple-licensing-risks) before using Apple software. The MIT license covers simbox source code only.
> 
> Requires **Python 3.12+** on Linux (zero runtime pip dependencies):
> 
> ```bash
> git clone https://github.com/anshpay/simbox.git
> cd simbox
> pip install -e .
> ```
> 
> 
> # 1. Install SHA-256-verified managed x86sim engine into SIMBOX_HOME (pin with --tag if desired)
> simbox engine install --backend x86sim
> 
> 
> ## Live Demos
> 
> Every clip below was captured live at 1080p60 on a single `x86_64` Linux laptop (AMD Ryzen 7 5800H · Radeon Vega `RADV` · `/dev/udmabuf`):
> 
>   
>     
>       
>       Foldable iPhone Duo (iOS 27.2 · 3D Hinge, Zero VM)
>     
>     
>       
>       iPhone 18 Pro Max (iOS 27.2 · Face ID, 60fps Metal)
>     
>   
>   
>     
>       
>       iPad Pro 13-inch M5 (iPadOS 27.2 · Landscape &amp; Trackpad)
>     
>     
>       
>       Apple Watch Ultra 4 (watchOS 27.2 · Crown, Double Tap, Action)
>     
>   
>   
>     
>       
>       Apple TV 4K (tvOS 27.2 · 4K 3840×2160 &amp; Siri Remote)
>     
>     
>       
>       macOS 26.7.3 Tahoe KVM (Live Desktop · 0% CPU Standby &amp; Wake)
>     
>   
> 
> ---
> 
> 
> ## Why `simbox`?
> 
> Developing and testing Apple apps on Linux usually meant slow nested VMs, 40+ GiB Xcode installations, and 3-minute cold boots. `simbox` combines two complementary backends behind a single zero-dependency Python CLI:
> 
> 1. **Linux-Native Apple 27.2 Simulators (`simbox native` + `simbox dev` + `simbox turbo`, powered by [`x86sim`](https://github.com/x86sim/x86sim))**
>    - Runs Apple’s unmodified ARM64 **iOS 27.2, iPadOS 27.2, watchOS 27.2, tvOS 27.2, and visionOS 27.2** simulators directly on `x86_64` Linux with **zero macOS VM** and **hardware Metal-over-Vulkan**.
>    - Supports **iPhone 18 Pro**, **iPhone 18 Pro Max**, dual-display foldable **iPhone Duo** (`V68.usdz` 3D hinge + cover/inner displays + `0°`/`90°`/`180°` fold), **iPad Pro 13-inch (M5)**, **Apple Watch Ultra 4 (49mm)** (pairing, Digital Crown, `doubletap`/`wristflick`), **Apple TV 4K (4th gen)** (Siri Remote), and **Apple Vision Pro**.
>    - **Full Mac-free Apple dev loop on Linux:** slim `3.1 GiB` 9-platform Xcode 27.2 Swift SDK, **`1.16s` incremental SwiftUI rebuilds**, **`8.30s` real ARM64 iOS 27.2 `XCTest`**, Swift LLDB (`po`/`expression`), CocoaPods, React Native/Expo, Flutter, and release tooling.
>    - **66 ms warm macOS CLI userland** (`plutil`, `otool`, `codesign`, `clang`, `sw_vers`) via rootless Darling (zero `sudo`).
> 
> 2. **Instant-On Full macOS VM Engine (`simbox vm` + `simbox iphone`, powered by [`reims-vgpu`](https://github.com/steelbrain/reims-vgpu) + QEMU/KVM + Ambrosia)**
>    - **`macos26-x64` (Tahoe KVM):** **16.2s** cold boot to SSH, **46.9 ms** QMP RAM standby at **0.00% CPU**, **316 ms** median instant wake to live SSH, 60 fps Metal, Xcode 26.
>    - **`macos27-arm64` (Golden Gate):** Genuine ARM64 macOS 27 via `reims-vgpu` + Ambrosia `vmapple` + hardware Vulkan Metal (native KVM on `aarch64` Linux; 4-vCPU MTTCG + 2 GiB TB cache + QMP instant standby/wake on `x86_64`).
>    - **13 built-in Mac display presets** (`macbook-air-13`, `macbook-pro-14`, `macbook-pro-16`, `mac-studio`, `studio-display`, `pro-display-xdr`, etc.), btrfs CoW reflink snapshots, SSH `simctl`, Metro/Expo port forwarding, and T3 Code SSH Device Host integration.
> 
> ---
> 
> 
> ## Benchmarks
> 
> All numbers below were **live-verified** on an ordinary `x86_64` Linux laptop (**AMD Ryzen 7 5800H · 15 GiB RAM · integrated Radeon Vega `RADV RENOIR` + `/dev/udmabuf` · Linux 7.2**):
> 
> 
> # 5. Create, boot, screenshot, and benchmark (~10–30s warm boot)
> simbox native create iphone18max --preset iphone-18-pro-max --gpu auto
> simbox native boot iphone18max
> simbox native screenshot iphone18max --out /tmp/iphone18max.png
> simbox native benchmark iphone18max
> ```
> 
> ---
> 
> 
> ### Multi-Platform Boot, Wake & Memory
> 
> | Platform / Device | Backend | Warm Boot / Wake | RAM / Idle CPU | Verified Capabilities |
> | --- | --- | ---: | ---: | --- |
> | **macOS 26.4 CLI** (`plutil`, `otool`, `codesign`, `clang`) | Zero-VM Darling | **66 ms** | Minimal | Rootless Linux-native macOS CLI userland |
> | **macOS 26.7.3 (Tahoe) KVM** | `reims-vgpu` KVM | **316 ms** wake (`16.2s` cold) | **0.00% CPU** standby | 46.9 ms QMP pause, 60 fps Metal, live `simctl` |
> | **Apple TV 4K (4th gen)** (`tvOS 27.2`) | Zero-VM `x86sim` | **10.24 s** | 1.70 GiB | 4K `3840×2160` Liquid Glass PNGs, Siri Remote |
> | **iPad Pro 13-inch (M5)** (`iPadOS 27.2`) | Zero-VM `x86sim` | **11.28 s** | 2.09 GiB | Portrait/landscape Retina PNG, `pointer`, `trackpad`, `rotate` |
> | **Apple Watch Ultra 4** (`watchOS 27.2`) | Zero-VM `x86sim` | **14.39 s** | 1.36 GiB | **101 ms** Retina PNG, iPhone pairing, Crown, `doubletap` |
> | **iPhone 18 Pro** (`iOS 27.2`, AOT) | Zero-VM `x86sim` | **26.21 s** | 2.57 GiB | **280–394 ms** 3× Retina PNG, 0.87s RN launch, Face ID |
> | **iPhone 18 Pro Max** (`iOS 27.2`, AOT) | Zero-VM `x86sim` | **30.46 s** | 2.84 GiB | **232 ms** Retina PNG, Face ID enroll+match, AX snapshot |
> | **iPhone Duo** (foldable, `iOS 27.2`) | Zero-VM `x86sim` | **42.29 s** | 4.89 GiB | `V68.usdz` 3D hinge, dual `1398×2034` + `2853×2007` PNGs |
> 
> 
> ### Live End-to-End Mac-Free SwiftUI & XCTest Loop (`iphone18`, iOS 27.2)
> 
> | Step | Command | Result | Elapsed |
> | --- | --- | --- | ---: |
> | Scaffold SwiftUI app | `simbox dev new SmokeApp` | SwiftUI project | **0.27 s** |
> | **Incremental Swift rebuild** | `simbox dev build` (warm) | `Build complete!` | **1.16 s** |
> | Cold SwiftUI build | `simbox dev build SmokeApp --device iphone18` | `SmokeApp.app` | **56.34 s** |
> | **ARM64 iOS 27.2 `XCTest`** | `simbox dev test SmokeApp --device iphone18 --xctest` | `1 passed, 0 failed` (`0.011s` in-sim) | **8.30 s** |
> | **3× Retina PNG screenshot** | `simbox native screenshot iphone18` | `1206×2622` Dynamic Island + SwiftUI | **0.28 s** |
> | **Accessibility (AX) snapshot** | `simbox turbo snapshot iphone18 --text` | Live SwiftUI tree (`@e6`, `@e7`) | **0.46 s** |
> | Slim 9-platform Xcode 27.2 SDK | `xtool sdk install --slim` | All 9 Apple SDKs (`ready_sim: true`) | **3.1 GiB** |
> 
> > See [docs/MULTI_PLATFORM_NATIVE_SPEED.md](https://github.com/anshpay/simbox/blob/main/docs/MULTI_PLATFORM_NATIVE_SPEED.md) for the complete methodology, per-platform disk guards, and QEMU `vmapple-arm64` engineering notes.
> 
> ---
> 
> 
> ## Architecture
> 
> ```mermaid
> flowchart TD
>     CLI["simbox CLInative · dev · turbo · vm · host · doctor"]
>     CLI --> NATIVE["Backend 1: Zero-VM Simulators & Devx86sim + Rootless Darling + Swift/xtool"]
>     CLI --> VM["Backend 2: Instant-On macOS VMsreims-vgpu + QEMU/KVM + Ambrosia vmapple"]
> 
>     NATIVE --> SIMS["Unm

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]] · [[51bodila--quant-trading-math|51bodila/quant-trading-math]] · [[852wa--JIZURA|852wa/JIZURA]]

[GitHub](https://github.com/anshpay/simbox)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "anshpay--simbox"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Python" AND file.name != "anshpay--simbox" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W51" AND file.name != "anshpay--simbox"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/anshpay--simbox");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "anshpay--simbox" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "anshpay" AND file.name != "anshpay--simbox"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/anshpay--simbox");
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
> const me = dv.page("Repos/anshpay--simbox");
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
> const me = dv.page("Repos/anshpay--simbox");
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
> const me = dv.page("Repos/anshpay--simbox");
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
> const me = dv.page("Repos/anshpay--simbox");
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

> **2026-12-13** — 首次收錄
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

- [[2026-12-15|2026-12-15]] — 再次上榜，3.4k stars
- [[2026-12-14|2026-12-14]] — 再次上榜，3.3k stars
- [[2026-12-13|2026-12-13]] — 首次收錄，3.0k stars
