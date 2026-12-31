# 网站拦截与专注防沉迷工具清单（Awesome Website Blockers）

[English](README.md) | **简体中文**

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

这是一份面向真实使用场景整理的**网站拦截插件、系统级防沉迷软件、屏蔽短视频规则与浏览器时间统计工具**开源清单。

网上搜「Chrome 防摸鱼插件」「屏蔽 B 站知乎」「网站拦截工具」，排在前面的大多是营销号复制粘贴的软文——不告诉你哪些插件免费版只能拦 3 个网站、哪些必须注册账号且按年收几百块订阅费、哪些点了两下就能关掉形同虚设。这份仓库按同一套客观维度，把业内主流工具的**平台支持、是否要注册账号、数据是否留在本地、防手贱强度、时间统计能力和真实收费模式**摊开对比，帮你少踩坑。

> **利益相关说明：** 清单中收录的 **WebSite Locker（小蓝锁）** 由本仓库维护者开发，文中已明确标注。所有竞品均按统一标准客观评价——如果你的核心诉求是「系统级强制锁死、换浏览器也绕不开」或「开源自定义正则规则」，下面会直接把 **Cold Turkey Blocker**、**SelfControl** 和 **LeechBlock NG** 排在最前面推荐。

---

| 官网首页 | 规则构建器 |
| :---: | :---: |

<p align="center">
</p>

## 目录

