---
repo: atomsprout/vphone-windows
url: https://github.com/atomsprout/vphone-windows
owner: atomsprout
owner_type: Organization
language: PowerShell
license: NOASSERTION
description: "Run full iOS as a windowed app on x86-64 Windows: an emulated virtual iPhone on QEMU, GPU-rendered through Vulkan."
homepage: "https://atomsprout.com/vphone-windows/"
stars: 1443
stars_per_day: 481
forks: 150
open_issues: 8
created: 2026-12-06
pushed_at: 2026-12-09
first_seen: 2026-12-09
week: "2026-W50"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.5.7"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-09
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-12"
contributor_count: 3
engagement: "medium"
issue_close_rate: 20
repo_size_kb: 12016
readme_length: 9763
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-09"
star_history: "2026-12-09:1443"
tags:
  - github
  - "category/other"
  - "lang/powershell"
  - org
  - "topic/arm64"
  - "topic/emulator"
  - "topic/ios"
  - "topic/iphone"
  - "topic/metal"
aliases:
  - "vphone-windows"
  - "atomsprout/vphone-windows"
---

# vphone-windows

**1.4k** stars · **481** stars/天 · 建立 3 天前 · PowerShell · NOASSERTION

```dataviewjs
const me = dv.page("Repos/atomsprout--vphone-windows");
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

`ORG` `v0.5.7`

`arm64` `emulator` `ios` `iphone` `metal` `qemu` `reverse-engineering` `tcg` `virtualization` `vphone` `vulkan` `windows`

> [!summary] 一句話摘要
> Run full iOS as a windowed app on x86-64 Windows: an emulated virtual iPhone on QEMU, GPU-rendered through Vulkan.

## 專案簡介

Run full iOS as a windowed app on x86-64 Windows: an emulated virtual iPhone on QEMU, GPU-rendered through Vulkan.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/atomsprout--vphone-windows");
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
> const me = dv.page("Repos/atomsprout--vphone-windows");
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
| Forks | 150 |
| Open Issues | 8 |
| Issue 解決率 | 20% (2 closed) |
| 最後推送 | 2026-12-09 |
| 建立日期 | 2026-12-06 |
| 官方網站 | [Link](https://atomsprout.com/vphone-windows/) |
| Repo 大小 | 11.7 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/atomsprout/vphone-windows) |
| Topics | `arm64` `emulator` `ios` `iphone` `metal` `qemu` `reverse-engineering` `tcg` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "PowerShell" : 58
>     "Python" : 25
>     "Rust" : 5
>     "JavaScript" : 5
>     "Shell" : 2
>     "CSS" : 2
>     "NSIS" : 1
>     "C#" : 1
>     "Assembly" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@everettjf](https://github.com/everettjf) | 135 |
> | [@claude](https://github.com/claude) | 10 |
> | [@CLANKAK-DEV](https://github.com/CLANKAK-DEV) | 1 |

**最新版本**：v0.5.7 — 0.5.7 (2026-12-09)

> [!info]- Release Notes
> ### Fixed
> 
> - **AMD graphics cards.** The driver of an RX 9070 refused one call of an optional Vulkan extension
>   (`VK_EXT_device_generated_commands`) while the graphics device was being made, so the phone did not
>   start ([issue 12](https://github.com/atomsprout/vphone-windows/issues/12)). The device is now made
>   again without that extension, and `qemu.err.log` says so. Checked on an RTX 4080 SUPER by making
>   that call fail on purpose (`METAL2VULKAN_FAIL_GENERATED_COMMANDS=1`): the phone reached its home
>   screen. Not yet tried on an AMD card.
> - **Phone > Mute** reported an error. It now presses the ring/silent switch, which switches Silent Mode
>   as on the phone; the status bar shows the bell. iOS ignores a second press within about a second.
> 
> - **Sound was quiet.** iOS plays to the emulated sound device at about -26 dBFS at full volume (a lock click,
>   recorded through QEMU's `wav` backend). The emulator now raises it four times, held to full scale; the same
>   click then peaked at about -14 dBFS. `VPHONE_SOUND_GAIN` (1 to 16, set before the phone starts) changes
>   the factor. How late the sound comes has not been measured.
> 
> ### Added
> 
> - **Phone > Set location...** turns Location Services on and sets the phone's position to the latitude and
>   longitude typed; the phone has no GPS. Weather then asks for its permission once. Checked on an iPhone 16:
>   the location arrow showed and Weather opened. `vphoned.py location` now turns Location Services on too.
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-09 ~ 2026-12-09）
> **活躍天數** 1 天 · **最新 commit** Changelog: what was checked with the installed 0.5.7

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#11](https://github.com/atomsprout/vphone-windows/issues/11) | Research: is a watchOS (Apple Watch) virtual device feasible | 1 | 1 |
> | [#6](https://github.com/atomsprout/vphone-windows/issues/6) | QEMU exits at start on AMD Radeon 780M: MTLCreateSystemDefau | 1 | 2 |
> | [#2](https://github.com/atomsprout/vphone-windows/issues/2) | Jailbreak? `enhancement` | 1 | 3 |
> | [#13](https://github.com/atomsprout/vphone-windows/issues/13) | did everything right but still gives me this error | 0 | 2 |
> | [#12](https://github.com/atomsprout/vphone-windows/issues/12) | vphone for windows, VM crashes on AMD GPUs | 0 | 1 |

## README 摘錄

> [!info]- 展開查看原文 README
> # vphone-windows
> 
> **English** | [简体中文](README.zh-CN.md)
> 
> **[Site](https://atomsprout.com/vphone-windows/)** · **[Documentation](https://atomsprout.com/vphone-windows/docs/guide/overview)** · **[How it works](https://atomsprout.com/vphone-windows/blog/2026/12/06/how-it-works)** · **[FAQ](https://atomsprout.com/vphone-windows/docs/guide/faq)** · **Videos: [iPhone Duo](https://www.youtube.com/shorts/Vtjr6on3_A0), [iPhone 16](https://www.youtube.com/shorts/Ipp85Rp3m1o)**
> 
> Run a full iOS 27 virtual iPhone as a normal windowed app on x86-64 Windows, with the screen
> rendered by the host GPU.
> 
>   
>   
>   
>   
>   
>   
>   
>   iPhone 16 (top) and iPhone Duo, folded and unfolded (bottom). More on the site.
> 
> > **Status: 0.5.7, early proof of feasibility.** It boots and is usable on one machine. There is
> > an installer for the emulator, but you still make the phone image yourself. It is not fast and
> > has had only a few hours of testing. See [What works](#what-works) and
> > [Known limits](#known-limits) before expecting anything.
> 
> 
> ### Install and first start
> 
> There are two parts: the app, which is a normal installer, and a **phone folder** with iOS in
> it, which you make once on your PC. The app does not ask for a firmware file and you never pick
> one by hand: the script that makes the phone folder downloads the right firmware from Apple.
> There is no ready-made phone folder to download, because it would contain Apple's iOS, which
> this project may not redistribute; see
> [Why there is no ready-made phone](https://atomsprout.com/vphone-windows/docs/guide/why-no-phone-image).
> 
> **What you need:** Windows 10/11 x64; a Vulkan graphics card with
> `VK_EXT_external_memory_host` (tested on NVIDIA only); 16 GB RAM or more; WSL2.
> For the phone-folder button, allow 150 GiB free on one drive during creation
> (80 GiB for its WSL environment and 70 GiB for the Windows phone destination). Windows 10 is unverified.
> 
> **1. Install the app.** Download `vphone-windows--setup.exe` from the
> [releases page](https://github.com/atomsprout/vphone-windows/releases/latest) and run it. It is
> not code-signed, so SmartScreen warns: choose "More info", then "Run anyway". It installs for
> the current user, without administrator rights, to `%LOCALAPPDATA%\Programs\vphone-windows`,
> and adds Start-menu shortcuts ("vphone-windows", "Phones", README, Uninstall).
> 
> **2. Make the phone folder.** Install WSL2 if it is missing: in administrator
> PowerShell, run the following, then restart Windows.
> 
> ```powershell
> wsl --install --no-distribution
> ```
> 
> Open the app and click **Make a phone folder...**. Choose iPhone 16 or
> iPhone Duo and an empty Windows destination, and click **Start**. The maker creates its own Ubuntu 26.04 WSL2
> environment, `vphone-make`; your own Linux distributions need no setup and are
> not removed. The default destination is `%LOCALAPPDATA%\vphone-windows\phone`.
> The maker stops this project's leftover USB helpers across running WSL
> distributions because they share a kernel and network.
> 
> The default path downloads a prebuilt tools archive for Ubuntu 26.04 x86-64;
> nothing is compiled with a matching APFS module. Modules cover WSL kernels
> 6.18.58.1, 6.18.54.1, 6.18.33.2, 6.6.114.1 and 6.6.87.2; otherwise setup builds
> one. The archive contains no Apple software and is built by `setup/prebuilt.sh`
> in the fork. `-Build` compiles instead. Firmware downloads total about 13.5 GB,
> plus Ubuntu and tools. Firmware is restored and patched on your machine.
> 
> The log shows progress. **Cancel** stops work; start again with the same
> destination to resume. Select **Remove the build environment afterwards (frees about 60 GB)**,
> or use `-RemoveDistro`, to remove `vphone-make` after a successful
> copy. The Windows phone remains. Without removal, the environment stays for reuse.
> 
> **3. Open the phone.** The maker copies and checks the phone, then selects it
> automatically. Keep `Disk.img` (64 GB logical size), `nvram.bin`, `ecid`,
> `config.plist`, `SEPStorage` and the boot ROMs together. The maker keeps the disk
> sparse, compares small files completely, and checks disk size and 256 sampled
> 1 MB places. It does not compare the whole disk.
> 
> For manual WSL creation, disk space on separate drives, `-Distro`, `-Tools` and
> other options, see [Make a phone folder](docs/guide/phone-folder.md) and
> [Command line](docs/command-line.md). The [changelog](CHANGELOG.md) holds the
> 0.4.0 verification record. Second-PC use, AMD/Intel GPUs, other CPUs and Windows
> 10 remain unverified; the four non-current modules were built but not loaded.
> 
> **4. Start.** Open "vphone-windows" from the Start menu. The first time, a dialog asks for the
> phone folder: choose the folder that has
> `Disk.img` directly inside. The choice is remembered. The first start on Windows waits for iOS
> data preparation, then skips the setup assistant, and unlocks. A new phone locks itself after a
> minute; press Ctrl+H to unlock, or choose **Phone > Auto-lock > Never** once.
> In the 0.3.3 test (i9-14900F, NVIDIA, 2026-12-07), first start took about 13 minutes.
> Later starts of the tested phone take about a minute.
> 
> **Every day.** Start it from the Start menu. Click and drag with the mouse as a finger, type
> with the keyboard. The **Phone** menu has Home, Lock / Wake, volume, Screenshot and Shut down;
> **Phone > Auto-lock** offers Never / 2 / 5 minutes and takes effect within about 20 seconds.
> **Phone > Background services > Fewer (no Siri, Wallet, Find My, App Store...)** applies the
> trimmed service profile, keeping Weather and `com.apple.generativeexperiencesd`; **All** restores
> disabled services. Both apply from the next start.
> **View** sets the window size. Closing the window asks, then shuts iOS down cleanly. To use
> another phone, choose **Phone > Switch phone...** or run "Phones" from the Start menu; with several
> phones the app shows the list when it starts. One phone runs at a time. On an iPhone Duo,
> **Phone > Fold / Unfold** (Ctrl+F) opens and closes it. From a terminal:
> `vphone.cmd -VM ` and `vphone.cmd -Stop` in the install folder.
> 
> **Move your phone.** Choose **Phone > Export phone...** and a new ZIP filename;
> the app shuts down before export. On another PC, install the emulator and choose
> **Open an exported phone...** on the first-start page, then an empty folder.
> For `vphone.cmd -VM FOLDER -Export FILE.zip`, stop the phone first.
> Exports contain Apple software and personal data and must not be shared or
> published. Opening on a second PC remains unverified. See [Move to another PC](docs/guide/move-to-another-pc.md).
> 
> **Install an app.** Choose **Phone > Install app...**, or drag an `.ipa` onto the
> window. From a terminal in the install folder, run
> `python vphoned.py install APP.ipa`. Only app files that are not encrypted work.
> **Phone > Apps...** lists installed apps and lets you remove them. Install progress and plain
> failure reasons appear in the status bar. Dropping a file on the phone picture and the Apps
> dialog are still untested by hand.
> 
> **If it does not start**
> 
> | What you see | What to do |
> |---|---|
> | "VM folder ... has no Disk.img" (or `nvram.bin`, `ecid`, `config.plist`) | The wrong folder was chosen, or the copy was incomplete. Run "Phones" from the Start menu, choose "Add a phone folder..." and pick the folder that contains those files. |
> | "Stopped in recovery mode: this phone cannot start iOS" | The phone's disk has no iOS that can start. Make the phone again with **Install iOS again** ticked; see [recovery mode](docs/guide/troubleshooting.md#recovery-mode). |
> | "already running" | An earlier phone is still running. Use Phone > Shut down, or `vphone.cmd -Stop`. |
> | The window stays black for more than a few minutes | Look at `qemu.err.log` and `serial.log` in the phone folder. A graphics card or driver without `VK_EXT_external_memory_host` is the usual cause. |
> | `setup.sh` fails building `linux-apfs-rw` with "No targets specified and no makefile found" | Newer WSL can mount `/lib/modules//build` with only `include/` and no Makefile. Upstream checked only whether 

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/atomsprout/vphone-windows) · [官方網站](https://atomsprout.com/vphone-windows/)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "atomsprout--vphone-windows"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "PowerShell" AND file.name != "atomsprout--vphone-windows" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W50" AND file.name != "atomsprout--vphone-windows"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/atomsprout--vphone-windows");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "atomsprout--vphone-windows" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "atomsprout" AND file.name != "atomsprout--vphone-windows"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/atomsprout--vphone-windows");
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
> const me = dv.page("Repos/atomsprout--vphone-windows");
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
> const me = dv.page("Repos/atomsprout--vphone-windows");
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
> const me = dv.page("Repos/atomsprout--vphone-windows");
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
> const me = dv.page("Repos/atomsprout--vphone-windows");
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

> **2026-12-09** — 首次收錄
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

- [[2026-12-09|2026-12-09]] — 首次收錄，1.4k stars
