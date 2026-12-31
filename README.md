# Awesome Website Blockers & Focus Tools

**English** | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

A curated, vendor-neutral directory of **website blockers, site blockers, anti-procrastination tools, short-video filters, and distraction-free study setups**.

Most "best website blocker" articles on search engines are thin affiliate roundups that bury pricing traps, cloud-account requirements, and bypass loopholes. This repository compares tools on the things that actually decide whether a blocker sticks after day three: **platform coverage, account & privacy model, bypass resistance, time-tracking visibility, and real pricing (free vs. one-time vs. recurring subscription).**

> **Transparency note:** One tool listed here (**WebSite Locker**) is maintained by the curator of this repository and is explicitly marked wherever it appears. All tools are evaluated against the same criteria, and alternatives that beat it in specific scenarios (such as OS-level locking or open-source regex rules) are highlighted upfront.

---

| Home Page | Rule Builder |
| :---: | :---: |

<p align="center">
</p>

## Contents

- [Quick Picker (Find Your Match in 10 Seconds)](#quick-picker-find-your-match-in-10-seconds)
- [Side-by-Side Comparison Matrix](#side-by-side-comparison-matrix)
- [Browser Extensions](#browser-extensions)
- [Desktop System-Level Blockers](#desktop-system-level-blockers)
- [Mobile & Cross-Platform Blockers](#mobile--cross-platform-blockers)
- [DNS, Network & Zero-Extension DIY Methods](#dns-network--zero-extension-diy-methods)
- [Focus Timers, Time Trackers & Habit Companions](#focus-timers-time-trackers--habit-companions)
- [Practical Setup Guides](#practical-setup-guides)
- [WebSite Locker Alternatives & Head-to-Head Comparisons](#website-locker-alternatives--head-to-head-comparisons)
- [How Tools Are Evaluated](#how-tools-are-evaluated)
- [Contributing](#contributing)

---

## Quick Picker (Find Your Match in 10 Seconds)

| Your Main Need | Recommended Tool(s) | Why It Fits |
| :--- | :--- | :--- |
| **Hardest to bypass (OS-level hard lock)** | **[Cold Turkey Blocker](https://getcoldturkey.com/)** (Win/Mac) · **[SelfControl](https://selfcontrolapp.com/)** (macOS) | Enforced outside the browser; restarting the browser or switching browsers will not unlock a session. |
| **Open-source power user / custom wildcard & regex rules** | **[LeechBlock NG](https://www.proginosko.com/leechblock/)** | 100% free, MPL-2.0 open source, supports up to 30 block sets, URL paths, wildcards, and regular expressions across Chrome/Firefox/Edge. |
| **No account + local privacy + free time ledger + strict lock (no subscription)** | **[WebSite Locker](https://websitelocker.app/?ref=github_awesome)** *(Chrome/Edge, macOS, Windows, Ubuntu, Android & OpenWrt)* | Zero sign-up, all data stays on-device, free built-in time ledger, 3 lock strengths (Iron / Silver 20s cooldown / Gold 7-day rule freeze), optional one-time Pro unlock that covers up to 20 personal devices across desktop, mobile and router builds. *(Disclosure: maintained by the curator of this list.)* |
| **Cross-device sync across phone + laptop (subscription)** | **[Freedom](https://freedom.to/)** · **[Opal](https://www.opal.so/)** | Start one block session and enforce it simultaneously across macOS, Windows, iOS, and Android. |
| **Exam prep (UPSC / JEE / NEET / A-Levels / Finals)** | **[Forest](https://www.forestapp.cc/)** (phone) + **LeechBlock NG / WebSite Locker / Cold Turkey** (laptop) | Separates phone accountability from desktop lecture access so you can block Shorts & social feeds without breaking study videos. See the [Exam Prep Guide](guides/exam-prep-distraction-free-setup.md). |
| **Zero-extension DIY (no plugins installed)** | **`/etc/hosts`** · **[NextDNS](https://nextdns.io/)** · **[Pi-hole](https://pi-hole.net/)** · **[uBlock Origin](https://ublockorigin.com/)** | Cleanest privacy footprint; works at the OS or DNS layer (or via cosmetic filters to strip Shorts/Reels feeds). See the [Hosts & DNS Guide](guides/hosts-file-and-dns-blocking.md). |

---

## Side-by-Side Comparison Matrix

Pricing and tier details reflect publicly listed plans and may change over time. Always confirm current pricing on each vendor's site.

| Tool | Platforms | Account Required? | Data Stored Locally? | Bypass Resistance | Built-in Time Ledger / Stats | Pricing Model |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Cold Turkey Blocker](https://getcoldturkey.com/)** | Windows, macOS (+ companion extensions) | No | Yes | **Very High** (OS-level; Frozen Turkey & lock timers) | Basic (Pro) | Freemium + **One-time Pro** (~$45) |
| **[LeechBlock NG](https://www.proginosko.com/leechblock/)** | Chrome, Firefox, Edge, Brave, Opera, Safari (iOS/macOS) | No | Yes (optional browser sync) | **Medium–High** (lockdown, delayed access, random code) | Basic (time spent per block set) | **100% Free & Open Source** (MPL-2.0) |
| **[WebSite Locker](https://websitelocker.app/?ref=github_awesome)** *(curator)* | Chrome, Edge, macOS, Windows, Ubuntu, Android, OpenWrt (DNS layer) | No | Yes (on-device; browser stats in `chrome.storage.local`) | **Medium–High** (extension: Iron / Silver 20s cooldown / Gold 7-day rule freeze; **High** with the desktop app or the router DNS layer) | **Yes** (free daily/weekly time ledger & CSV export; router keeps a 30-day ledger) | Freemium + **One-time Pro** ($29 lifetime, no subscription; one key covers up to 20 devices) |
| **[Freedom](https://freedom.to/)** | Windows, macOS, iOS, Android, ChromeOS | Yes | No (cloud sync) | **High** (Locked Mode across devices) | Minimal | Trial (7 sessions) + **Subscription** (~$40/yr) or Lifetime |
| **[StayFocusd](https://www.stayfocusd.com/)** | Chrome & Chromium | No | Yes | **Medium–High** (Nuclear Option, Require Challenge) | Basic (remaining daily allowance) | **Free** |
| **[BlockSite](https://blocksite.co/)** | Chrome, Firefox, Edge, iOS, Android | Optional (for sync) | Partial (sync/analytics) | **Medium** (password protection, uninstall protection on Pro) | Basic Insights (Pro) | Freemium (limited free sites) + **Subscription** |
| **[FocusBlock](https://alapha888.github.io/muse-plugins/focus-block.html)** *(submitted by the author)* | Microsoft Edge | No | Yes (local browser storage) | **Low–Medium** (domain/keyword rules redirect to a local block page; optional password lock, stored as a salted hash) | Basic (usage statistics, Pro) | Freemium (up to 20 rules free) + **One-time Pro** (¥19.9, no subscription) |
| **[SelfControl](https://selfcontrolapp.com/)** | macOS | No | Yes | **Very High** (host/firewall lock survives reboot & app deletion) | No | **100% Free & Open Source** (GPL) |
| **[FocusMe](https://focusme.com/)** | Windows, macOS, Linux, Android, iOS | Yes | Hybrid (cloud license/sync) | **Very High** (Forced Mode, password/random-key/time locks) | Yes (activity tracking) | 14-day Trial + **Subscription** (~$119/yr) or Lifetime |
| **[Opal](https://www.opal.so/)** | iOS, macOS, Chrome extension | Yes | No (cloud account) | **High** (Deep Focus / Hard Mode on iOS Screen Time) | Yes (Focus Score & screen-time breakdown) | Limited Free + **Subscription** (~$100/yr) |
| **[Forest](https://www.forestapp.cc/)** | iOS, Android, Chrome/Firefox extension | Optional (for sync) | Hybrid | **Low–Medium** (behavioral accountability; allowlist mode) | Yes (focus session history & tags) | Paid upfront on iOS (~$4) / Free w/ ads on Android + optional Plus subscription |
| **[One Sec](https://one-sec.app/)** | iOS, Android, macOS, Chrome/Safari/Firefox | No | Yes | **Low–Medium** (intentional friction: breathing pause & delay) | Yes (intervention & saved-time stats) | Free (1 app) + **Subscription** (~$20/yr) or Lifetime |
| **[NextDNS](https://nextdns.io/)** | Network / Router / OS (Win, Mac, Linux, iOS, Android) | Yes (config profile) | No (configurable log retention / disable logs) | **High** (network-level across all browsers & apps) | DNS query analytics (optional) | Freemium (**300k queries/mo free**) + $19.90/yr Pro |

> **Reality check on browser-only blockers:** Any browser extension can theoretically be bypassed by opening a second browser (e.g., Safari or Firefox when you only installed the extension on Chrome) or creating a fresh browser profile. If you need tamper-proof enforcement against your own late-night workarounds, pair a browser tool with an OS-level blocker like **Cold Turkey** / **SelfControl** or DNS filtering via **NextDNS**.

---

## Browser Extensions

Best when you need **URL-path precision** (for example, blocking `youtube.com/shorts/*` while keeping `youtube.com/watch*` lectures), daily time quotas, or lightweight per-site time tracking without installing system daemons.

- **[LeechBlock NG](https://www.proginosko.com/leechblock/)** ([GitHub](https://github.com/proginosko/LeechBlockNG)) — The gold standard for open-source browser blocking. Supports up to 30 independent block sets, time windows, daily quotas, wildcard/regex URL matching, exception prefixes (`+example.com`), and access-control locks (password or random character string). Everything stays in your browser storage, and there are no upsells.
  - *Best for:* Technical users, Firefox/Edge/Chrome cross-browser users, and anyone who wants granular URL rules for free.
  - *Trade-off:* Utilitarian UI; no rich time-ledger dashboard or one-click category packs.
- **[WebSite Locker](https://websitelocker.app/?ref=github_awesome)** ([Chrome Web Store](https://chromewebstore.google.com/detail/hngbkmjophpbjgfkpcjnelkmmlinbhmg?utm_source=github&utm_medium=readme&utm_campaign=awesome_blockers)) — *(Disclosure: maintained by the curator of this list)* — A Chrome/Edge website blocker and local time ledger that works immediately without an account (Edge installs it directly from the Chrome Web Store). Stores all browsing stats locally in `chrome.storage.local` with CSV/JSON export. Features three escalating lock modes: **Iron** (gentle 5-minute exemption logged to your ledger), **Silver** (20-second impulse cooldown + typing prompt), and **Gold** (Pro: 7-day rule freeze with no editing, pausing, or bypass), plus 1-click focus sessions (25/45/90 min) and category rules (Short Videos, Social Media, Adult/Harmful sites). Free tier: 5 rules, two lock strengths, the full ledger, no account. · [12s video demo](https://youtube.com/shorts/6iJ3_NcWVxQ)
  - *Best for:* Chrome/Edge users who want a visual local time ledger + progressive friction + strict 7-day rule freeze without creating an account or paying monthly subscriptions. The same one-time Pro key also unlocks the desktop apps and the router DNS layer below.
- **[StayFocusd](https://www.stayfocusd.com/)** — Long-running free Chrome extension built around a shared daily time budget ("Max Time Allowed") and a **Nuclear Option** that locks distracting sites (or everything except an allowlist) for a set number of hours.
  - *Best for:* Simple daily time allowances and quick "Nuclear" lockouts on Chrome.
  - *Trade-off:* Closed source; Chrome-only; dated interface compared to newer tools.
- **[BlockSite](https://blocksite.co/)** — Mainstream freemium blocker with browser extensions and mobile apps, category blocking, redirect URLs, and focus mode.
  - *Best for:* Users who want quick category blocking across Chrome and mobile in one branded suite.
  - *Trade-off:* Free plan caps the number of blocked sites; core strictness features sit behind a recurring subscription; check privacy settings if you prefer strict local-only data handling.
- **[Unhook](https://unhook.app/)** — Dedicated YouTube de-clutter extension (Chrome, Firefox, Edge) that hides Shorts, Home Feed, Recommended Sidebar, Comments, and End-Screen cards without blocking the video player itself.
  - *Best for:* Students and developers who rely on YouTube tutorials but lose hours to recommendations and Shorts.
  - *Trade-off:* YouTube-only (not a general site blocker).
- **[FocusBlock](https://alapha888.github.io/muse-plugins/focus-block.html)** *(submitted by the author)* — Microsoft Edge extension that blocks distracting websites by domain or keyword rule (keyword rules also catch subdomains), redirecting matches to a local block page. No account, no analytics, no network requests; free tier allows up to 20 rules blocking around the clock, and an optional one-time Pro adds unlimited rules, time-window schedules (including overnight windows), a password lock (stored only as a salted hash), a focus timer and usage statistics.
  - *Best for:* Edge users who want scheduled website blocking with everything kept in local browser storage and no subscription.
  - *Trade-off:* Edge-only (no Chrome Web Store or Firefox listing yet); closed source; settings do not sync across devices; like all browser extensions, it does not block other browsers. Early-stage indie tool with small install numbers and no independent reviews yet.

---

## Desktop System-Level Blockers

Best when browser extensions aren't strong enough because you switch browsers, open incognito windows, or disable extensions during weak moments.

- **[Cold Turkey Blocker](https://getcoldturkey.com/)** — Widely regarded as the toughest mainstream desktop blocker for Windows and macOS. Blocks websites across all major browsers, blocks desktop applications (Pro), and offers **Frozen Turkey** (locks you out of the computer entirely during scheduled sleep/rest windows). Locked timers cannot be cancelled even via Task Manager / Activity Monitor without extreme effort.
  - *Best for:* Heavy procrastinators, gamers, and exam candidates needing unbreakable desktop enforcement with a one-time purchase (no subscription).
  - *Trade-off:* No Linux, iOS, or Android support; scheduling and app blocking require Pro (~$45 one-time).
- **[SelfControl](https://selfcontrolapp.com/)** ([GitHub](https://github.com/SelfControlApp/selfcontrol)) — Minimalist, free, open-source (GPL) macOS app. Add domains to a blocklist (or allowlist), drag the timer slider, and start. Once active, sites stay blocked at the system/host level even if you quit the app, restart your Mac, or delete the application.
  - *Best for:* macOS users who want a dead-simple, zero-cost, impossible-to-cheat session lock.
  - *Trade-off:* macOS-only; no daily schedules, no time quotas, and no path-level blocking (domain-level only).
- **[FocusMe](https://focusme.com/)** — Cross-platform desktop-first blocker (Windows, macOS, Linux, plus Android/iOS) offering "Forced Mode", daily time limits, launch-count limits, break reminders, and activity tracking.
  - *Best for:* Power users who need Linux support or granular desktop app launch limits alongside strict enforcement.
  - *Trade-off:* Expensive subscription (or high lifetime cost) compared to Cold Turkey; requires an account.
- **[WebSite Locker Desktop](https://websitelocker.app/macos?ref=github_awesome)** *(curator)* — Native apps for **macOS** (Apple Silicon & Intel Universal), **Windows 10/11 (x64)**, and **Ubuntu (amd64 & arm64 .deb)** that enforce rules outside the browser: the macOS build watches Safari, Chrome, Canary, Edge, Brave, Arc, Opera, Vivaldi, and Firefox, plus native apps (Discord, Steam, games); the Windows and Ubuntu builds cover distracting websites, desktop apps, and Shorts/Reels feeds the same way. Iron/Silver/Gold locks, a menu-bar focus timer (macOS), and a local time ledger; no account, all data stays on the device, and the same one-time Pro key spans up to 20 devices.
  - *Best for:* Users who switch browsers or hand off between a Mac, a Windows PC, and a Linux box, and want one rule set and one license enforced outside the browser.
  - *Trade-off:* Closed source; no iOS/iPadOS enforcement (pair with a router DNS layer for whole-home coverage).

---

## Mobile & Cross-Platform Blockers

Best when blocking your laptop just pushes the habit straight onto your phone.

- **[Freedom](https://freedom.to/)** — One of the most established cross-device blockers covering Windows, macOS, iOS, Android, and Chromebooks. Lets you trigger synchronized blocklists across all your devices with Locked Mode and recurring schedules.
  - *Best for:* Multi-device users who want one dashboard to silence phone + laptop simultaneously.
  - *Trade-off:* Cloud account and paid subscription required after the 7-session trial; less granular on sub-paths (like YouTube Shorts vs. regular YouTube).
- **[Opal](https://www.opal.so/)** — Polished iOS-first screen-time blocker using Apple's Screen Time API with Hard/Deep Focus modes, recurring schedules, and Focus Score analytics, plus macOS and Chrome companions.
  - *Best for:* Heavy iPhone/Mac users willing to pay for polished UI and strict iOS app blocking.
  - *Trade-off:* Expensive annual subscription (~$100/yr); free tier is heavily restricted; cloud account required.
- **[One Sec](https://one-sec.app/)** — Instead of hard-blocking apps outright, One Sec intercepts app/site launches with a mandatory breathing pause and intentionality prompt ("Do you actually want to open Instagram?"), dramatically cutting mindless autopilot loops.
  - *Best for:* Breaking unconscious thumb-reflexes on social apps without feeling trapped by hard locks.
  - *Trade-off:* Relies on mindful friction rather than unbreakable enforcement; free tier only covers 1 app.
- **[ScreenZen](https://www.screenzen.co/)** — Generous, lightweight app blocker for iOS, Android, and macOS focused on configurable pauses, daily open limits (e.g., "max 5 opens/day, 7 minutes each"), and streak tracking.
  - *Best for:* People who want One Sec-style pauses + strict open counts on mobile without paying high subscription fees.
  - *Trade-off:* Smaller desktop/browser feature set than dedicated desktop blockers.
- **[WebSite Locker for Android](https://websitelocker.app/android?ref=github_awesome)** *(curator)* — Native Android app (direct APK) applying the same Iron/Silver/Gold rule engine to distracting websites, apps, and Shorts/Reels feeds, with the local stats engine on-device. Shares the one-time Pro key (up to 20 devices) with the desktop apps and the router build.
  - *Best for:* Android users who want desktop-grade rule locking on the phone itself instead of a cloud-synced subscription suite.
  - *Trade-off:* Closed source; no iOS counterpart.

---

## DNS, Network & Zero-Extension DIY Methods

Best for privacy purists, parents/families, multi-device network blocking, or anyone who does not want to grant browser extensions access to page URLs.

- **[NextDNS](https://nextdns.io/)** — Cloud-managed encrypted DNS resolver with built-in **Parental Control** toggles (one-click blocking for TikTok, Instagram, YouTube, Reddit, Gaming, Adult content), custom denylists, and per-day recreation schedules. Works on phones, laptops, and routers. Free up to 300,000 DNS queries/month.
  - *Best for:* Blocking entire platforms or adult/short-video domains across every device and browser you own with zero extensions.
  - *Trade-off:* Domain-level only (cannot block `youtube.com/shorts` while allowing `youtube.com/watch`); requires a NextDNS account.
- **[Pi-hole](https://pi-hole.net/)** & **[AdGuard Home](https://adguard.com/en/adguard-home/overview.html)** — Self-hosted, open-source network-wide DNS sinkholes you run on a Raspberry Pi, home server, or local machine. Full control, zero third-party cloud dependency.
  - *Best for:* Home-lab users and families who want router-level blocking with 100% local ownership.
  - *Trade-off:* Requires basic networking setup; only active on your home network unless paired with a VPN (like WireGuard/Tailscale).
- **[WebSite Locker Router](https://websitelocker.app/router?ref=github_awesome)** *(curator)* — A ~2.5 MB pure-Go `.ipk` for **OpenWrt** (22.03 / 23.05 / 24.10+), iStoreOS, ImmortalWrt, GL.iNet, Asuswrt-Merlin (Entware), and Raspberry Pi / NAS side-routers. Ships as a static binary with zero external runtime (no Python/Node/glibc), ~15–25 MB resident RAM; drops a conf file into `/tmp/dnsmasq.d/` for hot rule updates via `dnsmasq` (no reboot, no flash-wear on every edit) and enforces at the `nftables` layer. Per-device rules and IP limits, a LAN web console on `:8765`, a focus timer, Gold Lock, and a 30-day ledger. One-line install: `curl -fsSL https://websitelocker.app/install-router.sh | sh` (auto-detects the platform, verifies SHA-256, registers procd & LuCI).
  - *Best for:* OpenWrt users who want per-device whole-home blocking with a local ledger, without deploying a full Pi-hole stack.
  - *Trade-off:* Closed source; DNS-layer blocking works at domain level, so path rules like "block `youtube.com/shorts` but keep lectures" still belong to a browser extension or the desktop apps — combine both layers for the strongest setup.
- **[Control D](https://controld.com/)** — Customizable DNS resolver similar to NextDNS with per-service toggles, schedules, and custom routing rules.
  - *Best for:* Users looking for an alternative to NextDNS with flexible service filters.
  - *Trade-off:* Paid plans for full custom filtering.
- **[uBlock Origin](https://ublockorigin.com/)** — Open-source content blocker. While primarily an ad/tracker blocker, its **My Filters** tab can surgically hide YouTube Shorts, Instagram Reels, X's "For You" tab, and news sidebars via cosmetic rules.
  - *Best for:* Removing algorithmic feeds while keeping search and direct links intact. See copy-paste filters in [Block YouTube Shorts & Reels](guides/block-youtube-shorts-and-reels.md).
  - *Trade-off:* Not designed as a tamper-proof lock; easy to toggle off in 2 clicks.
- **`/etc/hosts` (OS Hosts File)** — Built into macOS, Windows, and Linux. Map distracting domains to `0.0.0.0` with zero third-party software. See step-by-step instructions in [Hosts File & DNS Blocking](guides/hosts-file-and-dns-blocking.md).

---

## Focus Timers, Time Trackers & Habit Companions

Blockers stop impulsive visits; timers and time ledgers help you see where your hours actually go.

- **[Forest](https://www.forestapp.cc/)** — Gamified Pomodoro/focus timer where leaving the app kills your virtual tree. Popular among students preparing for competitive exams and university finals, with shared study rooms.
  - *Best for:* Phone-down accountability and visual study-hour logs.
  - *Trade-off:* Soft enforcement (you can still choose to kill the tree); pair with a real blocker for high-temptation sites.
- **[ActivityWatch](https://activitywatch.net/)** — Free, open-source, cross-platform automated time tracker (Windows, macOS, Linux, Android) that stores 100% of your app and browser window history locally.
  - *Best for:* Full-system local time auditing without paying for cloud trackers like RescueTime.
  - *Trade-off:* Tracks time only; does not block websites.
- **[Visual Timer](https://visualtimer.org/)** *(submitted by the author)* — Free, no-signup fullscreen browser countdown timer designed for classrooms, study sessions, and ADHD/focus timeboxing.
  - *Best for:* Instant distraction-free visual countdowns on a study tab or projector without creating an account or installing software.
  - *Trade-off:* Countdown timer only — does not block websites or log browsing history; supported by non-intrusive ads.

---

## Practical Setup Guides

Step-by-step, copy-paste configurations for the most common real-world distraction problems:

1. **[How to Block YouTube Shorts, Instagram Reels & TikTok (Without Losing Study Videos)](guides/block-youtube-shorts-and-reels.md)**
   Copy-paste uBlock Origin filters, LeechBlock NG wildcard rules, and WebSite Locker category/quota setups.
2. **[Distraction-Free Exam Prep Setup (UPSC, JEE, NEET, A-Levels & Finals)](guides/exam-prep-distraction-free-setup.md)**
   A three-layer phone + browser + OS blueprint for high-stakes revision, plus a weekly 5-minute time-ledger audit.
3. **[Privacy-Friendly, No-Account Website Blockers](guides/privacy-friendly-no-account-blockers.md)**
   Why blockers require sensitive browser permissions, what to check before installing, and the best local-only alternatives that don't force accounts or subscriptions.
4. **[Zero-Extension Blocking: `/etc/hosts` & DNS-Level Filtering](guides/hosts-file-and-dns-blocking.md)**
   Exact `/etc/hosts` commands for macOS, Windows, and Linux (including DNS cache flushing and browser DoH caveats), plus NextDNS setup.

---

## WebSite Locker Alternatives & Head-to-Head Comparisons

If you are specifically shopping for a replacement for one of the mainstream blockers above, these focused comparison pages put **WebSite Locker** side by side with the tools people usually switch from — what carries over, what does not, and where each tool still wins:

- **[WebSite Locker alternatives — the full comparison shortlist](https://websitelocker.app/alternatives)** — every mainstream blocker mapped to the situation it fits best, in one place.
- **[Cold Turkey alternative](https://websitelocker.app/cold-turkey-alternative)** — a one-time-license desktop blocker compared feature by feature, including the platform gaps (Linux, Android) that change the math.
- **[Freedom alternative](https://websitelocker.app/freedom-alternative)** — cross-device session blocking without a recurring subscription or a cloud account.
- **[Opal alternative](https://websitelocker.app/opal-alternative)** — iPhone-style screen-time control extended to desktop, Android, and the router.
- **[Website blocker without a subscription](https://websitelocker.app/subscription-blocker-alternative)** — what a one-time license actually changes compared to per-month pricing.

*(Disclosure: the comparison pages above are maintained by the curator of this list, like WebSite Locker itself. Each page also links out to the competing tools it discusses and states where those tools are the stronger choice.)*

---

## How Tools Are Evaluated

Every tool in this list is checked against six practical questions:

1. **Does it actually work without nagging or paywall bait-and-switch?** Free-tier limits and subscription walls are stated plainly.
2. **Does it respect privacy?** We explicitly note whether an account is required and whether browsing history leaves your device.
3. **How well does it handle a weak moment at 11 PM?** We distinguish gentle nudges, friction delays, frozen rules, and OS-level hard locks.
4. **Can it block parts of a site instead of the whole domain?** Critical for YouTube Shorts vs. YouTube lectures, or Reddit feeds vs. specific documentation lookups.
5. **Does it give visibility into your habits?** Built-in time ledgers or intervention stats help users adjust rules based on reality rather than guesswork.
6. **Is it actively maintained?** Abandoned extensions and broken Manifest V2-only forks are excluded.

---

## Contributing

Found a great privacy-respecting blocker, noticed a pricing change, or want to share a tested filter rule? Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work under [CC0 1.0 Universal](LICENSE).