- [10 秒按场景选型](#10-秒按场景选型)
- [12 款主流工具横向对比](#12-款主流工具横向对比)
- [浏览器扩展类（精准按路径 / 额度拦截）](#浏览器扩展类精准按路径--额度拦截)
- [桌面系统级硬锁（防切换浏览器绕过）](#桌面系统级硬锁防切换浏览器绕过)
- [手机端与多端同步方案](#手机端与多端同步方案)
- [零插件方案：DNS / Hosts / 内容过滤](#零插件方案dns--hosts--内容过滤)
- [专注计时与时间记录搭档](#专注计时与时间记录搭档)
- [高频场景实操指南（英文原版详述 + 中文速查）](#高频场景实操指南)
- [国内高频站点屏蔽小贴士（B 站 / 知乎 / 微博 / 小红书 / 抖音网页版）](#国内高频站点屏蔽小贴士)
- [参与贡献](#参与贡献)

---

## 10 秒按场景选型

| 你的真实痛点 | 优先推荐 | 为什么选它 |
| :--- | :--- | :--- |
| **自制力极差，需要系统级锁死（换浏览器/杀进程都解不开）** | **[Cold Turkey Blocker](https://getcoldturkey.com/)**（Win/Mac）· **[SelfControl](https://selfcontrolapp.com/)**（macOS） | 拦截运行在操作系统层，关浏览器、开无痕、甚至删软件都解不开锁。 |
| **开源极客，想免费写复杂通配符 / 正则拦截规则** | **[LeechBlock NG](https://www.proginosko.com/leechblock/)** | 100% 免费开源（MPL-2.0），支持 30 组规则、路径级放行/拦截、定时与每日额度，Chrome/Firefox/Edge 全平台通用。 |
| **不想注册账号、数据全留在本地、想要免费时间账本 + 防手贱严锁 + 不想按月订阅** | **[WebSite Locker（小蓝锁）](https://websitelocker.app/xiaolansuo?ref=github_awesome)** *(Chrome / Edge / macOS / Windows / Ubuntu / Android / OpenWrt)* | 免登录直接用，数据全留在本地且支持 CSV 导出；自带三档锁（黑铁提醒 / 白银 20 秒冷静抄写 / 黄金 7 天规则冻结不可改删）；Pro 为一次性买断，一个授权最多覆盖 20 台个人设备（桌面端 + 手机端 + 路由器）。*(说明：本清单维护者开发)* · [12 秒视频演示](https://youtube.com/shorts/6iJ3_NcWVxQ) |
| **电脑 + 手机同时锁，愿意付订阅费省心同步** | **[Freedom](https://freedom.to/)** · **[Opal](https://www.opal.so/)** | 一键发起专注时段，电脑和手机上的社交/短视频 App 同步锁住。 |
| **考研 / 考公 / 期末周备考（需要留网课视频，但要掐断短视频和刷手机）** | **[Forest](https://www.forestapp.cc/)**（管手机）+ **WebSite Locker / LeechBlock NG / Cold Turkey**（管电脑） | 手机端种树锁机，电脑端只拦首页推荐、短视频和摸鱼站，不影响看网课和查资料。 |
| **不想装任何拦截插件，追求极致干净** | **`/etc/hosts`** · **[NextDNS](https://nextdns.io/)** · **[Pi-hole](https://pi-hole.net/)** · **[uBlock Origin](https://ublockorigin.com/)** | 在系统 Hosts、路由器/DNS 层拦截整个域名，或用 uBlock Origin 过滤规则精准隐藏首页推荐与短视频入口。 |

---

## 12 款主流工具横向对比

> 价格基于各产品公开页面整理，实际收费可能随版本调整，请以官网为准。

| 工具 | 支持平台 | 需要注册账号？ | 浏览记录全留在本地？ | 防绕过强度 | 自带时间统计 / 账本 | 收费模式 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Cold Turkey Blocker](https://getcoldturkey.com/)** | Windows, macOS（配浏览器扩展） | 否 | 是 | **极高**（系统级硬锁、整机锁定） | 基础统计（Pro） | 免费版 + **一次性买断 Pro**（约 $45） |
| **[LeechBlock NG](https://www.proginosko.com/leechblock/)** | Chrome, Firefox, Edge, Brave, Safari | 否 | 是（可选浏览器同步） | **中高**（随机码解锁、延迟生效、锁定设置） | 基础（单组耗时） | **完全免费开源**（MPL-2.0） |
| **[WebSite Locker（小蓝锁）](https://websitelocker.app/xiaolansuo?ref=github_awesome)** *(维护者开发)* | Chrome、Edge、macOS、Windows、Ubuntu、Android、OpenWrt（DNS 层） | 否 | 是（全端本地存储；浏览器端纯存 `chrome.storage.local`） | **中高**（扩展：黑铁 / 白银 20 秒冷静 / 黄金 7 天冻结；搭配桌面端或路由器 DNS 层为**高**） | **有**（免费日/周时间账本 + CSV 导出；路由器端保留 30 天账本） | 免费版可用 + **一次性买断 Pro**（$29 终身，无订阅；一个授权覆盖最多 20 台设备） |
| **[Freedom](https://freedom.to/)** | Win, Mac, iOS, Android, ChromeOS | 是 | 否（云端同步） | **高**（多端 Locked Mode） | 较弱 | 试用 7 次后需**订阅**（约 $40/年）或终身版 |
| **[StayFocusd](https://www.stayfocusd.com/)** | Chrome / Chromium | 否 | 是 | **中高**（核弹模式、长文本挑战） | 基础（今日剩余额度） | **免费** |
| **[BlockSite](https://blocksite.co/)** | Chrome, Firefox, Edge, iOS, Android | 可选（同步需登录） | 部分 | **中**（密码锁、防卸载需 Pro） | 基础统计（Pro） | 免费版限站点数 + **订阅制** |
| **[FocusBlock](https://alapha888.github.io/muse-plugins/focus-block.html)** *（作者自荐）* | Microsoft Edge | 否 | 是（浏览器本地存储） | **低–中**（域名/关键词规则跳转本地拦截页；可选密码锁，仅存加盐哈希） | 基础（使用统计，Pro） | 免费版（最多 20 条规则）+ **一次性 Pro**（¥19.9，非订阅） |
| **[SelfControl](https://selfcontrolapp.com/)** | macOS | 否 | 是 | **极高**（系统层锁死，重启/删 App 均无效） | 无 | **完全免费开源**（GPL） |
| **[FocusMe](https://focusme.com/)** | Win, Mac, Linux, Android, iOS | 是 | 混合（云端授权） | **极高**（Forced Mode、启动次数限制） | 有（活动追踪） | 14 天试用 + **订阅制**（约 $119/年）或高价终身版 |
| **[Opal](https://www.opal.so/)** | iOS, macOS, Chrome 扩展 | 是 | 否（云端账号） | **高**（iOS 屏幕使用时间硬锁） | 有（专注评分与时长分布） | 免费版限制较多 + **订阅制**（约 $100/年） |
| **[Forest](https://www.forestapp.cc/)** | iOS, Android, 浏览器扩展 | 可选 | 混合 | **中低**（心理约束为主，放弃会枯树） | 有（专注树林与标签统计） | iOS 买断（约 $4）/ 安卓免费含广告 + 可选 Plus 订阅 |
| **[One Sec](https://one-sec.app/)** | iOS, Android, macOS, 浏览器扩展 | 否 | 是 | **中低**（强行插入深呼吸延迟，打破肌肉记忆） | 有（拦截与省时统计） | 免费限 1 个 App + **订阅制**（约 $20/年）或终身版 |
| **[NextDNS](https://nextdns.io/)** | 路由器 / 全系统（Win/Mac/Linux/手机） | 是（配置后台） | 否（可手动关闭日志） | **高**（网络层全局拦截，所有浏览器生效） | DNS 查询分析（可选） | **每月 30 万次查询免费** + $19.9/年 Pro |

> **先说一句大实话：** 任何**纯浏览器扩展**都拦不住你“另开一个浏览器”或“新建配置文件”。如果你平时自控力偏弱、经常半夜顺手换浏览器绕过，建议采用**组合拳**：日常用浏览器插件管细分网址和时间账本，冲刺期叠加系统级硬锁（Cold Turkey / SelfControl）或 DNS 层拦截（NextDNS）。

---

## 浏览器扩展类（精准按路径 / 额度拦截）

适合既要屏蔽摸鱼网站、又需要精细控制（例如只拦 `youtube.com/shorts/*` 不拦正常教程视频，或每天给 B 站/知乎发 20 分钟额度）的场景。

- **[LeechBlock NG](https://www.proginosko.com/leechblock/)**（[GitHub](https://github.com/proginosko/LeechBlockNG)）— 浏览器拦截界的开源常青树。支持最多 30 组独立拦截规则、时间段与每日时长限额、通配符和正则表达式、用 `+` 精准放行特定子页面，还能开启「输入随机长字符串才能改设置」防手贱。
  - *适合谁：* 懂一点通配符/正则、使用 Firefox/Edge/Chrome、希望完全免费且开源的用户。
  - *短板：* 界面比较复古极客风，没有直观的时间统计图表，也不自带一键分类规则库。
- **[WebSite Locker（小蓝锁）](https://websitelocker.app/xiaolansuo?ref=github_awesome)**（[Chrome 应用商店](https://chromewebstore.google.com/detail/hngbkmjophpbjgfkpcjnelkmmlinbhmg?utm_source=github&utm_medium=readme&utm_campaign=awesome_blockers)）
  — *(说明：由本仓库维护者开发)* — 面向 Chrome / Edge 用户的网站拦截与浏览器时间账本工具（Edge 可直接从 Chrome 应用商店安装）。**不用注册账号，所有浏览时长与规则记录全留在本地**（支持导出 CSV/JSON），不会上传你的浏览记录。免费档包含 5 条规则、两档锁强度与完整账本。核心亮点是三档递进锁：
  - **黑铁锁（免费）：** 到点拦截，支持临时豁免 5 分钟，但每次“破戒”都会记入账本；
  - **白银锁（免费）：** 想解锁必须先等 20 秒冷静倒计时，再手打抄完一句提示语——大多数一时手痒在 20 秒内就会退掉；
  - **黄金锁（Pro）：** 规则创建后**冻结 7 天**，期间无法编辑、暂停或跳过，适合彻底戒掉某个重度分心站。
  - 另外自带 25/45/90 分钟一键专注模式、每日额度、以及短视频/社交媒体/有害网站整类拦截；Pro 为一次性买断，无按月订阅。（[限时福利说明页](https://websitelocker.app/free-cn?ref=github_awesome)。）
  - *适合谁：* 想把「防摸鱼拦截」和「看看时间到底花哪了」合二为一、排斥注册登录和订阅制收费的 Chrome/Edge 用户。同一个一次性 Pro 授权也可解锁下文的桌面端与路由器 DNS 层。
- **[StayFocusd](https://www.stayfocusd.com/)** — 老牌免费 Chrome 防拖延插件，主打「每日共享时间额度」和「Nuclear Option（核弹模式）」，开启后可在指定小时内锁死所有黑名单站点或仅允许白名单。
  - *适合谁：* 只需要简单倒计时限额和偶尔开核弹模式闭关的 Chrome 用户。
  - *短板：* 闭源、界面较老旧、仅限 Chrome。
- **[BlockSite](https://blocksite.co/)** — 知名度很高的商业拦截插件，支持浏览器与手机端、按分类拦截和自定义跳转页。
  - *适合谁：* 想快速套用现成模板且不介意付费订阅的用户。
  - *短板：* 免费版拦截网站数量很少，密码保护和防卸载都在付费订阅里。
- **[Unhook](https://unhook.app/)** — 专门给 YouTube 动手术的免费扩展，可单独隐藏首页信息流、右侧推荐、Shorts 短视频和评论区，只留搜索框和正在看的视频。
  - *适合谁：* 每天靠 YouTube 学编程/语言/考研，但一打开首页就被吸走半小时的人。

- **[FocusBlock](https://alapha888.github.io/muse-plugins/focus-block.html)** *（作者自荐）* — Microsoft Edge 扩展，按域名或关键词规则拦截分心网站（关键词规则同时覆盖子域名），命中后跳转本地拦截页。无账号、无分析、无网络请求；免费版最多 20 条规则全天拦截，可选一次性 Pro 增加无限规则、时间窗口排程（含跨夜窗口）、密码锁（仅存加盐哈希）、专注计时与使用统计。
  - *适合：* 想要排程拦截、数据全留浏览器本地、且不付订阅费的 Edge 用户。
  - *局限：* 仅 Edge（暂无 Chrome 应用商店或 Firefox 上架）；闭源；设置不跨设备同步；与所有浏览器扩展一样，拦不住其他浏览器。早期独立工具，安装量小，尚无独立评测。
---

## 桌面系统级硬锁（防切换浏览器绕过）

- **[Cold Turkey Blocker](https://getcoldturkey.com/)** — Windows 和 macOS 上公认最难绕过的桌面拦截器。拦截所有主流浏览器，Pro 版支持拦截桌面软件（如 Steam、游戏、聊天软件）和定时整机锁定（Frozen Turkey）。一旦开始锁定，普通手段几乎无法中途取消。Pro 约 $45 一次性买断（学生可申请 20% 折扣）。
- **[SelfControl](https://selfcontrolapp.com/)**（[GitHub](https://github.com/SelfControlApp/selfcontrol)）— macOS 专属免费开源软件。填好域名、拉动时间滑块点开始即可。基于系统层规则生效，哪怕强制退出软件、重启电脑甚至删掉 App，在倒计时结束前依然打不开黑名单里的网站。缺点是只支持 macOS 且只按域名拦，不支持子路径。
- **[FocusMe](https://focusme.com/)** — 支持 Windows / macOS / Linux / 手机的强力桌面拦截器，具备强制模式和每日启动次数限制。适合 Linux 用户或需要控制桌面软件打开次数的重度用户，但订阅价格偏贵。
- **[WebSite Locker 桌面端](https://websitelocker.app/macos?ref=github_awesome)** *（维护者开发）* — 原生应用三端齐发：**macOS**（Apple Silicon & Intel Universal，可管 Safari、Chrome、Canary、Edge、Brave、Arc、Opera、Vivaldi、Firefox 九款浏览器与 Discord/Steam/游戏等原生 App）、**Windows 10/11（x64）** 与 **Ubuntu（amd64 & arm64 .deb）**（网站、桌面应用与短视频信息流统一拦截）。黑铁/白银/黄金三档锁、macOS 菜单栏专注计时、本地时间账本；免登录、数据不出设备，一个一次性 Pro 授权覆盖最多 20 台设备。
  - *适合谁：* 经常换浏览器、或在 Mac / Windows / Linux 之间切换，想让同一套规则和同一份授权在浏览器之外生效的用户。
  - *短板：* 闭源；不含 iOS/iPadOS 端（全屋覆盖需搭配路由器 DNS 层）。

---

## 手机端与多端同步方案

- **[Freedom](https://freedom.to/)** — 老牌跨平台订阅制拦截工具（Win/Mac/iOS/Android/ChromeOS），强项是一键跨设备同步锁定，避免锁了电脑改刷手机。
- **[Opal](https://www.opal.so/)** — iOS 生态体验最精致的屏幕时间拦截 App 之一，借助系统级 Screen Time 接口实现强硬锁定与专注评分，但年费较贵（约 $100/年）。
- **[One Sec](https://one-sec.app/)** — 不搞一刀切封杀，而是在你点开抖音/小红书/微博/Instagram 前强行弹出几秒深呼吸界面，专门治“解锁手机下意识点开短视频”的肌肉记忆。免费版支持 1 个 App。
- **[ScreenZen](https://www.screenzen.co/)** — 免费额度很良心的手机专注工具，支持打开前等待延迟 + 每天限制打开次数（例如每天最多开 5 次、每次 5 分钟），iOS / Android / macOS 均可用。
- **[WebSite Locker Android 端](https://websitelocker.app/android?ref=github_awesome)** *（维护者开发）* — 原生 Android App（官方直下 APK），把同一套黑铁/白银/黄金规则引擎套到手机上的分心网站、App 与短视频信息流，统计引擎同样全在本地。与桌面端、路由器共用一个一次性 Pro 授权（最多 20 台设备）。
  - *适合谁：* 想在手机本地获得桌面级规则锁强度、而不是接一套云端订阅全家桶的 Android 用户。
  - *短板：* 闭源；暂无 iOS 版本。

---

## 零插件方案：DNS / Hosts / 内容过滤

- **[NextDNS](https://nextdns.io/)** — 云端加密 DNS 服务，后台可一键勾选屏蔽 TikTok、Instagram、YouTube、游戏、成人站点，也能自定义黑名单和每日休闲放行时段，路由器、电脑、手机都能配。每月 30 万次查询免费，个人日常基本够用。（注意：只能按整个域名拦，不能只拦某个子路径。）
- **[Pi-hole](https://pi-hole.net/)** / **[AdGuard Home](https://adguard.com/en/adguard-home/overview.html)** — 开源自建 DNS 拦截方案，装在树莓派或家庭软路由上，数据完全掌控在自己手里。
- **[WebSite Locker 路由器版](https://websitelocker.app/router?ref=github_awesome)** *（维护者开发）* — 一个约 2.5 MB 的 pure-Go `.ipk`，支持 **OpenWrt**（22.03 / 23.05 / 24.10+）、iStoreOS、ImmortalWrt、GL.iNet、Asuswrt-Merlin（Entware）以及树莓派 / NAS 旁路由。静态二进制零外部运行时（无需 Python/Node/glibc），常驻内存约 15–25 MB；规则落盘到 `/tmp/dnsmasq.d/` 供 `dnsmasq` 热更新（不重启、不频繁写闪存），执行层走 `nftables`。支持按设备规则与 IP 限额、`:8765` 局域网控制台、专注计时、黄金锁与 30 天账本。一行安装：`curl -fsSL https://websitelocker.app/install-router.sh | sh`（自动识别平台、SHA-256 校验、注册 procd 与 LuCI）。
  - *适合谁：* OpenWrt 用户想按设备做全屋拦截、又不想部署整套 Pi-hole 的情况。
  - *短板：* 闭源；DNS 层只能按域名拦，「只拦 Shorts 不拦教程视频」这类路径级规则仍需浏览器扩展或桌面端配合，两层叠加效果最好。
- **[uBlock Origin](https://ublockorigin.com/)** — 开源广告与内容拦截器，通过在「我的过滤规则」里写几行 CSS/网络过滤规则，可以直接把 YouTube Shorts、B 站首页瀑布流推荐、微博热搜榜从页面上抹掉，同时保留搜索和直达链接。
- **`/etc/hosts` 系统文件** — macOS / Windows / Linux 原生自带，把分心域名指向 `0.0.0.0` 即可，不装任何第三方程序。详细命令见 [Hosts 与 DNS 拦截指南](guides/hosts-file-and-dns-blocking.md)。

---

## 专注计时与时间记录搭档

- **[Forest（专注森林）](https://www.forestapp.cc/)** — 种树番茄钟，离开 App 树就会枯死，非常适合备考族用来管住手机、记录每日专注时长。
- **[ActivityWatch](https://activitywatch.net/)** — 完全免费开源、纯本地运行的跨平台自动时间追踪软件（Win/Mac/Linux/Android），能精确统计你在每个桌面软件和网页上花了多少时间，不联网也不收费（只统计不拦截）。
- **[Visual Timer](https://visualtimer.org/)** *（作者自荐）* — 免费、免登录的浏览器全屏可视化倒计时器，适合课堂教学、备考自习与专注时段计时（纯计时不拦截网页，由非侵入式广告维持免费）。

---

## 高频场景实操指南

本仓库 `guides/` 目录包含 4 篇可直接抄作业的配置指南（英文撰写，代码与规则跨语言通用）：

1. **[屏蔽 YouTube Shorts / Instagram Reels / TikTok 但保留学习视频](guides/block-youtube-shorts-and-reels.md)** — 含 uBlock Origin 过滤规则、LeechBlock NG 通配符与 WebSite Locker 规则配置。
2. **[备考防分心电脑配置方案（考研 / 考公 / UPSC / JEE / 期末周）](guides/exam-prep-distraction-free-setup.md)** — 手机 + 浏览器 + 系统三层防御，加上每周 5 分钟时间账本复盘法。
3. **[为什么很多拦截插件要登录或收订阅费？免登录纯本地替代清单](guides/privacy-friendly-no-account-blockers.md)** — 教你看懂浏览器扩展权限与隐私风险，筛选不上传浏览记录的工具。
4. **[零插件方案：macOS / Windows / Linux `/etc/hosts` 与 NextDNS 实操](guides/hosts-file-and-dns-blocking.md)** — 含各系统刷新 DNS 缓存命令与浏览器 DoH 绕过排查。

---

## 国内高频站点屏蔽小贴士

很多同学查资料、学课程离不开 B 站或知乎，全站封死反而不方便，推荐用「**路径精准拦 / 每日额度 / 隐藏首页推荐**」代替一刀切：

- **B 站（只看教程、不刷首页推荐和动态）：**
  - 用 **LeechBlock NG** 拦首页和动态页，放行单个视频与搜索：`bilibili.com` 配合 `+bilibili.com/video/*`、`+search.bilibili.com/*`（或给 `bilibili.com` 设每日 20 分钟额度）。
  - 用 **WebSite Locker（小蓝锁）** 给 `bilibili.com` 设工作时段屏蔽或每日 15–30 分钟额度，开启白银锁（20 秒冷静抄写），既能看课又不容易顺手刷两小时首页。
- **知乎 / 微博 / 小红书 / 抖音网页版：**
  - 工作/自习时段（例如工作日 `09:00–12:00`、`14:00–18:00`）直接按域名整组锁死：`weibo.com`、`xiaohongshu.com`、`douyin.com`、`zhihu.com`（若查技术问答需要知乎，可单独放行 `zhihu.com/question/*` 并屏蔽 `zhihu.com/hot` 与首页）。
  - 如果发现自己总在深夜无意识刷抖音网页版或 B 站，配合**黄金锁（7 天规则冻结）**或 **Cold Turkey / SelfControl** 定时锁死，把“要不要关掉插件”的决策权提前交出去。

---

## 参与贡献

欢迎提交 PR 补充好用、克制、不坑人的专注与拦截工具，或修正已过期的价格与平台信息！提交前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 开源协议

本清单文档采用 [CC0 1.0 Universal](LICENSE) 协议发布，可自由引用与二次整理。
