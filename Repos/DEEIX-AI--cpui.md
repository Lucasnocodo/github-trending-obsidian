---
repo: DEEIX-AI/cpui
url: https://github.com/DEEIX-AI/cpui
owner: DEEIX-AI
owner_type: Organization
language: Rust
license: Apache-2.0
description: "Native desktop apps in Rust, rendered on the CPU."
homepage: "https://cpui.io"
stars: 1103
stars_per_day: 184
forks: 58
open_issues: 12
created: 2026-11-28
pushed_at: 2026-12-05
first_seen: 2026-12-05
week: "2026-W49"
month: "2026-12"
category: "Other"
subcategory: ""
release_tag: "v0.1.3"
install_complexity: "unknown"
status: to-review
my_rating: 0
score_confidence: 0
score_interest: 0
score_risk: 0
last_reviewed: 2026-12-05
use_case: ""
priority: medium
ring: assess
discovered_via: "GitHub Trending"
appearances: 1
next_review: "2026-12-12"
contributor_count: 5
engagement: "low"
issue_close_rate: 84
repo_size_kb: 2893
readme_length: 6421
bus_factor: 1
last_release_days: 2
release_cadence: "weekly"
verdict: ""
ring_history: "assess@2026-12-05"
star_history: "2026-12-05:1103"
tags:
  - github
  - "category/other"
  - "lang/rust"
  - org
  - "topic/cpui"
  - "topic/framework"
  - "topic/gui"
  - "topic/icons"
  - "topic/immediate_mode"
aliases:
  - "cpui"
  - "DEEIX-AI/cpui"
---

# cpui

**1.1k** stars · **184** stars/天 · 建立 6 天前 · Rust · Apache-2.0

