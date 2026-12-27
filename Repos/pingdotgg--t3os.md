---
repo: pingdotgg/t3os
url: https://github.com/pingdotgg/t3os
owner: pingdotgg
owner_type: Organization
language: Python
license: MIT
description: "An OS for your agents. Pretty sloppy. Early alpha. Be careful."
homepage: "https://t3os.dev"
stars: 1432
stars_per_day: 286
forks: 106
open_issues: 51
created: 2026-12-21
pushed_at: 2026-12-27
first_seen: 2026-12-27
week: "2026-W53"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.0.8"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-27
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-30"
contributor_count: 5
engagement: "low"
issue_close_rate: 36
repo_size_kb: 762
readme_length: 9998
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-27"
star_history: "2026-12-27:1432"
tags:
  - github
  - "category/other"
  - "lang/python"
  - org
  - "topic/ai_agents"
  - "topic/autoinstall"
  - "topic/claude_code"
  - "topic/codex"
  - "topic/computer_use"
aliases:
  - "t3os"
  - "pingdotgg/t3os"
---

# t3os

**1.4k** stars · **286** stars/天 · 建立 5 天前 · Python · MIT

```dataviewjs
const me = dv.page("Repos/pingdotgg--t3os");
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

`ORG` `v0.0.8`

`ai-agents` `autoinstall` `claude-code` `codex` `computer-use` `homelab` `mini-pc` `self-hosted` `t3-code` `ubuntu`

> [!summary] 一句話摘要
> An OS for your agents. Pretty sloppy. Early alpha. Be careful.

## 專案簡介

An OS for your agents. Pretty sloppy. Early alpha. Be careful.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/pingdotgg--t3os");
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
> const me = dv.page("Repos/pingdotgg--t3os");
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
| Forks | 106 |
| Open Issues | 51 |
| Issue 解決率 | 36% (29 closed) |
| 最後推送 | 2026-12-27 |
| 建立日期 | 2026-12-21 |
| 官方網站 | [Link](https://t3os.dev) |
| Repo 大小 | 762 KB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/pingdotgg/t3os) |
| Topics | `ai-agents` `autoinstall` `claude-code` `codex` `computer-use` `homelab` `mini-pc` `self-hosted` |

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Python" : 72
>     "Shell" : 27
>     "HTML" : 2
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@t3dotgg](https://github.com/t3dotgg) | 44 |
> | [@iamshadmantaqi](https://github.com/iamshadmantaqi) | 18 |
> | [@smaranz](https://github.com/smaranz) | 8 |
> | [@ohne-b](https://github.com/ohne-b) | 7 |
> | [@Gavin-Meng](https://github.com/Gavin-Meng) | 7 |

**最新版本**：v0.0.8 — Alpha Release 0.0.8 (2026-12-27)

> [!info]- Release Notes
> A small release that uses less CPU and memory. Screenshots, the cleanup of agent screens and
> idle agents all cost less now, and agents look at the limits of their own job before a large
> build. 14 of the 17 changes come from the community. Thank you!
> 
> ### On a box you already have
> 
> **agent-notes: agents check the limits of their job, and background jobs keep their variables**
> - Why: a build can run out of memory while the PC still has free RAM, because its job has a limit of
>   its own. The notes now say how to see it. And systemd replaced `${VAR}` in a `bash -c '...'`
>   command before Bash saw it, so a background job got an empty value
> - Do: install `/etc/t3os/AGENTS.md`, then run `sudo t3os-desktop-setup` to give Codex the new text
> - Restarts: nothing (only new agent sessions read it)
> - Check: `grep -c -e 'EffectiveMemoryMax' -e '--expand-environment=no' /etc/t3os/AGENTS.md /etc/codex/managed_config.toml`
>   prints a number above 0 for both files
> 
> **desktop-tools: a screenshot takes less than half the CPU time, and idle agents use less memory**
> - Why: the strongest PNG compression took more time than the rest of the screenshot. And the
>   desktop server of each agent, which stays open, used 1.4 MB for a library that it does not need
> - Do: install `/usr/local/lib/t3os/desktop_mcp.py`
> - Restarts: nothing (only new agent sessions pick up the change)
> - Check: `grep -c -e 'png:compression-level=1' -e 'os.urandom(4)' /usr/local/lib/t3os/desktop_mcp.py`
>   prints `2`
> 
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-27 ~ 2026-12-27）
> **活躍天數** 1 天 · **最新 commit** docs: release 0.0.8 (#206)

## README 摘錄

> [!info]- 展開查看原文 README
> > [!WARNING]
> > This is an early alpha release. Use with caution. I'm sorry in advance for all the issues 🙃
> 
> 
> ## What it does to the PC
> 
> - **It erases the disk.** t3os cannot bring back your old system or files. Never use the
>   USB stick to update. It erases the PC again.
> - **It gives agents full control.** They can install programs and change every
>   setting. `sudo` needs no password.
> - **It stays awake,** and it restarts by itself after a crash.
> - **It lets you in over SSH, with your key only.** A firewall refuses other new
>   connections from the internet. Your own network can open what an agent starts. The
>   disk is not encrypted. Read [Security](docs/security.md).
> - **It counts itself once.** After the install, the PC sends us one anonymous "install
>   completed" ping. [See all of it, or turn it off](docs/security.md#what-t3os-sends).
> 
> It installs normal Ubuntu 26.04 Server with Claude Code, Codex, [T3 Code](https://t3.codes)
> and the settings that agents need. It is not a new Linux distribution.
> 
> 
> ## t3os is not for you.
> 
> It's not for me either. t3os was built for your agents.
> 
> If you only have one computer, you should not use t3os. If you plan to actually open and
> look at the computer that you install this operating system on, you should not use t3os. If
> you want something well maintained externally and reliable, you should not use t3os.
> 
> If you want an actual OS, t3os is not for you. It's literally just a bunch of hacks on top of
> Ubuntu 26.04.
> 
> If you find yourself frustrated that your agents don't have what they need, that they waste
> tokens calling syntaxes that your Mac doesn't support, that they hit permissions errors on
> everything you want to do, that they're unable to take a screenshot to show you what work
> they're doing, that multiple threads often step on each other and cause problems when you
> work in parallel, that your resources aren't being utilized properly because of random
> permission systems that are wasting half of your CPU, that you know your machine could do
> more for your agents and it isn't. If any of that is true, you should give t3os a shot.
> 
> To put it simply, t3os is a headless operating system for you. Every image is created based
> on your needs and expectations, and once flashed on a machine, that box is effectively now
> subordinated into your fleet. If you have an old computer sitting around that could be
> running agents, t3os is designed to be the best possible solution for those agents to run,
> assuming you never plan on using the computer for other things.
> 
> I personally already run this operating system on half a dozen machines, and it has reduced
> the machine-caused errors that my agents see in my day-to-day work by about 70% compared to
> my Macs. Generally speaking, if the agent wants it, it's already there, and if it isn't, it
> will be able to install it as it needs.
> 
> No more SSHing in just to type a sudo password. No more clicking 100 permission error flows
> so that your agent can open a browser. It all kind of just works as long as your agent is
> the one doing it.
> 
> \- [theo](https://x.com/theo)
> 
> 
> # "The Slop Line"
> 
> Everything below this was written by my LLMs, not me.
> 
> 
> ## Start
> 
> **This erases the spare PC.** Open a coding agent on your own computer: T3 Code, Claude Code or
> Codex. Paste this:
> 
> ```text
> Set up t3os for me. Run this command, then follow ~/t3os/setup/PLAYBOOK.md:
> curl -fsSL -o ~/t3os.tar.gz https://github.com/pingdotgg/t3os/releases/latest/download/t3os.tar.gz && mkdir ~/t3os && tar xzf ~/t3os.tar.gz -C ~ && rm ~/t3os.tar.gz
> If ~/t3os already exists, use that folder.
> ```
> 
> The agent looks at how your computer is set up and shows you one short plan. Say "go", and
> it makes the stick, tells you what to press on the PC, and connects everything. Plan 30 to
> 60 minutes. Most of that is waiting.
> 
> The agent needs permission to run commands on your computer. The plan names
> each drive that it erases, and has a table of what gets copied to the PC. You can read
> [the playbook](setup/PLAYBOOK.md) first.
> 
> No agent? [Set it up by hand](docs/setup-by-hand.md).
> 
> After that, [daily use](docs/daily-use.md) says how to give it work, watch an agent, update
> the PC and [remove t3os](docs/daily-use.md#remove-t3os). [Why agents need this](docs/why.md)
> has the longer story.
> 
> 
> ## What you need
> 
> - A spare PC with a 64-bit Intel or AMD processor, 8 GB of RAM and 128 GB of disk.
>   256 GB or more is better.
> - A USB drive of 8 GB or more. It gets erased too.
> - A Mac or Linux computer with about 10 GB free, to make the stick. Windows may work
>   through WSL2, but nobody has tried it on a real PC.
> - An Ethernet cable for the first start, if you can. Wi-Fi also works.
> - A Claude or ChatGPT account, or an API key
> - Optional: [Tailscale](https://tailscale.com), to reach the PC from anywhere
> 
> No spare PC yet? [Try it in a virtual machine](docs/setup-by-hand.md#try-it-in-a-virtual-machine).
> 
> 
> ## Status and limits
> 
> **This is Alpha Release 0.0.8.** It is early, and things will break.
> 
> Checked on 2026-12-26.
> 
> **Tested:** the full install test passes in virtual machines (smallest: 8 GB of RAM and
> a 64 GB disk). 0.0.2 was installed on one real PC by
> an early tester, and several more installs have finished since then. 0.0.1 was installed over Wi-Fi on a Minisforum mini PC (AMD Ryzen 7 255); its first
> start took 10 minutes with no failed steps. Three more mini PCs (AMD Ryzen, Intel Core
> Ultra) and two servers run versions from before 0.0.1.
> 
> **Not tested:** laptops, older PCs, Intel Macs.
> 
> **Does not work:** ARM processors.
> 
> - **t3os updates only with your yes.** An agent tells you about a new release and
>   [updates the PC](docs/daily-use.md#updates) if you agree. The disk layout stays.
> - **No rollback.** An update saves the files that it changes. If an agent breaks the
>   system, you repair it or install again.
> - **No backup.** Push your work to Git. Everything else is on one disk.
> - **No VPS.** The installer needs a network that gives out addresses (DHCP). Many rented
>   servers do not have one, and then the first start waits forever.
> - **The firewall trusts your own network.** People in the same office or house can open a
>   server that an agent starts. [Open a port or turn it off](docs/security.md#the-firewall)
> - **No disk encryption.** Whoever takes the PC can read the logins on it.
> - **One disk.** The installer picks the largest internal SSD. It never picks a USB drive.
>   Disconnect all other disks. ERASE does not start while there is more than one. Before
>   you connect an old one again, read
>   [this catch](#the-pc-does-not-start-with-a-disk-from-an-older-ubuntu).
> - **Wi-Fi needs a normal password.** Networks with a login page do not work.
> - **First boot downloads the newest version of each tool.** If one download fails,
>   the PC says so on its screen.
> 
> Some Wi-Fi and graphics cards have problems. Read [Known catches](#known-catches)
> before you choose a PC.
> 
> 
> ## Help
> 
> Open an [issue](https://github.com/pingdotgg/t3os/issues). Say which PC you have and
> what its screen shows. In `~/t3os` on your own computer, run
> `bin/t3os-doctor --share t3os` and add what it prints. It hides names and addresses.
> Report security problems [in private](SECURITY.md).
> 
> An agent on the PC can also write the report: ask it to "report this to t3os". It
> shows you the text, and sends it to us [in private](docs/security.md#what-t3os-sends)
> when you say yes. We cannot answer those.
> 
> 
> ## Known catches
> 
> Problems that we know about, with checks and commands. **You can point your agent
> here.** The commands run on the PC, for example after `ssh t3os`. We tested them in a
> virtual machine on 2026-12-20. Where no real hardware was tested, the text says so.
> 
> 
> ### MediaTek MT7925 (RZ717) Wi-Fi crashes the PC
> 
> - **You see:** the PC restarts by itself. Its screen and SSH then show
>   `ERROR: kernel ... has a problem on this machine`.
> - **Check the card:** `lspci -nn | grep -iE '14c3:(7925|0717)'` prints a line.
> - **Check the crash:** `sudo grep -rl mt7925_mac_sta_poll /var/lib/systemd/pstore` prin

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[21ar--open-ui|21ar/open-ui]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[51bodila--101-percent-of-astra-6.3|51bodila/101-percent-of-astra-6.3]] · [[51bodila--all-uncensored-ai|51bodila/all-uncensored-ai]]

[GitHub](https://github.com/pingdotgg/t3os) · [官方網站](https://t3os.dev)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "pingdotgg--t3os"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Python" AND file.name != "pingdotgg--t3os" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W53" AND file.name != "pingdotgg--t3os"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/pingdotgg--t3os");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "pingdotgg--t3os" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "pingdotgg" AND file.name != "pingdotgg--t3os"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/pingdotgg--t3os");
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
> const me = dv.page("Repos/pingdotgg--t3os");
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
> const me = dv.page("Repos/pingdotgg--t3os");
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
> const me = dv.page("Repos/pingdotgg--t3os");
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
> const me = dv.page("Repos/pingdotgg--t3os");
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

> **2026-12-27** — 首次收錄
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

- [[2026-12-27|2026-12-27]] — 首次收錄，1.4k stars
