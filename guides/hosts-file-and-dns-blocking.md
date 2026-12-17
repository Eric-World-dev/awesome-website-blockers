# Zero-Extension Blocking: `/etc/hosts` & DNS-Level Filtering

[← Back to Awesome Website Blockers](../README.md)

Don't want to install *any* browser extension or background desktop app? You can block distracting websites across **every browser and app on your machine** using two built-in layers of the internet: your operating system's **hosts file** and **DNS filtering**.

> **Important limitation upfront:** Both `/etc/hosts` and DNS operate strictly at the **domain level** (e.g., `tiktok.com` or `reddit.com`). They **cannot** block a sub-path like `youtube.com/shorts` while leaving `youtube.com/watch` open. For path-level rules, combine this with a browser tool from the [YouTube Shorts & Reels guide](block-youtube-shorts-and-reels.md).

---

## Part 1: Blocking Sites via the OS Hosts File (Free, Zero Software)

Your OS checks the local `hosts` file before querying external DNS servers. Pointing a domain to `0.0.0.0` (IPv4) and `::` (IPv6) immediately makes it unreachable.

### Step 1: Open the hosts file as Administrator / root

- **macOS & Linux:**
  ```bash
  sudo nano /etc/hosts
  ```
- **Windows:**
  1. Press **Start**, type **Notepad**, right-click it, and choose **Run as administrator**.
  2. Open `C:\Windows\System32\drivers\etc\hosts` (change the file filter dropdown from `Text Documents (*.txt)` to `All Files (*.*)`).

### Step 2: Add domains (include `www.` and mobile subdomains + IPv6)

Append a clean, commented block at the bottom of the file:

```hosts
# --- Focus Blocklist (Start) ---
0.0.0.0 tiktok.com
0.0.0.0 www.tiktok.com
0.0.0.0 m.tiktok.com
:: tiktok.com
:: www.tiktok.com

0.0.0.0 instagram.com
0.0.0.0 www.instagram.com
:: instagram.com
:: www.instagram.com

0.0.0.0 x.com
0.0.0.0 www.x.com
0.0.0.0 twitter.com
0.0.0.0 www.twitter.com
:: x.com
:: www.x.com

0.0.0.0 reddit.com
0.0.0.0 www.reddit.com
0.0.0.0 old.reddit.com
:: reddit.com
:: www.reddit.com
# --- Focus Blocklist (End) ---
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in `nano`).

### Step 3: Flush your DNS cache

Changes often appear cached until you clear OS and browser DNS caches:

- **macOS:**
  ```bash
  sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
  ```
- **Windows (Command Prompt as Administrator):**
  ```cmd
  ipconfig /flushdns
  ```
- **Linux (systemd-resolved):**
  ```bash
  sudo resolvectl flush-caches
  ```
- **Chrome / Chromium internal DNS cache:** Open `chrome://net-internals/#dns` and click **Clear host cache**, then restart the browser.

### Crucial Gotcha: Browser DNS-over-HTTPS (DoH) Can Bypass `/etc/hosts`!

Modern browsers (Chrome, Firefox, Edge, Brave) sometimes enable **Secure DNS / DNS-over-HTTPS (DoH)** using Cloudflare or Google DNS directly, which can bypass local `/etc/hosts` rules depending on OS integration.

- **Chrome / Edge / Brave:** Go to `Settings → Privacy and security → Security → Use secure DNS`. Set it to **With your current service provider** (or disable custom DoH if using `/etc/hosts`).
- **Firefox:** Go to `Settings → Privacy & Security → DNS over HTTPS` and set it to **Off** (or add excluded domains) if Firefox ignores `/etc/hosts`.

### Making `/etc/hosts` Harder to Undo
Anyone with `sudo`/admin rights can edit `/etc/hosts` back in 30 seconds. If you want an unbreakable hosts-file lock for a fixed timer on macOS, **[SelfControl](https://selfcontrolapp.com/)** automates this safely with a tamper-resistant timer. On Windows/macOS with schedules, **[Cold Turkey Blocker](https://getcoldturkey.com/)** handles the lock automatically.

---

## Part 2: DNS-Level Filtering with NextDNS (Phones + Laptops + Router)

If you want to block short-video apps (TikTok, Instagram, Snapchat), social media, gaming, or adult sites across **both your phone and your laptop**—without maintaining massive domain lists by hand—DNS filtering is far cleaner than editing `/etc/hosts`.

### Why NextDNS works well for digital wellbeing
**[NextDNS](https://nextdns.io/)** is free up to **300,000 queries/month** (usually plenty for one person's phone + laptop; Pro is $19.90/year for unlimited queries) and supports encrypted DNS (DoH/DoT) natively on iOS, Android, macOS, Windows, Linux, and routers.

### 5-Minute Setup
1. Create a profile at [nextdns.io](https://nextdns.io/).
2. **Privacy option:** Go to the **Settings** tab → turn **Disable Logs** ON if you don't want DNS query logs stored.
3. **One-click app/category blocking:** Go to **Parental Control**:
   - Under **Websites, Apps & Games**, toggle ON services you want blocked completely (e.g., **TikTok**, **Instagram**, **Reddit**, **Twitch**, **Discord**). NextDNS automatically maintains all CDN and API domains used by the mobile apps too.
   - Under **Categories**, toggle ON **Porn** / **Gambling** / **Social Networks** as needed.
   - Optional: Set **Recreation Time** if you want blocked services to automatically unlock for e.g. `19:00–20:30` daily.
4. **Custom domains:** Add any remaining distracting domains under the **Denylist** tab.
5. **Install on your devices:** Follow the **Setup** tab—on iOS/macOS it installs a native Apple configuration profile; on Android 9+ you simply paste your Private DNS hostname into *Settings → Network & internet → Private DNS*.

---

## Part 3: 100% Self-Hosted DNS (Zero Cloud)

If you run a Raspberry Pi, mini-PC, or home NAS and want complete local ownership for your entire household Wi-Fi:

- **[Pi-hole](https://pi-hole.net/)** — Mature, lightweight DNS sinkhole with community blocklists and per-client group rules (e.g., stricter blocklists for kids' devices or study laptops).
- **[AdGuard Home](https://adguard.com/en/adguard-home/overview.html)** — Single-binary self-hosted DNS server with built-in one-click "Blocked Services" toggles (TikTok, YouTube, Instagram, Reddit, etc.) and native DoH/DoT support.

> **Pair with a browser blocker when needed:** Use `/etc/hosts` or DNS to permanently eliminate platforms you *never* need (TikTok, adult sites, gambling, clickbait news), and use a browser extension like **LeechBlock NG** or **WebSite Locker** for mixed-utility sites where you still need path-level rules, daily quotas, or a local time ledger.