```dataviewjs
const me = dv.page("Repos/DEEIX-AI--cpui");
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

`ORG` `v0.1.3`

`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`

> [!summary] 一句話摘要
> Native desktop apps in Rust, rendered on the CPU.

## 專案簡介

Native desktop apps in Rust, rendered on the CPU.

## 健康度儀表板

> [!abstract]- 專案健康度綜合評估
> ```dataviewjs
> const me = dv.page("Repos/DEEIX-AI--cpui");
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
> const me = dv.page("Repos/DEEIX-AI--cpui");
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
| Forks | 58 |
| Open Issues | 12 |
| Issue 解決率 | 84% (64 closed) |
| 最後推送 | 2026-12-05 |
| 建立日期 | 2026-11-28 |
| 官方網站 | [Link](https://cpui.io) |
| Repo 大小 | 2.8 MB |
| OpenSSF Scorecard | [查看](https://scorecard.dev/viewer/?uri=github.com/DEEIX-AI/cpui) |
| Topics | `cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui` |

> [!info]- 主要依賴
> `Cargo.toml` 中的核心套件：
> `resolver` `members` `version` `edition` `rust-version` `publish` `license` `repository` `homepage` `authors` `cpui` `cpui-render` `cpui-icons` `cpui-notify` `winit`

> [!info]- 主要貢獻者
> | 貢獻者 | Commits |
> | --- | --- |
> | [@chenyme](https://github.com/chenyme) | 63 |
> | [@CPU-JIA](https://github.com/CPU-JIA) | 19 |
> | [@richerfu](https://github.com/richerfu) | 7 |
> | [@fu050409](https://github.com/fu050409) | 5 |
> | [@NeverKnowsTomorrow](https://github.com/NeverKnowsTomorrow) | 4 |

**最新版本**：v0.1.3 — CPUI 0.1.3 (2026-12-03)

> [!info]- Release Notes
> System notifications, bringing windows forward with badges and attention requests, rich text paragraphs, scroll areas that stay at their end, integrated title bars on macOS, custom areas that take focus and text, macOS text at the width the system draws it, and keys and assistive technology requests handled in the order they arrive.
> 
> ### Added
> 
> - The new `cpui-notify` crate shows system notifications on macOS, iOS, Windows and Linux, replaces or removes them by key, and reports which one the user clicked. (#78)
> - `Ui::focus_window` brings a window to the front, `Ui::request_attention` asks for the user's attention with a bouncing Dock icon or a flashing taskbar button, and `Ui::set_badge` shows a count on the application's icon. (#77)
> - `Ui::rich_text` lays out one paragraph of bold, italic, inline code, colored text, links and tags that wraps, selects and copies as one text, with links and tags reachable by keyboard and screen readers and reporting the key they were given when clicked. (#76)
> - `.stick_to_end()` keeps a scroll area or list at its end while it is there, so new lines stay in view as in a chat or a log, and `Ui::is_scrolled_to_end` and `Ui::scroll_to_end` read and set that. (#75)
> - `Options::integrated_title_bar` extends the content of a macOS window into its title bar, `Ui::title_bar_insets` keeps controls clear of the window buttons, and `drag_window` on a container moves the window by its empty space. (#71)
> ...（完整內容見 GitHub）

## 開發動態

> [!abstract] 最近 10 次 commit（2026-12-05 ~ 2026-12-05）
> **活躍天數** 1 天 · **最新 commit** fix: average images drawn smaller once per size (#159)

## 熱門議題

> [!question]- 社群最關注的問題
> | # | Issue | Reactions | Comments |
> | --- | --- | --- | --- |
> | [#203](https://github.com/DEEIX-AI/cpui/issues/203) | A table can activate a different record after its selected r | 0 | 0 |
> | [#199](https://github.com/DEEIX-AI/cpui/issues/199) | Top toasts overlap a title bar drawn inside the window | 0 | 0 |
> | [#198](https://github.com/DEEIX-AI/cpui/issues/198) | Hover card: rich content shown while the pointer rests on a  | 0 | 0 |
> | [#197](https://github.com/DEEIX-AI/cpui/issues/197) | Redraw after a delay without repainting every frame | 0 | 0 |
> | [#184](https://github.com/DEEIX-AI/cpui/issues/184) | Add cpui for hyuskui support `enhancement` | 0 | 0 |

## README 摘錄

> [!info]- 展開查看原文 README
> CPUI
>   Native desktop apps in Rust, rendered on the CPU.
>   
>     Website ·
>     Documentation ·
>     Components ·
>     简体中文
>   
>   
>     
>     
>     
>   
> 
> CPUI is a native UI framework for Rust desktop applications. It renders entirely on the CPU, requires no GPU, and an 800×600 window uses only 27 MB of memory.
> 
>   
>   
> 
> > **CPUI 0.1 is the first release series.** Support for each platform is listed under [Platforms](#platforms).
> 
> ## Features
> 
> - **Native.** Applications compile to machine code, with no browser or script runtime. Windows, input methods, the clipboard, file dialogs and accessibility use the operating system's own interfaces.
> - **Lightweight.** An idle 800×600 window uses 27 MB of memory. The `hello` example builds to a 2 MB executable and opens its window within 100 ms on macOS.
> - **Fast.** An idle window draws nothing, and a change redraws only the affected region. A full 800×600 frame takes about 0.1 ms; scrolling a 100,000-row list takes about 0.2 ms per frame. See [Performance](https://cpui.io/guides/performance/).
> - **Immediate mode.** The interface is a function of the application's state. Widgets return their results where they are called, so `if ui.button("Save").clicked()` is a complete click handler, and application data never needs to be synchronized with the interface.
> - **Chained styling.** Layout and appearance are set with chained methods such as `.p(24).gap(12)`. A theme is a set of named colors and sizes, with light and dark variants and five gray scales.
> - **40+ UI widgets**, including sortable tables with multiple selection, trees, virtual lists, searchable selects, date and color pickers, dialogs, sheets, menus and toasts.
> 
> ## Quick start
> 
> ```toml
> [dependencies]
> cpui = "0.1.3"
> ```
> 
> ```rust
> use cpui::{App, Options, Ui};
> 
> #[derive(Default)]
> struct Counter {
>     count: u32,
>     name: String,
> }
> 
> impl App for Counter {
>     fn ui(&mut self, ui: &mut Ui) {
>         ui.column().p(24).gap(12).children(|ui| {
>             ui.heading(format_args!("Clicked {} times", self.count));
>             if ui.button("Click").primary().clicked() {
>                 self.count += 1;
>             }
>             ui.text_input(&mut self.name).placeholder("Name");
>             ui.progress((f64::from(self.count) / 10.0).min(1.0)).w(200);
>         });
>     }
> }
> 
> fn main() -> Result {
>     cpui::run(Options::default(), Counter::default())
> }
> ```
> 
> [Getting started](https://cpui.io/guides/guide/) builds a first application step by step.
> 
> ## Widgets
> 
> | Group | Widgets |
> |---|---|
> | Text and display | Text, Icon, Image, Avatar, Badge, Alert, Kbd, Skeleton, Spinner, Progress, Empty |
> | Inputs and controls | Button, Toggle, Toggle Group, Checkbox, Radio, Switch, Slider, Range Slider, Color Picker, Number Input, Text Input, Textarea, Select, Combobox, Date Picker, Calendar, Tabs, Sidebar Item, Collapsible, Accordion |
> | Forms | Field, Form |
> | Data | List, Table, Tree |
> | Popups and menus | Popover, Dialog, Sheet, Drawer, Alert Dialog, Dropdown Menu, Context Menu, Menu Bar, Toast, Tooltip |
> | Layout | Row, Column, Flow, Grid, Stack, Available Width, Container, Card, Resizable, Scroll, Overlay, Separator, Spacer |
> | Custom drawing | Canvas, Custom |
> 
> Each widget is shown live, with its code and options, at [cpui.io/components](https://cpui.io/components/). On the desktop, run the `catalog` example.
> 
> The built-in icons are browsable at [cpui.io/icons](https://cpui.io/icons/). They are also published on their own as [`cpui-icons`](crates/cpui-icons), a crate with no dependencies that provides each icon as geometry or SVG for use with any renderer.
> 
> ## Documentation
> 
> The full documentation is published at [cpui.io](https://cpui.io).
> 
> Guides:
> 
> - [Getting started](https://cpui.io/guides/guide/)
> - [Layout](https://cpui.io/guides/layout/)
> - [Theming](https://cpui.io/guides/theming/)
> - [Internationalization](https://cpui.io/guides/i18n/)
> - [Custom widgets](https://cpui.io/guides/widgets/)
> - [Packaging and distribution](https://cpui.io/guides/distribution/)
> 
> Project:
> 
> - [Design](https://cpui.io/guides/design/): goals, the frame model and API principles
> - [Performance](https://cpui.io/guides/performance/): performance budgets and comparisons
> - [Roadmap](https://cpui.io/guides/roadmap/): platform support and planned work
> - [Versioning](https://cpui.io/guides/versioning/): compatibility guarantees
> - [Changelog](CHANGELOG.md)
> 
> ## Examples
> 
> ```bash
> cargo run --release -p cpui --example hello    # text, buttons, a checkbox and an input
> cargo run --release -p cpui --example gallery  # every widget, adapting to the width
> cargo run --release -p cpui --example catalog  # the widget catalog, one widget per row
> cargo run --release -p cpui --example list     # a virtual list of 100,000 rows
> cargo run --release -p cpui --example canvas   # canvas animation
> cargo run --release -p cpui --example icons    # every built-in icon, searchable
> cargo run --release -p cpui --example theme    # appearance, accent, font size, radius, density
> cargo run --release -p cpui --example windows  # several windows sharing one application
> ```
> 
> ## Platforms
> 
> | Platform | Minimum | Status |
> |---|---|---|
> | macOS | 13 | Verified |
> | Windows | 10 | Verified |
> | Linux | glibc 2.28 | Verified |
> | iOS | 16 | Experimental; verified in the simulator |
> | Android | 8 (API 26) | Experimental; verified in the emulator |
> 
> See the [roadmap](https://cpui.io/guides/roadmap/) for details.
> 
> ## Contributing
> 
> Contributions are welcome. [`CONTRIBUTING.md`](.github/CONTRIBUTING.md) covers the development setup, required checks and conventions. All participants are expected to follow the [code of conduct](.github/CODE_OF_CONDUCT.md). Security issues are reported as described in [`SECURITY.md`](.github/SECURITY.md).
> 
> ## Acknowledgements
> 
> CPUI would not have been possible without these projects:
> 
> - [GPUI](https://www.gpui.rs)
> - [shadcn/ui](https://ui.shadcn.com)
> - [SwiftUI](https://developer.apple.com/swiftui/)
> - [Tailwind CSS](https://tailwindcss.com)
> - [swash](https://github.com/dfrg/swash), [winit](https://github.com/rust-windowing/winit), [softbuffer](https://github.com/rust-windowing/softbuffer) and [AccessKit](https://accesskit.dev).
> 
> ## Friends
> 
> - [Winc](https://winc.si)
> - [DEEIX AI](https://deeix.com)
> - [LINUX DO](https://linux.do)
> 
> ## License
> 
> Licensed under the [Apache License 2.0](LICENSE). The renderer was split out from [Winc](https://github.com/DEEIX-AI/Winc); see [`NOTICE`](NOTICE).

## 延伸閱讀

相關專案：[[0xwilliamortiz--claude-red|0xwilliamortiz/claude-red]] · [[0xwilliamortiz--openclaude-improved|0xwilliamortiz/openclaude-improved]] · [[0xwilliamortiz--ponytail-improved|0xwilliamortiz/ponytail-improved]] · [[2akouwu--reverify|2akouwu/reverify]] · [[4lwayz--portwatch-vi|4lwayz/portwatch-vi]] · [[852wa--JIZURA|852wa/JIZURA]] · [[AFK-surf--xnulinux|AFK-surf/xnulinux]] · [[ARahim3--DigUp|ARahim3/DigUp]]

[GitHub](https://github.com/DEEIX-AI/cpui) · [官方網站](https://cpui.io)

## 相關收錄

> [!note]- 同分類的其他專案
> ```dataview
> TABLE stars, install_complexity AS "難度", status
> FROM "Repos"
> WHERE category = "Other" AND file.name != "DEEIX-AI--cpui"
> SORT stars DESC
> LIMIT 8
> ```

> [!note]- 同語言的熱門專案
> ```dataview
> TABLE stars_per_day AS "Stars/天", category AS "分類", use_case AS "用途"
> FROM "Repos"
> WHERE language = "Rust" AND file.name != "DEEIX-AI--cpui" AND status != "archived"
> SORT stars_per_day DESC
> LIMIT 5
> ```

> [!note]- 同週收錄
> ```dataview
> TABLE category AS "分類", stars, stars_per_day AS "stars/天"
> FROM "Repos"
> WHERE week = "2026-W49" AND file.name != "DEEIX-AI--cpui"
> SORT stars DESC
> ```

> [!note]- Ring 更高的同類競品
> ```dataviewjs
> const me = dv.page("Repos/DEEIX-AI--cpui");
> if (me) {
>   const ringOrder = { hold: 0, assess: 1, trial: 2, adopt: 3 };
>   const myRing = ringOrder[me.ring] || 0;
>   const better = dv.pages('"Repos"')
>     .where(p => p.file.name !== "DEEIX-AI--cpui" && p.category === me.category && (ringOrder[p.ring] || 0) > myRing)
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
> WHERE owner = "DEEIX-AI" AND file.name != "DEEIX-AI--cpui"
> SORT stars DESC
> ```

## Vault 排名

> [!abstract]- 這個專案在 vault 中的相對位置
> ```dataviewjs
> const me = dv.page("Repos/DEEIX-AI--cpui");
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
> const me = dv.page("Repos/DEEIX-AI--cpui");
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
> const me = dv.page("Repos/DEEIX-AI--cpui");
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
> const me = dv.page("Repos/DEEIX-AI--cpui");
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
> const me = dv.page("Repos/DEEIX-AI--cpui");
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

- [[2026-12-05|2026-12-05]] — 首次收錄，1.1k stars
