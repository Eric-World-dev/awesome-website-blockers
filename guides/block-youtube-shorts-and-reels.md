# How to Block YouTube Shorts, Instagram Reels & TikTok (While Keeping Study Videos)

[← Back to Awesome Website Blockers](../README.md)

The hardest modern distraction problem is **mixed-utility platforms**. You can't simply block `youtube.com` if you rely on MIT OpenCourseWare, coding tutorials, or exam lectures—yet a single click on the Shorts shelf or an algorithmic recommendation can quietly burn 90 minutes.

Below are three battle-tested ways to kill short-form video feeds **without breaking long-form learning videos**, ordered from lightest cosmetic filtering to strict timed/frozen locks.

---

## Method 1: uBlock Origin Cosmetic & Network Filters (Free, Open Source)

If you already use **[uBlock Origin](https://ublockorigin.com/)** (recommended on Firefox or Chromium browsers that support it), you can strip Shorts and Reels straight out of the page DOM and block direct `/shorts/` navigation.

### How to apply
1. Open uBlock Origin **Dashboard → My filters**.
2. Paste the rules below and click **Apply changes**.

### YouTube Shorts (hide shelves, sidebar tab, channel Shorts tab & block `/shorts/` URLs)

```adblock
! Hide YouTube Shorts shelf on Home, Subscriptions & Search
youtube.com##ytd-rich-shelf-renderer[is-shorts]
youtube.com##ytd-reel-shelf-renderer
youtube.com##grid-shelf-view-model:has(a[href^="/shorts/"])

! Hide Shorts button in left navigation sidebar & mini-guide
youtube.com##ytd-guide-entry-renderer a[title="Shorts"]:upward(ytd-guide-entry-renderer)
youtube.com##ytd-mini-guide-entry-renderer a[title="Shorts"]:upward(ytd-mini-guide-entry-renderer)

! Hide Shorts tab on channel pages
youtube.com##yt-tab-shape[tab-title="Shorts"]

! Hide individual Shorts cards in search results and feeds
youtube.com##ytd-video-renderer:has(a[href^="/shorts/"])
youtube.com##ytd-rich-item-renderer:has(a[href^="/shorts/"])

! Hard-block navigating directly to any /shorts/ URL (keeps /watch?v=... working)
||youtube.com/shorts/$document
||m.youtube.com/shorts/$document
```

### Instagram Reels & Explore (keep DMs and profile pages usable)

```adblock
! Hide Reels & Explore icons in Instagram navigation
instagram.com##a[href="/reels/"]:upward(div)
instagram.com##a[href="/explore/"]:upward(div)

! Block direct navigation to Reels
||instagram.com/reels/$document
||instagram.com/reel/$document
```

### Facebook Reels

```adblock
! Hide Facebook Reels nav links & block /reel/ URLs
facebook.com##a[href*="/reel/"]:upward(div[role="article"])
||facebook.com/reel/$document
||facebook.com/reels/$document
```

### TikTok (block completely on desktop)

```adblock
||tiktok.com^$document
```

- **Pros:** Zero extra extensions, 100% open source, keeps `youtube.com/watch?v=...` and playlists completely untouched.
- **Cons:** Not a strict lock—takes 2 clicks to disable uBlock Origin during a weak moment, and YouTube occasionally renames DOM elements.
- **Bonus companion:** Pair with **[Unhook](https://unhook.app/)** if you also want one-click toggles for YouTube's Home Feed, Recommended Sidebar, and Comments.

---

## Method 2: LeechBlock NG Wildcard Rules (Free, Open Source, Granular Schedules)

If you want **scheduled blocking, daily quotas, and lock-out protection** (password or random 32-character code before editing rules), **[LeechBlock NG](https://www.proginosko.com/leechblock/)** handles path-level blocking cleanly.

### Setup: Block Shorts, Reels & TikTok 24/7 while keeping YouTube lectures open

1. Open **LeechBlock NG Options → Block Set 1** (name it `Short-Form Video`).
2. In **Enter the domain names of the sites to block**, paste:

```text
youtube.com/shorts/*
m.youtube.com/shorts/*
instagram.com/reels/*
instagram.com/reel/*
facebook.com/reel/*
facebook.com/reels/*
tiktok.com
```

3. Set **When to block**: `All Day` (or e.g. `0000-2400`), every day (`Sun–Sat`).
4. Under **Access Control** (General tab), enable **Require a random access code** (32 or 64 characters) for changing options when a block is active.

### Bonus Setup: Block YouTube Home Feed but Allow Direct Study Links & Search

Create **Block Set 2** (`YouTube Browsing`) with exception rules (`+` means allow):

```text
youtube.com
+youtube.com/watch*
+youtube.com/playlist*
+youtube.com/results*
```

> **Tip:** LeechBlock NG processes exception rules (`+`) after block rules, so landing on `youtube.com/` gets blocked immediately while clicking a lecture link or searching directly still works.

- **Pros:** Free, open source (MPL-2.0), works across Chrome, Firefox, Edge, Brave, and Safari; much harder to turn off casually than uBlock filters.
- **Cons:** Plain settings interface; no built-in visual time ledger or pre-built category packs.

---

## Method 3: WebSite Locker Category + Quota + Freeze Setup (Chrome / Chromium)

*(Disclosure: [WebSite Locker](https://websitelocker.app/?ref=github_awesome) is maintained by the curator of this repository.)*

If you use Chrome/Chromium and want **one-click short-video rules plus a local time ledger** (so you can actually see how many hours per week YouTube/TikTok cost you) without creating an account or paying a monthly subscription:

1. Install **[WebSite Locker](https://chromewebstore.google.com/detail/hngbkmjophpbjgfkpcjnelkmmlinbhmg?utm_source=github&utm_medium=readme&utm_campaign=awesome_blockers)** (works immediately without sign-up; all time stats stay in `chrome.storage.local`).
2. **Free setup (URL / domain rules + Silver lock):**
   - Add rules for `tiktok.com` and specific short-video paths/domains, or give `youtube.com` a **daily quota** (e.g., 20 minutes/day) while keeping your study portals open.
   - Choose **Silver lock** (forces a 20-second impulse countdown + typing a short sentence before any 5-minute exemption). Most autopilot clicks evaporate inside those 20 seconds, and every exemption is logged in the local time ledger.
3. **Strict setup (Pro, one-time unlock):**
   - Enable the pre-built **Short Videos** category (covers YouTube Shorts, Instagram Reels, Facebook Reels, and TikTok in one rule).
   - Pair it with **Gold lock**, which **freezes the rule for 7 days** from creation—no editing, pausing, or skipping until the timer expires.

- **Pros:** No account needed, free built-in local time ledger + CSV export, progressive lock tiers (Iron / Silver / Gold 7-day freeze), one-time Pro option.
- **Cons:** Chromium-only (no Firefox or mobile); Gold lock and category bundles require Pro.

---

## Which Approach Should You Pick?

| Scenario | Best Choice |
| :--- | :--- |
| You only want Shorts hidden from YouTube UI and rarely override your own rules | **uBlock Origin** filters (+ **Unhook**) |
| You use Firefox or want free, open-source path rules with `+allow` exceptions | **LeechBlock NG** |
| You use Chrome and want a local time ledger + 20s cooldown / 7-day rule freeze with no account | **WebSite Locker** *(curator)* |
| You keep opening Safari/Edge or your phone to watch TikTok anyway | Add **Cold Turkey Blocker** (desktop) + **NextDNS** (blocks TikTok network-wide) |

> **Remember:** DNS blockers like NextDNS can block `tiktok.com` completely across every device, **but they cannot separate `youtube.com/shorts` from `youtube.com/watch`** because DNS only sees domain names, not URL paths. For YouTube Shorts specifically, you need a browser-layer tool (Method 1, 2, or 3).
