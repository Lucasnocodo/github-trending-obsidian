---
repo: Futureppo/fuck_baidunetdisk
url: https://github.com/Futureppo/fuck_baidunetdisk
owner: Futureppo
owner_type: User
language: Go
license: NOASSERTION
description: "去你妈的限速，百度网盘不限速下载！"
homepage: ""
stars: 1334
stars_per_day: 222
forks: 339
open_issues: 4
created: 2026-11-30
pushed_at: 2026-12-06
first_seen: 2026-12-05
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v1.2.3"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-05
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 3
next_review: "2026-12-10"
contributor_count: 1
engagement: "medium"
issue_close_rate: 80
repo_size_kb: 190
readme_length: 9964
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-05"
star_history: "2026-12-05:998,2026-12-06:1212,2026-12-07:1334"
tags:
  - github
  - "category/other"
  - "lang/go"
  - "topic/baidu"
  - "topic/baidu_api"
  - "topic/baidu_netdisk"
  - "topic/baidu_pan"
  - "topic/baidunetdisk"
aliases:
  - "fuck_baidunetdisk"
  - "Futureppo/fuck_baidunetdisk"
---

# fuck_baidunetdisk

**998** stars · **250** stars/天 · 建立 4 天前 · Go · NOASSERTION

```dataviewjs
const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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

`個人專案` `v1.2.3`

`baidu` `baidu-api` `baidu-netdisk` `baidu-pan` `baidunetdisk` `baidupan`

> [!summary] 一句話摘要
> 去你妈的限速，百度网盘不限速下载！

## 專案簡介

去你妈的限速，百度网盘不限速下载！

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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
| Forks | 273 |
| Open Issues | 1 |
| Issue 解決率 | 80% (4 closed) |
| 最後推送 | 2026-12-05 |
| 建立日期 | 2026-11-30 |
| Repo 大小 | 190 KB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/Futureppo/fuck_baidunetdisk) |
| Topics | `baidu` `baidu-api` `baidu-netdisk` `baidu-pan` `baidunetdisk` `baidupan` |

> [!info]- 主要依賴
> `go.mod` 中的核心套件：
> `require` `require`

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@Futureppo](https://github.com/Futureppo) | 12 |

**最新版本**：v1.2.3 (2026-12-05)

> [!info]- Release Notes
> > **免责声明**：本项目为个人开源项目，与百度公司及百度网盘官方无任何关联，仅供个人学习、研究与技术交流使用，严禁商业用途或非法用途。
> >
> > 本工具会安装本地 CA 证书、修改客户端代理或系统 hosts、监听本地端口，并结束/重启百度网盘进程。使用本工具可能违反百度网盘服务条款，可能导致限速、功能受限、会员权益异常、账号被警告或封禁，以及下载中断、数据丢失、隐私泄露等风险。
> >
> > 本工具按“现状”提供，不提供任何担保；因使用本工具产生的一切后果和法律责任由使用者自行承担。下载或使用即表示你已阅读并同意仓库 README 中的完整《免责声明》，如不同意请立即停止使用并删除本工具。
> 
> 
> **Full Changelog**: https://github.com/Futureppo/fuck_baidunetdisk/compare/v1.2.2...v1.2.3

## 開發動態

> [!abstract] 最近 10 次 commit（2026-11-30 ~ 2026-12-05）
> **活躍天數** 5 天 · **最新 commit** feat: 添加请求体处理和构造响应功能，支持提速引导和消费响应

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#5](https://github.com/Futureppo/fuck_baidunetdisk/issues/5) | [Bug] `bug` | 0 | 1 |

## README 摘錄

> [!info]- 展開查看原文 README
> fuck_baidunetdisk
> 
>   Baidu Netdisk client accelerated download tool
>   Unlimited acceleration tickets · Unlimited acceleration time
> 
>   Project ·
>   Releases ·
>   License
> 
>   
>   
>   
>   
> 
>   简体中文 | English | 日本語
> 
> ---
> 
> > [!WARNING]
> > **Read before use:** This tool installs a local CA certificate, modifies the client proxy or system hosts, listens on local ports, and terminates/restarts the Baidu Netdisk client process. These are high-privilege, high-risk operations. Be sure to read the full Disclaimer below; continued use means you have read and agree to it.
> 
> 
> ## Usage
> 
> Use `-restore` to restore configuration; `-uninstall` asks for confirmation unless `-yes` is given.
> 
> > [!NOTE]
> > The program logs complete request URIs and error response bodies for diagnostics. Logs may contain account identifiers, signing parameters, and file information. Redact or remove sensitive data before posting an Issue.
> 
> 
> ## Command-line options
> 
> ```text
> fuck_baidunetdisk[.exe] [-seconds N] [-restore] [-uninstall [-yes]] [-force-hosts-backup]
> ```
> 
> | Option | Description |
> | --- | --- |
> | `-seconds N` | Acceleration duration in seconds. If omitted or less than or equal to 0, you will be prompted at runtime. |
> | `-restore` | Restore the proxy configuration or `/etc/hosts` recorded for this run. The client is restarted only if it was originally running and auto-launch is enabled. |
> | `-uninstall` | Full uninstall: restore runtime configuration, remove this tool's system/client certificate trust and appended blocks, then delete the CA, operation journal, and backups. |
> | `-yes` | Skip the interactive confirmation with `-uninstall`, for scripts. |
> | `-force-hosts-backup` | Unix only: explicitly overwrite the current hosts with `/etc/hosts.fuck_baidunetdisk.bak`, discarding later edits. Never used by default. |
> 
> `-restore` and `-uninstall` also require `sudo` on macOS/Linux:
> 
> ```bash
> sudo ./fuck_baidunetdisk-linux-x64 -restore
> sudo ./fuck_baidunetdisk-linux-x64 -uninstall
> ```
> 
> Only one instance may run at a time; `-restore` and `-uninstall` share the same lock and refuse to run while another instance holds it.
> 
> Exit codes: `0` success; `1` initialization/run failure with rollback or no external changes; `2` restore/uninstall incomplete, with configuration or trust still modified; `3` configuration restored but the client failed to restart.
> 
> 
> ## Configuration and cleanup
> 
> 
> ## Disclaimer
> 
> > Read this disclaimer in full before use. By downloading, running, or continuing to use this tool, you confirm that you understand and voluntarily accept all of the following. If you do not agree, stop using it immediately and delete this tool and related files.
> 
> 1. **Unofficial nature**: This is a personal open-source project with no affiliation to Baidu or the official Baidu Netdisk team. It is not authorized, endorsed, or supported by them. Names and trademarks mentioned belong to their respective owners.
> 2. **Purpose**: This tool is for personal learning, research, and technical exchange only. It must not be used for commercial purposes, resale, paid downloading services, illegal profit, or any use that violates laws, regulations, or public order.
> 3. **Terms of service risk**: Using this tool may violate Baidu Netdisk's user agreement, terms of service, or operating rules, and may result in rate limiting, restricted features, abnormal membership benefits, warnings, or account bans.
> 4. **Data and account risk**: This tool uses a local proxy and an HTTPS man-in-the-middle certificate and rewrites specific requests. This mechanism may be abused, misconfigured, or leak the certificate private key, potentially causing interrupted downloads, corrupted files, data loss, privacy leakage, or exposure of account information. Do not use it on untrusted networks or devices, and back up your data.
> 5. **System and device risk**: The program installs a local CA certificate, modifies client proxy settings or `/etc/hosts`, listens on local ports, and terminates/restarts the Baidu Netdisk process. It may conflict with security software, firewalls, other proxies, or existing certificate environments, causing network anomalies or system instability.
> 6. **Legal liability**: Use this tool only where permitted by the laws of your country or region. You are solely responsible for any direct or indirect consequences, disputes, or legal liability arising from the use or inability to use this tool. The author and contributors accept no responsibility.
> 7. **No warranty**: This tool is provided "as is" without warranties of availability, stability, security, or fitness for any purpose, whether express or implied. No commitment is made to fix issues or provide ongoing updates.
> 8. **Limitation of liability**: To the maximum extent permitted by applicable law, the author and contributors are not liable for account loss, data loss, device damage, loss of profits, or any other direct or indirect loss caused by using this tool.
> 9. **Acceptance**: The program displays this disclaimer at startup and requires you to type `同意` or `y` to confirm; otherwise it exits. Continued use means you have read, understood, and agreed to this disclaimer.
> 10. **Cleanup obligation**: After you stop using the tool, follow the "Configuration and cleanup" section to run `-uninstall`, which restores runtime configuration, removes certificate trust, and deletes state to avoid leftover configuration affecting future use.
> 
> ---
> 
> In practice, a single acceleration ticket slows down after about 5 minutes of downloading. Open a new ticket to continue. Keeping each session below 300 seconds is recommended.
> 
> 
> ## Supported platforms
> 
> | Platform | Interception method | Permissions | Client proxy |
> | --- | --- | --- | --- |
> | Windows | Client proxy points to a local random port | Current user | Configured automatically |
> | macOS | `/etc/hosts` + local ports 80/443 | `sudo` | Set to "No proxy" |
> | Linux | `/etc/hosts` + local ports 80/443 | `sudo` | Set to "No proxy" |
> 
> > **Note**: The Windows build has been tested on real hardware. The macOS/Linux builds have only been cross-compiled and statically checked, not verified on real devices. If you encounter problems, open an Issue with your OS version, architecture, Baidu Netdisk version, and complete logs.
> 
> 
> ## Requirements
> 
> - Windows 10 / Windows 11, x64, x86, or ARM64.
> - macOS on Intel or Apple Silicon, with the Baidu Netdisk app in `/Applications` or `~/Applications`.
> - Linux x64 or ARM64, with the Baidu Netdisk client at `/opt/baidunetdisk/baidunetdisk`.
> - macOS/Linux require `sudo`, and ports 80 and 443 must be free.
> - Building from source requires Go 1.26 or newer.
> 
> 
> ### Windows
> 
> 1. Download `fuck_baidunetdisk-windows-*.exe` from **Releases**.
> 2. Make sure the Baidu Netdisk client is installed and signed in.
> 3. Run the program and enter the acceleration duration. The default is 600 seconds; 300 seconds is recommended.
> 4. On first run, a certificate installation prompt appears. Choose "Yes" to trust the local CA.
> 5. The program searches for and restarts the client automatically. If it cannot find the client, enter the installation directory or the `BaiduNetdisk.exe` path, or choose to start the client yourself.
> 6. Open the acceleration entry in the client and use an acceleration ticket. You can enter the duration for the next ticket in the console; it takes effect immediately after pressing Enter. When downloads finish, press Enter in the console to restore the proxy configuration.
> 
> 
> ### macOS
> 
> ```bash
> chmod +x fuck_baidunetdisk-darwin-arm64
> sudo ./fuck_baidunetdisk-darwin-arm64
> ```
> 
> Use `darwin-arm64` for Apple Silicon and `darwin-x64` for Intel Macs. If Gatekeeper blocks the binary, allow it in "System Settings → Privacy & Security".
> 
> After launch, set the Baidu Netdisk proxy to "No proxy". When finished, press Enter or `Ctrl+C`; the program restores `/etc/hosts` and restarts the client.
> 
> 
> ### Linux
> 
> ```bash
> chmod +x fuck_baidunetdisk-linux-x64
> sudo ./fuck_baidunetdisk-linux-x64
> ```
> 
> Use `fuck_baidunetdisk-linux-ar

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/Futureppo/fuck_baidunetdisk)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "Futureppo--fuck_baidunetdisk"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Go" AND file.name != "Futureppo--fuck_baidunetdisk" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "Futureppo--fuck_baidunetdisk"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "Futureppo--fuck_baidunetdisk" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "Futureppo" AND file.name != "Futureppo--fuck_baidunetdisk"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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
> const me = dv.page("Repos/Futureppo--fuck_baidunetdisk");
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

> **2026-12-05** — 首次收錄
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

- [[2026-12-07|2026-12-07]] — 再次上榜，1.3k stars
- [[2026-12-06|2026-12-06]] — 再次上榜，1.2k stars
- [[2026-12-05|2026-12-05]] — 首次收錄，998 stars
