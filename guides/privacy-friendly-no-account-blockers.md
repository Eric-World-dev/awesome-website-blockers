# Privacy-Friendly, No-Account Website Blockers

[← Back to Awesome Website Blockers](../README.md)

There is an awkward irony in the productivity software market: **to block distracting websites, a browser extension has to inspect the URL of every tab you open.**

That makes website blockers one of the highest-trust categories of software you can install—yet many popular extensions require creating a cloud account, ship opaque analytics SDKs, or lock basic features behind $8–$20/month subscriptions for logic that runs entirely on your own device.

This guide explains what to check before installing any blocker, why you rarely need a cloud subscription, and which no-account, local-storage tools are worth trusting.

---

## Why Website Blockers Carry Unique Privacy Risk

To redirect or time-limit a page, a browser extension typically requests permissions such as:
- `tabs` or `webNavigation` (reads the URL of pages you visit)
- `declarativeNetRequest` (blocks or redirects network requests without reading page body content)
- `storage` (saves your rules and optionally time stats)
- `<all_urls>` or broad host permissions (needed if the extension injects a block overlay or time widget on sites)

None of those permissions are malicious by themselves—a legitimate blocker genuinely needs URL access to know whether you opened `reddit.com`. **The risk is what happens to that URL stream after the extension reads it:**
- Does the extension send visited domains to a remote server for "cloud sync", "insights", or "categorization"?
- Does it require an email/Google sign-in just to block five websites on one laptop?
- Has the extension ever changed ownership (a common vector in Chrome Web Store buyouts where previously clean extensions silently add affiliate injection or telemetry)?

---

## 5-Point Privacy Checklist Before Installing Any Blocker

1. **Check Chrome Web Store / AMO "Privacy practices" tab:** Look for clear "Data is not collected" or strictly necessary local declarations. Be cautious of vague clauses allowing "browsing history" sharing with third parties.
2. **Test offline behavior:** Disconnect Wi-Fi and open the extension. A genuine local blocker should add rules, trigger locks, and display stats completely offline.
3. **Prefer `declarativeNetRequest` (Manifest V3) or open-source code:** Open-source projects let independent reviewers verify there are no hidden network calls.
4. **Question why an account is mandatory:** Cross-device sync between an iPhone and a Windows PC legitimately needs a server. Single-browser blocking and time tracking on one laptop **does not**.
5. **Watch the pricing model:** Recurring subscriptions make sense for hosted infrastructure (e.g., encrypted DNS servers like NextDNS or multi-device cloud relays like Freedom). For a local browser extension, free/open-source or a transparent one-time purchase avoids subscription fatigue.

---

## Shortlist: No-Account, Local-Storage Website Blockers

| Tool | Type | Open Source? | Account Required? | Where Data Lives | Pricing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[LeechBlock NG](https://www.proginosko.com/leechblock/)** | Browser extension (Chrome, Firefox, Edge, Safari) | **Yes** (MPL-2.0) | No | Local browser storage (optional browser sync) | **100% Free** |
| **[SelfControl](https://selfcontrolapp.com/)** | macOS desktop app | **Yes** (GPL) | No | Local macOS system only | **100% Free** |
| **[Cold Turkey Blocker](https://getcoldturkey.com/)** | Windows & macOS desktop app | No | No | Local machine | Freemium + **One-time Pro** (~$45) |
| **[WebSite Locker](https://websitelocker.app/?ref=github_awesome)** *(curator)* | Chrome / Chromium extension | No | No | Local (`chrome.storage.local`, CSV export) | Freemium + **One-time Pro** |
| **[StayFocusd](https://www.stayfocusd.com/)** | Chrome extension | No | No | Local browser storage | **Free** |
| **[uBlock Origin](https://ublockorigin.com/)** | Content blocker (custom feed-hiding rules) | **Yes** (GPL-3.0) | No | Local browser storage | **100% Free** |
| **`/etc/hosts`** | Built-in OS file (Win/Mac/Linux) | OS-native | No | Plain text file on your disk | **100% Free** |

### Need Pure Local Time Tracking Too?
- **[ActivityWatch](https://activitywatch.net/)** — Free, open-source, cross-platform automated time tracker (Windows, macOS, Linux, Android). Keeps 100% of window and browser activity on your own disk.
- **[WebSite Locker](https://chromewebstore.google.com/detail/hngbkmjophpbjgfkpcjnelkmmlinbhmg?utm_source=github&utm_medium=readme&utm_campaign=awesome_blockers)** *(Disclosure: maintained by the curator of this list)* — Combines blocking with a free local browser time ledger stored in `chrome.storage.local` with CSV export, so you don't need to install a separate cloud tracker just to see daily/weekly site totals.

---

## When Paying for a Cloud Account Actually Makes Sense

Privacy minimalism shouldn't become dogma—there are two valid reasons to accept an account/cloud service:
1. **Multi-device sync you genuinely use:** If you routinely bounce between an iPhone, an iPad, and a work laptop and want one button to lock all three simultaneously, cloud-backed tools like **[Freedom](https://freedom.to/)** or **[Opal](https://www.opal.so/)** solve a real sync problem.
2. **Network-level DNS filtering:** **[NextDNS](https://nextdns.io/)** requires an account to manage your DNS profile, *but* lets you set log retention to **disabled (no logs stored)** while giving you router-wide and mobile blocking with zero browser extensions. (And if you want zero cloud at all, self-host **[Pi-hole](https://pi-hole.net/)** or **[AdGuard Home](https://adguard.com/en/adguard-home/overview.html)** at home.)
