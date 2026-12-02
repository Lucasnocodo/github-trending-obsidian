---
repo: sol1560/Captae
url: https://github.com/sol1560/Captae
owner: sol1560
owner_type: User
language: Rust
license: AGPL-3.0
description: "Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants"
homepage: ""
stars: 1769
stars_per_day: 295
forks: 224
open_issues: 0
created: 2026-11-26
pushed_at: 2026-12-02
first_seen: 2026-12-02
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.5.0"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-02
use_case: ""
priority: high
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-05"
contributor_count: 4
engagement: "medium"
issue_close_rate: 100
repo_size_kb: 14901
readme_length: 9676
bus_factor: 1
last_release_days: 0
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-02"
star_history: "2026-12-02:1769"
tags:
  - github
  - "category/other"
  - "lang/rust"
  - "topic/browser_extension"
  - "topic/downloader"
  - "topic/mcp"
  - "topic/media_library"
  - "topic/rust"
aliases:
  - "Captae"
  - "sol1560/Captae"
---

# Captae

**1.8k** stars · **295** stars/天 · 建立 6 天前 · Rust · AGPL-3.0

```dataviewjs
const me = dv.page("Repos/sol1560--Captae");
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

`v0.5.0`

`browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp`

> [!summary] 一句話摘要
> Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

## 專案簡介

Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/sol1560--Captae");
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
> const me = dv.page("Repos/sol1560--Captae");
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
| Forks | 224 |
| Open Issues | 0 |
| Issue 解決率 | 100% (4 closed) |
| 最後推送 | 2026-12-02 |
| 建立日期 | 2026-11-26 |
| Repo 大小 | 14.6 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/sol1560/Captae) |
| Topics | `browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp` |

> [!info]- 主要依賴
> `Cargo.toml` 中的核心套件：
> `resolver` `members` `version` `edition` `license` `repository` `anyhow` `thiserror` `serde` `serde_json` `tokio` `tracing` `tracing-subscriber` `strip` `inherits`

> [!info]- 語言組成
> ```mermaid
> pie title 語言組成
>     "Rust" : 43
>     "TypeScript" : 26
>     "Kotlin" : 10
>     "JavaScript" : 8
>     "Swift" : 5
>     "CSS" : 4
>     "Shell" : 3
>     "Python" : 1
>     "PowerShell" : 1
> ```

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@sol1560](https://github.com/sol1560) | 101 |
> | [@QingJ01](https://github.com/QingJ01) | 2 |
> | [@iF2007](https://github.com/iF2007) | 1 |
> | [@liuxiaoyusky](https://github.com/liuxiaoyusky) | 1 |

**最新版本**：v0.5.0 — Captae 0.5.0 (2026-12-02)

> [!info]- Release Notes
> Captae 0.5.0：订阅频道和播客、按台词搜素材并剪出那一句、桌面端下小红书和抖音图集（实况照片）、微信视频号、拖进来和复制出去、双语字幕、显卡加速；烧进画面的中日韩字幕不再是方框，更新前后都看得到这一版有什么。
> 
> Captae 0.5.0: subscribe to channels and podcasts, search your library by spoken lines and cut out that line, download RedNote and Douyin photo posts (with Live Photos) in the app, WeChat Channels, drag in and copy out, bilingual subtitles and graphics-card encoding. Burned-in Chinese, Japanese and Korean subtitles no longer show up as boxes, and you can see what's new before and after updating.
> 
> ## 从 0.4.0 升级 / Upgrading from 0.4.0
> 
> - 装着 0.3.0、0.4.0 的，Captae 会自己下载这一版，点「重新打开」就装好（设置 › 关于 Captae 里也能马上检查）。更新完第一次打开会列出这一版有什么。从 0.5.0 往后，更新之前也能看到新版本的说明（0.4.0 还不认这种说明，所以这一次更新前只显示版本号）。
> - 素材库会自动加上逐句字幕和订阅要用的表，旧的素材、设置都在。已经有 .srt 字幕的素材，打开素材库以后会在后台读进逐句字幕（不联网、不跑语音识别）。
> - If you have 0.3.0 or 0.4.0, Captae downloads this version by itself; click Relaunch to install it (or check now in Settings › About Captae). The first time it opens after updating, it lists what's new. From 0.5.0 on you can also read the notes before updating (0.4.0 doesn't understand them yet, so this time it shows only the version number before you update).
> - Your library gets the tables for line-by-line subtitles and subscriptions automatically; existing items and settings stay. Items that already have .srt subtitles are read into line-by-line subtitles in the background after you open the library (no network, no speech recognition).
> 
> ## 新功能 / What's new
> 
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-02 ~ 2026-12-02）
> **活躍天數** 1 天 · **最新 commit** HANDOFF：写上 0.5.0 发布和发布后三台从 0.4.0 真更新的结果

## README 摘錄

> [!info]- 展開查看原文 README
> # Captae
> 
> 简体中文 |Read english version here: [English](README.en.md)
> 
> A local media downloader and manager for macOS, Windows, and Linux. Paste a link, or click "Download" next to a video in your browser, and Captae picks the quality, downloads it, saves it as a file that's easy to work with, and adds it to a media library you can search by subtitles.
> 
> AI assistants like Claude and Cursor can also use it through MCP to download videos, find footage, and transcribe it. All your files, media, and login sessions stay on your own computer. Open source, licensed under AGPL-3.0.
> 
> macOS、Windows、Linux 上的本地媒体下载和管理工具。粘贴一个链接，或者在浏览器里点视频旁边的「下载」，Captae 挑好清晰度、下载、存成好用的文件，放进能搜字幕的素材库；
> Claude、Cursor 这些 AI 助手也能通过 MCP 让它下载、找素材、转文字。所有文件、素材和登录状态都只在你自己的电脑上。开源，AGPL-3.0 许可。
> 
> 
> ## 能做什么
> 
> - **下载**：YouTube、B 站、X、抖音 / TikTok、Instagram 等网站的视频和音频（网页交给 yt-dlp），M3U8（HLS）流和媒体直链。
>   下载前能看每一档清晰度多大；播放列表、多视频帖子、B 站分 P 可以挑着下；可以只下视频里的一段（输入框的「+」›「只下一段…」）；正在直播的可以「从现在开始录」，录够了「停止并保存」。
> - **要登录的也能下**：在 Captae 自带的登录窗口里登录一次，或者用浏览器插件带上浏览器里的登录状态（见下面「登录」）。
> - **说清楚为什么下不了**：要登录、要验证、地区限制、被网络拦截、视频已删除、受 DRM 保护……每种都有对应的说法和下一步按钮，不是一句笼统的「失败」。
> - **素材库**：下好的文件自动入库，按标题、标签和字幕里的话搜；搜到字幕里的某句话时列出是哪一句、第几秒，点一下从那一秒开始播，也能剪出这一句、把几句拼成一段；转换格式（MP4、WebM、MOV、ProRes、MP3、FLAC……）、精确剪辑、拼接、换音轨、生成和烧录字幕（翻译以后可以原文、译文都留着，做成双语字幕）、在访达中显示；重新编码时用显卡加速，显卡编不了自动换回普通编码。
>   本机的视频、声音、图片（或者装着它们的文件夹）直接拖进窗口就放进素材库，文件留在原来的位置；「复制文件」以后能粘贴到访达或剪辑软件里。
>   可以用你自己的 AI 模型（DeepSeek、OpenAI、本地的 Ollama……，自己填密钥）按内容分好类、加标签，分好的类能改名、合并，新下载的自动放进去；发过去的只有标题、简介和来源，看不出内容时附上封面和字幕的开头一段（最多 300 字）。
> - **语音转文字**：没有字幕的视频在本机识别成字幕和文字稿（faster-whisper，声音不上传）。
> - **发给 AI**：把一个视频整理成文字稿 + 关键画面，放进剪贴板，贴进 AI 对话就能让它理解视频内容。
> - **复制了链接也能下**：复制了视频链接、1 分钟内打开 Captae，它在下载页问一句要不要下（复制的那一刻什么都不弹）；Captae 里也能直接粘贴。抖音、小红书、B 站这些 App「分享」复制出来的一段文字也认，只取里面的链接；一次粘几条链接，回车全部开始下载。在 macOS 和 Linux 上，从浏览器地址栏把链接拖进 Captae 也会开始下载（Windows 上请粘贴）。
> - **订阅频道**：订阅 YouTube、B 站的频道和播放列表、播客的 RSS，Captae 开着时每 6 小时查一次，有新视频时侧栏「订阅」旁边写几个；可以只提醒，也可以查到就自动下载。粘频道、播放列表的链接时也能顺手订阅。
> - **浏览器插件**：网页里的视频旁边出现下载按钮和清晰度菜单，右下角显示进度；工具栏面板列出这一页能下的视频、声音和图片，最近找到的也会出现在 Captae 的侧栏里。
>   YouTube、X、小红书、B 站、TikTok、抖音、Instagram、Facebook 上，「下载」按钮直接放进网站自己的那一排按钮里（点赞、分享旁边），信息流里每条帖子下的就是这条帖子的视频；
>   小红书图文和 X 的图片帖能直接下原图；Captae 里粘小红书图文笔记（要先在 Captae 里登录小红书）、抖音图集的链接也能下，实况图存成苹果的实况照片；有字幕的视频，菜单里能单独下字幕（SRT）。
> - **存网页**：在网页上点右键「把这个网页存下来」，或者插件面板里「存下 › 存成网页」，整个网页存成一个 .html，图片、字体、样式和视频当时的画面都在文件里，断网也能打开；Captae 开着就放进素材库。
> - **复刻整站**：右键「复刻整站…」，把网页（可以连同链接到的同站网页，最多 30 页）打开时的每个请求原样录下来放进素材库；以后打开时 Captae 在你的电脑上回放，原网站的脚本照样运行，能点能翻页，断网也行。
> - **用 AI 复刻成可改的工程**：电脑上装着 [magpie](https://github.com/yetone/magpie) 时，可以让 magpie 里的模型照复刻下来的网页写一份干净的 HTML / CSS 工程，写好以后和原网页截图对照、差得多就再改（最多 3 轮）。用的是 magpie 里的模型额度。
> - **AI 助手**：MCP 服务器提供下载、转换、字幕、剪辑、拼接、查素材库、搜字幕里的话、给素材分类、预设、发给 AI 等工具；还有几个看视频用的提示词模板（镜头和画面、结构、要点和金句、能剪出来的片段），由你自己的 AI 来跑。你可以整个关掉，或者只开放一部分，每次调用都有记录。
> - **多种语言**：界面、提示和命令行支持简体中文、English、繁體中文、日本語、한국어、Deutsch、Español、Français，默认跟随系统，设置里可以换。
> 
> | | |
> |---|---|
> |  |  |
> |  |  |
> 
> 
> ## 只下一段
> 
> - 下载页输入框左下角的「+」›「只下一段…」，填开始和结束时间（写 `1:23` 或秒数，结束不填就下到最后）。默认按关键帧快速截，开头可能早一点；打开「精确剪切」精确到帧，要重新编码，慢一些。
> - 网页视频（YouTube、B 站等）只下这一段，不用整个下完；直链和 M3U8 没法只下一段，先整个下完再截出这一段，只留片段。文件名和素材库里的标题后面带着时间段。
> - 只下了一段的不算这个视频「下载过了」：插件上的下载按钮照旧，「发给 AI」也不会拿这一段当整个视频。
> - AI 助手：`download` 的 `start`、`end`、`precise`。命令行：`captae download  --section 1:23-4:56 [--precise]`。
> - 已经下好的视频，用素材库的「剪辑」截一段。
> 
> 
> ## 录直播
> 
> - 读到正在直播的链接（含电台流）时，Captae 会说「这是正在进行的直播」，点「从现在开始录」才开始录。录制中在下载页、浏览器插件网页上的卡片、插件工具栏面板里都能点「停止并保存」，
>   录到的部分整理成能播放的文件放进素材库；「取消录制」会删掉录到的，要先确认一次。直播自己结束了也会自动保存。
> - 录过的直播链接不算「下载过了」：直播频道的链接每次录到的是不同的内容，插件按钮、清晰度菜单、工具栏面板都不会说「下载过了」。
> - AI 助手让 Captae 录直播时，默认最多录 10 分钟（它可以说要录多久，最多 180 分钟），录满自动停止并保存；你也可以随时在 Captae 里提前「停止并保存」。
> - 命令行：`captae download  --record-live [--max-minutes N]`。不写 `--max-minutes` 就一直录；录制中按一次 Ctrl-C 停止并保存，再按一次直接退出——
>   没来得及整理的原始数据会留着，命令行会告诉你在哪，7 天后自动删掉。
> - Captae 在录制中途退出了，下次打开时会把录到的部分整理好放进素材库，并提示一次放在哪。
> 
> 
> ## 连接 AI 助手
> 
> 在 Captae 的「AI 助手」页：
> 
> - **Claude Desktop、Cursor**：点「一键写入」，先给你看会改哪个配置文件、加什么，确认了才写；写好以后重启 AI 助手。
> - **Claude Code**：在终端里运行页面上那一行，形如 `claude mcp add captae -- /Applications/Captae.app/Contents/MacOS/captae mcp --stdio`。
> - **其他支持 MCP 的 AI 助手**：MCP 命令是 `/Contents/MacOS/captae mcp --stdio`（Windows 是安装目录里的 `captae.exe`，Linux 是 `/usr/lib/Captae/captae`；stdio 方式）。支持 Skill 的，点「导出 Skill 文件」，放进它的 skills 文件夹（内容同 `skills/captae/SKILL.md`）。
> 
> 页面上可以整个关掉 AI 访问，或者单独关掉某个工具；高级模式打开后 AI 才能自己传 yt-dlp、aria2、ffmpeg 的参数。AI 助手看不到你的登录状态（cookie）；它让 Captae 下载时，和你自己下载一样会带上你在 Captae 里登录过的网站。它做过的每件事都记在「AI 最近做了什么」里。
> 
> 
> ## 支持范围
> 
> - 网页视频靠附带的 [yt-dlp](https://github.com/yt-dlp/yt-dlp)（安装包里自带，每天自动检查更新），覆盖上千个网站。网站改版以后 yt-dlp 可能暂时读不了，
>   Captae 会说「下载引擎暂时读不了这个网站」，引导你用浏览器插件在网页里下（插件直接拿网页里正在播放的媒体地址）。
> - yt-dlp 本来就不支持的网站、图片帖（Flickr、pixiv……）同样引导用插件；小红书图文、抖音图集在 Captae 里粘链接也能下。
> - **微信视频号**：粘分享出来的链接（`weixin.qq.com/sph/…`）能下，画质是分享预览用的那一档（常见 720p），不是原画。借你在 Captae 里登录的腾讯元宝来解析，元宝账号有被封的先例，建议登录一个不常用的号；第一次下之前 Captae 会把这些说清楚。视频是加密的，下完在你的电脑上解开。网页版的视频号地址不行。
> - **不做 DRM**：Netflix、Disney+、Spotify、Apple Music、各家视频网站的 VIP 内容这类受数字版权保护的，Captae 认出来就直接说不能下载，不会尝试绕过。会员内容没登录只能拿到试看片段时，也算失败、不入库。
> - 不自动识别或代填验证码：遇到人机验证，Captae 打开网页让你自己点。
> 
> **请只下载你有权下载的内容，遵守网站的服务条款和你所在地的法律。** Captae 是一个工具，怎么用由你负责。
> 
> 
> ## 下载
> 
> 到 [Releases](https://github.com/sol1560/Captae/releases/latest) 下载最新版：macOS 12 及以上（Apple Silicon）的 `.dmg`、Windows 10 / 11（x64）的 `-setup.exe`、Linux（x86_64）的 `.deb` 和 `.AppImage`。
> 同一个页面上有每个文件的 SHA256，以及附带的 GPL 程序（FFmpeg、aria2、yt-dlp）的源码包。
> 
> 界面有 8 种语言（简体中文、English、繁體中文、日本語、한국어、Deutsch、Español、Français）。简体中文以外的都是 AI 翻译的，还没请母语的人看过，
> 哪里读着别扭欢迎提 Issue 或 PR（写法见 `docs/I18N.md`）。
> 
> 
> ## 安装（macOS，Apple Silicon）
> 
> 1. 打开 `Captae__aarch64.dmg`，把 Captae 拖进 Applications（「应用程序」文件夹）。
> 2. 安装包用 Apple 的开发者证书签了名，经过 Apple 公证。第一次打开时系统会问一句「是从互联网下载的，确定要打开吗？」，点「打开」就行。
>    自己从源码打的包没有公证（见下面「开发」），第一次打开会被系统拦：到「系统设置 › 隐私与安全性」底部点「仍要打开」。
> 3. 下载、转换、加速要用的 yt-dlp、deno、ffmpeg、aria2 都在安装包里，不用另外装。
> 4. 语音转文字第一次用时在上手引导或设置里点「下载」（会装约 60 MB 的组件和约 480 MB 的识别模型，放在 Captae 的数据目录里）。
> 5. 从旧版升级：直接替换「应用程序」里的 Captae。素材库、标签、设置、没下完的任务都会保留。之后要退回旧版的话，素材库照常能用，
>    但在旧版里改过设置后，新版才有的几项（自动更新下载引擎、代理、也读取浏览器里的登录状态）会回到默认；
>    旧版的命令行或 AI 助手下载时，下载页里没下完的任务可能从列表里消失（下到一半的文件还在）。
> 
> 
> ## 安装（Windows 10 / 11，x64）
> 
> 1. 运行 `Captae__x64-setup.exe`。装给当前用户（默认 `%LOCALAPPDATA%\Captae`），不要管理员权限；电脑上没有 WebView2 时安装程序会自动下载。
> 2. 这一版安装程序没有代码签名，Windows 会弹「Windows 已保护你的电脑」：点「更多信息」再点「仍要运行」。
> 3. yt-dlp、deno、ffmpeg、aria2 都在安装包里。数据在 `%LOCALAPPDATA%\Captae\data`，下载默认存到「视频 › Captae」。
> 4. 卸载：「设置 › 应用」里卸载 Captae。默认留下数据（素材库、设置、登录状态），勾「删除应用程序数据」才一起删；下载的视频永远不删。
> 5. 「也读取浏览器里的登录状态」在 Windows 上只能读 Firefox：Chrome、Edge 等给登录信息加了只有它们自己能解开的加密。要登录的网站请在 Captae 里登录，或用浏览器插件带上登录状态。
> 
> 
> ## 安装（Linux，x86_64）
> 
> - **deb**（Ubuntu 22.04 及以上、Debian 12）：`sudo apt install ./Captae__amd64.deb`（会一起装上播放视频要的 GStreamer 组件）。程序在 `/usr/lib/Captae/`，应用菜单里有 Captae。
> - **AppImage**（其他发行版，glibc 2.35 及以上）：`chmod +x Captae__amd64.AppImage` 后直接运行。
> - 数据在 `~/.local/share/captae`，下载默认存到「视频 › Captae」（XDG 的视频目录）。
> - 读浏览器里的登录状态时，Chrome 系浏览器要系统的密钥环（GNOME Keyring / KWallet）解锁；Flatpak、Snap 版浏览器读不到。
> 
> 
> ## 更新
> 
> - 0.3.0 起 Captae 能在应用里更新自己：每天向 GitHub 查一次有没有新版本（只查版本号，不发送任何个人信息）。有新版本时在后台下载、核对签名，
>   侧栏会出现「更新到 x.y.z」，点「重新打开」就是新版；不点的话，下次退出 Captae 时装上。「设置 › 关于 Captae」里能手动检查更新，也能关掉「自动更新 Captae」（关掉以后照样每天查，只是要你自己点「下载并更新」）。
> - **0.2.0 不会自己更新**：从 [Releases](https://github.com/sol1560/Captae/releases/latest) 手动下载、装一次 0.3.0 或更新的版本，之后就能在应用里更新了。
> - macOS：要把 Captae 拖进「应用程序」文件夹再打开（在磁盘映像里直接打开的不能自动更新）。不是管理员的账号更新时系统会要管理员密码。
> - Windows：更新时会运行新版的安装程序，只显示一个进度条，装完自动打开。
> - Linux：deb 版点「重新打开」时系统会要密码（`pkexec`），所以退出时不自动装；AppImage 版直接换掉那个 `.AppImage` 文件（它所在的文件夹要能写）。
> - 浏览器插件跟着更新：Captae 更新以后，插件会自己从插件文件夹重新加载一次。插件是从别的文件夹装的话，工具栏面板会提示，到扩展程序页面点「重新加载」就行。
> 
> 
> ## 装浏览器插件
> 
> macOS 上支持 Chrome（含 Beta、Dev、Canary、Chrome for Testing）、Chromium、Edge（含 Beta、Dev、Canary）、Brave、Vivaldi、Opera、Opera GX、Arc、Aside，共 16 家；
> Windows 上支持 Chrome、Chromium、Edge 各渠道、Brave、Vivaldi、Opera、Opera GX、Arc；Linux 上支持 Chrome、Chromium、Edge、Brave、Vivaldi、Opera（Flatpak 版要按「浏览器插件」页的提示放宽一次沙盒，Snap 版 Chromium 多半连不上）。不支持 Firefox、Safari。
> 插件还没上架商店，要用开发者模式加载：
> 
> 1. 打开 Captae，到侧栏的「浏览器插件」页（或者上手引导第 2 页），选你用的浏览器，点「安装插件」：它会打开这个浏览器的扩展程序页，并在访达（Windows 是文件资源管理器，Linux 是文件管理器）里显示插件文件夹。
> 2. 在扩展程序页右上角打开「开发者模式」。
> 3. 点「加载已解压的扩展程序」，选中插件文件夹（macOS 是 `Captae.app/Contents/Resources/extension`，Windows 是安装目录里的 `extension`，Linux 的 deb 是 `/usr/l

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/sol1560/Captae)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "sol1560--Captae"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "sol1560--Captae" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "sol1560--Captae"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/sol1560--Captae");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "sol1560--Captae" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "sol1560" AND file.name != "sol1560--Captae"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/sol1560--Captae");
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
> const me = dv.page("Repos/sol1560--Captae");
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
> const me = dv.page("Repos/sol1560--Captae");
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
> const me = dv.page("Repos/sol1560--Captae");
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
> const me = dv.page("Repos/sol1560--Captae");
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

> **2026-12-02** — 首次收錄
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

- [[2026-12-02|2026-12-02]] — 首次收錄，1.8k stars
