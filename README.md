# 🛡️ CyberPulse Security — WordPress Security & Bot Protection

**Free WordPress security plugin. Blocks AI scrapers, brute force attacks, bots, XSS, SQL injection, and vulnerability scanners. 13 languages, real-time dashboard.**

[![Download](https://img.shields.io/badge/download-v5.9.2.1-blue.svg)](https://github.com/gataurus/cyberpulse/releases/latest)
[![WP Directory](https://img.shields.io/badge/WordPress-Directory-brightgreen.svg)](https://wordpress.org/plugins/cyberpulse)
[![License](https://img.shields.io/badge/license-GPL%20v2-green.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-7.4+-purple.svg)](https://php.net)
[![WordPress](https://img.shields.io/badge/WordPress-5.3+-blue.svg)](https://wordpress.org)
[![Languages](https://img.shields.io/badge/languages-13-orange.svg)](#-translations)

**Author:** [gataurus](https://github.com/gataurus)  
**Plugin Page:** [WordPress.org/plugins/cyberpulse](https://wordpress.org/plugins/cyberpulse)  
**Official Website:** [cyberpulse-security.com](https://cyberpulse-security.com/)  
**PRO Version:** [Upgrade to PRO](https://cyberpulse-security.com/#pricing)

---

## 🚀 Features

- 🤖 **AI Scraping Protection** — blocks GPTBot, ClaudeBot, PerplexityBot, CCBot, Bytespider
- 🛡️ **Server-level `.htaccess` Protection** — optional (opt-in) blocking of sensitive files and AI bots directly at the Apache/LiteSpeed level
- 🕵️ **Multi-Layer Bot Detection** — 20+ independent checks, including outdated browsers and Mac+Chrome antidetect detection
- ⚖️ **Weighted Bot Score with Challenge Band** — weak signals together lead to a proof-of-work check instead of an outright ban; the challenge now escalates (base difficulty 5 hex zeroes, up to 7 on repeat rounds)
- 🔐 **Brute Force Protection** — automatic permanent /24 subnet ban
- 🗄️ **Reliable Temporary Blocks** — stored in a dedicated database table (one row per block), so simultaneous blocks can never overwrite each other; mirrored to the option for rollback safety
- 🔒 **Force HTTPS** — automatic 301 redirect with proxy-loop protection
- ⏱️ **Smart Rate Limiting** — 100 req / 10 min absolute flood threshold; datacenter addresses limited to 30 req / 10 min
- 🚀 **Lightweight 403 Blocks** — HEAD requests, empty User-Agents and CLI scanners get a plain 403 under 1 KB instead of the full branded block page
- ⚡ **Faster Edge Sync** — new or lifted temporary blocks schedule a sync within 30–60 seconds instead of waiting for the 5-minute maintenance run
- 🗺️ **Offline Country Lookups** — bundled country table (252,603 prefixes) resolves visitor addresses locally, no third-party API call per request
- 🌍 **Datacenter Detection** — compact table built from live BGP announcements (38,353 prefixes), so rented servers are reliably identified as hosting
- 🎯 **Accurate Network Lookup** — "most specific prefix wins" rule, one-pass search window (0.3 ms per lookup)
- 🧱 **SQL Injection Detection** — URLs and form data scanned for `UNION SELECT`, stacked queries, time-based blind payloads, hex literals, `LOAD_FILE`, `INTO OUTFILE` — in the same pass as XSS
- 🛡️ **Security Headers** — `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `HSTS`, `X-XSS-Protection`, and CSP with `X-Frame-Options`; each independently switchable, with an option to keep them in `.htaccess` after deactivation
- 🛡️ **Custom Static 403 Page** — beautifully styled block page for server-level blocks
- ✂️ **File Editor Lock** — disables the built-in plugin/theme PHP editors (`DISALLOW_FILE_EDIT`, on by default), hiding both editor screens
- ⏱️ **REST API Rate Limiting** — 60 req/min for guests, 300 for logged-in users; whitelisted addresses, administrators and the server are exempt
- 👤 **User-Agent Statistics Toggle** — the per-UA counters can now be switched off, with a dedicated card on the Protection tab
- 📊 **Real-Time Dashboard** — hourly attack histogram, security score
- 🌍 **13 Interface Languages** — auto-detection (RU, EN, DE, FR, IT, ES, PT, NL, PL, TR, ZH, JA, KO)
- 🎨 **Dark & Light Theme** — CyberPulse Daylight for daytime work
- 📝 **Event Audit Log** — logins, settings changes, plugin activation
- 📧 **Email Attack Alerts**
- 🔍 **404 Scanner Detection** — auto-blocking
- 🧹 **Auto Log Cleanup**

Full feature list: [wordpress.org/plugins/cyberpulse](https://wordpress.org/plugins/cyberpulse)

---

## 📥 Download

**[Download latest release](https://github.com/gataurus/cyberpulse/releases/latest)**

Or install directly from WordPress admin: **Plugins → Add New → search "CyberPulse"**

---

## 📊 Changelog

### 5.9.2.1 — Maintenance & Interface Polish

* 🔧 **Maintenance and interface polish.**
* 🎨 **Empty logs** now use an icon for their subject instead of a generic bubble.
* 🛡️ **Security headers** gain five switches (`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `HSTS`, `X-XSS-Protection`) and an option to keep them in `.htaccess` after deactivation.
* 💾 **Saving** no longer reloads the page, and an unsaved-changes bar offers **Save** or **Discard**.

### 5.9.2.0 — Challenge Bypass Fix, SQLi Detection, REST Rate Limiting & New Languages

* 🔐 **Fixed: the block page could be used to walk around the firewall.** The 403 page carries a proof-of-work challenge, and passing it was treated as proof of good faith: the address got a 24-hour auto-whitelist entry — which the `.htaccess` generator also turned into an edge exemption — plus a 24-hour transient that skipped every check in the firewall. A scraper could solve the challenge once and then browse unmolested for a day, and repeat that per address. The reward is now split by what a challenge can and cannot lift:
  * **Not lifted:** a permanent ban, an active temporary block, a blacklisted User-Agent, an AI-crawler signature, hidden-file probing (`.env`, `.git`, `wp-config`), XSS and automated-tool signatures. Those are recorded evidence, and solving a challenge no longer erases them. A solved challenge also no longer clears a temporary block, so the punishment ladder cannot be walked out of through the block page.
  * **Lifted, once, for a short window:** only the weighted score band that produced the challenge page — the case the flow was built for, a real visitor whose connection looks like a datacenter.
  * A challenge no longer writes a whitelist entry at all, so it can no longer reach the `.htaccess` allow list. The exemption is a 15-minute transient, gated by `cybersec_human_grace_is_safe()`, which refuses it whenever any of the conditions above is true. Administrators unlocking a visitor from the emailed link are unaffected and still get their entry.
* ⚖️ **The challenge now escalates instead of costing the same every time.** The base difficulty rose from 4 to 5 hexadecimal zeroes (≈65k → ≈1M hashes), and an address that keeps coming back for a new challenge pays more on each round after the second (up to 7). The first two are deliberately unescalated: one challenge is the normal experience for a legitimate visitor behind a corporate VPN or a shared mobile address, and punishing that would recreate the false positives the challenge band exists to prevent.
* 🧱 **New: SQL injection detection.** Request URLs and form data are checked for SQL injection syntax — `UNION SELECT`, `SELECT … FROM`, stacked queries, time-based blind payloads (`SLEEP`, `BENCHMARK`, `WAITFOR DELAY`), hex literals, `LOAD_FILE` and `INTO OUTFILE` — in the same pass that already scanned for XSS, so both arrive through the same door and are checked together. Values are skipped unless they carry SQL punctuation, which keeps ordinary prose and passwords free of false positives; a match is logged with the signature that fired rather than a generic label.
* ✂️ **New: the built-in file editor can be turned off.** The plugin and theme PHP editors are a direct route from a hijacked administrator session to code execution, and an edit leaves no trace in the security log. The plugin now sets `DISALLOW_FILE_EDIT` (on by default) and hides both editor screens. A `DISALLOW_FILE_EDIT` already defined in `wp-config.php` is respected, and the setting can be switched off.
* 👤 **User-Agent statistics can now be switched off.** The per-User-Agent counters behind the "User-Agent: Blocking and Statistics" table were always collected, with no way to stop them or to see that they were being written at all. They now have their own card on the Protection tab, so a site that does not use the table can stop the writes, and the panel shows the current state. The table is capped at the 1,000 most frequent entries either way.
* ⏱️ **New: REST API rate limiting.** The batch endpoint had a limiter, but every other route was unlimited — `/wp-json/wp/v2/posts?per_page=100&offset=…` could be walked page by page to mirror an entire site, and the API was the cheaper door than the HTML pages, which were already rate-limited. Guests are now limited to 60 requests per minute and logged-in users to 300. The block editor and the mobile apps stay well inside those numbers; a mirroring script does not. Whitelisted addresses, administrators and the server are exempt, and the limiter throttles rather than bans, so a legitimate integration that briefly exceeds the limit is not locked out.
* 🌍 **New languages:** Turkish, Dutch, and Polish added — bringing the total to 13 supported languages.

### 5.9.1.9 — Crawler 403 Fix, Bundled Geo/DC Tables & Network Lookup Fix

* 🤖 **Fixed:** verified search engines could be blocked with 403. A crawler sends no `Accept-Language` header, and the browser check treated that as a bot signature, so a genuine Googlebot or YandexBot could be refused. A declared crawler identity is now recognised as a legitimate client. Whether the address really belongs to that crawler is still verified against its network, so a forged User-Agent gains nothing.
* 🗺️ **Country lookups no longer need the network.** The free build used to ask a third-party API for every country it displayed. It now ships the same bundled country table the PRO build uses (252,603 prefixes), so a visitor's address is resolved locally and is only sent to a geolocation provider when it is not in the table.
* 🌍 **Datacenter detection now covers real hosting address space.** The plugin used to rely on a hand-written list of 256 prefixes, which recognised only 0.2% of Amazon AWS, 0% of Oracle Cloud, 0% of Cloudflare and 2.7% of Microsoft Azure addresses. It now ships a compact table built from live BGP announcements (38,353 prefixes), so a rented server is identified as one.
* 🎯 **Fixed a wrong answer in the network lookup.** BGP prefixes nest — a /21 can contain a /24 owned by a different operator. The search could return the enclosing network instead of the specific one, and could miss an enclosing network entirely when it sat far back in the table. It now applies the same "most specific prefix wins" rule a router uses, and reads the search window in one pass (9× faster: 0.3 ms per lookup).
* 🔄 **The Chrome version floor is derived, not hardcoded.** The old fixed value (130) silently stops matching as Chrome advances, which let scrapers advertising a newer version through while flagging fewer and fewer real browsers. The floor now follows the actual release cadence and stays correct without maintenance.
* 🛡️ **Self-healing block table.** If the temporary-block table disappears (migration, partial restore, host move), the cached "table exists" verdict now resets instead of repeating a database error on every request.
* 🧹 **Cleaner uninstall.** Now also removes the highest-permaban marker and the seen-version flag, so a reinstall does not inherit state that hides the first alert or the upgrade notice.

### 5.9.1.8 — Content-Security-Policy Headers

* 🛡️ **Content-Security-Policy headers added.** The browser is now told which sources it may load scripts, styles, frames and connections from, so injected code cannot pull in a resource from an attacker's host. `X-Frame-Options` ships with it. Off by default, and deliberately permissive for HTTPS sources so CDNs and embedded players keep working.

### 5.9.1.7 — Reliable Temporary Blocks & Cleanup

* 🗄️ **Temporary blocks now live in a dedicated database table** instead of one option row. Every block is its own row, so two simultaneous blocks can no longer overwrite each other — previously the loser's block simply disappeared. The upgrade copies the existing blocks into the table on the first admin visit; the option keeps being written as a mirror, so a rollback to an older build still finds every block, and if the table cannot be created the plugin falls back to the option and behaves exactly as before.
* ⚡ **Temporary blocks:** the expired-block cleanup now takes the write mutex before reading the list. Previously it scanned first and locked only the write, so a block created in between was overwritten by the stale snapshot.
* 🧹 **Cleanup:** removed eleven unused helper functions left over from earlier releases (old diagnostics, the pre-proof-of-work unblock-token generator, an unused UA-stats rebuilder). No behaviour change.
* 🎨 **Assets:** added a new plugin icon.

### 5.9.1.6 — Faster Sync, Lightweight Blocks & Stricter Rate Limits

* ⚡ **Faster sync:** New or lifted temporary blocks mark the edge list as stale and schedule a sync within 30–60 seconds instead of waiting for the five-minute maintenance run.
* 🚀 **Lightweight blocks:** HEAD requests, empty User-Agents and command-line scanners (`curl`, `wget`, `python-requests`, `sqlmap`, `nmap`, etc.) receive a plain `403 Forbidden` under 1 KB instead of the full branded block page.
* ⚡ **Rate limits:** The absolute flood threshold is now **100 requests / 10 minutes**, and datacenter addresses are limited to **30 / 10 minutes**. Verified search engines, whitelisted addresses, administrators and the server itself stay exempt.

### 5.9.1.5 — Security Hardening & Performance

* 🔒 **Security:** Fake bots can no longer slip through. A crawler name in the User-Agent is no longer a free pass — known crawlers must come from their own domains and network (ASN), and spoofed search engines are rejected.
* 🔒 **Security:** Login page, XML-RPC, admin pages, and the REST API are now checked early. Previously the main protection layer never saw these requests.
* 🛡️ **Data safety:** Background code can no longer wipe permanent bans. Any automatic cleanup that would remove more than 25 records is refused and written to the audit log. Only an administrator can remove bans in bulk.
* ⚡ **Speed:** Obvious bots no longer pay for a full WordPress load — cheap checks run first.
* ⚡ **Speed:** Rate limits, flood counters, and log deduplication moved to a fast cache layer, so a busy site stops writing to the database on every page view.
* ⚡ **Speed:** Heavy admin files load only where they are needed, and dashboard counters are cached.
* 🎨 **Interface:** Unban and delete actions work without reloading the page — the row disappears, scroll position is kept, and results are announced politely instead of blocking alerts. Everything still works without JavaScript.
* 🎨 **Interface:** The Permaban tile updates instantly after an unban and shows a real breakdown of single addresses and ranges.
* ⚡ **Rate limiting:** The effective default is **20 requests per minute**. Builds that stored the old 40 value are migrated to 20, because the duplicate check that used to halve it has been removed.

### 5.9.1.4 — Major UI Overhaul & Security Fixes

* 🎨 **Major UI Overhaul:** Completely redesigned plugin interface to match the premium "CyberPulse" branding. Enjoy a refreshed dark theme and a fully reworked light theme ("CyberPulse Daylight") with a refined color palette, polished grid backgrounds, smoother transitions, and improved overall visual stability.
* 🔒 **Security:** Prevented spoofed search engine User-Agents (e.g., fake Googlebot) from accessing sensitive files like `.env`, `config.yml`, or `wp-config.php.bak`. Hidden file pattern checks now run before the search bot whitelist.
* 🎨 **Visual Log Analysis:** Tracked page logs are now highly informative. IPs are highlighted in yellow, URLs in green, and Referers in blue for instant visual parsing.
* 🤖 **Bot Detection:** Added 9 Joomla/Drupal scanner signatures (`/administrator/components/com_*`, `/plugins/editors/*`, `/sites/default/*`, `/templates/system/*`, `/modules/mod_*`, etc.) to the hidden-file scanner. Joomla-targeting bots that hit 404s on WordPress sites are now blocked at first request instead of being counted toward the 404 threshold.
* ⚡ **Reliability:** Geo-location lookups now use a 5-second timeout (was 2s), so the ip-api.com service can respond under load without being incorrectly marked as down.
* 🐛 **Fixed:** Legit bot cache is now keyed by IP + User-Agent instead of just IP. This prevents a malicious scanner from inheriting whitelist status if it uses the same IP as a legitimate crawler.
* 🐛 **Fixed:** Flood attack auto-permaban now reliably triggers even if the repeat offender counter fails to increment due to DB race conditions. IPs exceeding the rate limit by 5+ requests are now instantly escalated to a permanent subnet ban.

<details>
<summary>📜 <b>Click to view older releases (5.9.1.3 and below)</b></summary>

### 5.9.1.3 — Rate Limiting, Static 403 Page & Force HTTPS

* ⚡ **Performance:** Lowered the default Rate Limiting threshold from 60 to 40 requests per minute. Added a smart collapsible guide in the UI to help users choose the right value (with CGNAT and mobile carrier warnings).
* 🛡️ **Custom Static 403 Page:** When `.htaccess` protection blocks a bot, it now displays a beautifully styled `cyberpulse-403.html` page instead of the hosting provider's default error page.
* 🔧 **Better UX:** Replaced the "Back to Home" button with a "Refresh Page" button on the static block page, which is more useful for temporary blocks.
* 🔒 **New Free Feature:** Force HTTPS 301 redirect with proxy-loop protection, full-width UI, and translations for all supported languages.
* 🤖 **Bot Detection:** Added outdated browser protection. Chrome < 90, Firefox < 90, and Safari < 14 are now flagged as bot signatures in the anomaly check (with exemptions for mobile devices and legitimate forks).
* 🛡️ **SEO Crawler Toggle:** Added a new opt-in option in `.htaccess` settings to optionally block SEO crawlers (Ahrefs, Semrush, Moz) at the server level.
* 🔒 **Security:** Added an early bypass for critical SEO and monetization files (`ads.txt`, `app-ads.txt`, `robots.txt`, `favicon.ico`, `sellers.json`, `security.txt`, and `/.well-known/`). Prevents AdSense/Let's Encrypt false positives. Fixed a bypass vulnerability in the URI check.

### 5.9.1.2 — Configurable AI Bot Protection & Hardened `.htaccess`

* 🤖 **AI Bot Protection is Now Configurable.** Added two independent toggles so you control exactly what gets blocked.
  * 🧠 **AI Training Bots (default ON)** — Blocks bots that only download your content to train AI models (GPTBot, CCBot, Google-Extended, ClaudeBot, Bytespider, Amazonbot, etc.).
  * 🔍 **AI Search Bots (default OFF)** — Blocks bots that index your site for AI search engines (OAI-SearchBot, ChatGPT-User, PerplexityBot, Amzn-SearchBot, etc.). Enable this if you want the old strict behavior.
* 🆕 **Expanded Signature Database** — Added newly discovered AI bots to the detection map: `DuckAssistBot` (DuckDuckGo), `Amzn-User` (Amazon), `Grok-DeepSearch` (xAI), `QwenBot` (Alibaba), `DeepSeekBot`, `xAI-Crawler`, and `cohere-training-data-crawler`.
* 🛡️ **Hardened `.htaccess` Protection:**
  * **Regex Fix:** Fixed a critical bug where a space in the `IAS Crawler` signature could crash Apache (500 Error). Spaces are now properly converted to `\s+`.
  * **Config Protection:** Added rules to block direct access to `.htaccess`, `.htpasswd`, and `.user.ini` files, including their backups.
  * **wp-config Backups:** Improved the regex to reliably block `wp-config.php.bak`, `wp-config.php.zip`, etc.
  * **Server-Aware UI:** The `.htaccess` settings panel now detects nginx or read-only setups and disables the checkbox if the rules cannot be applied.

### 5.9.1.1 — Security & Reliability Hotfix

* 🔒 **Security:** User-Agent validation rewritten — hardcoded Chrome version threshold replaced with behavioural verification (Sec-Fetch-*, Client Hints, Accept-Language).
* 🤖 **Bot Detection:** Added WebView whitelist (Instagram, Facebook, TikTok, Telegram, Snapchat, Pinterest, LinkedIn, WeChat, LINE, KakaoTalk, Viber, Twitter) to prevent false positives on mobile in-app browsers.
* ⚡ **Reliability:** Temporary blocks now survive `alloptions` cache invalidation — fixes rare cases where a blocked IP was allowed again within seconds.

### 5.9.1.0 — Security Hardening & Performance

* 🔒 **Security:** AI scraper check now runs first, before the human-test window. Bots that pass the captcha once are still checked against AI signatures on every subsequent request. Admin IPs remain exempt.
* 🔒 **Security:** Request flood protection now issues temporary blocks for heuristic evidence (traffic spike, datacenter IP) and reserves permanent subnet bans for repeat offenders only — reduces false positives without weakening the protection.
* 🔒 **Reliability:** Server IP is now re-validated every 24 hours instead of being cached indefinitely. A hosting migration or proxy change is picked up automatically, and private/reserved addresses from reverse-proxy setups are rejected at every step.
* ⚡ **Performance:** Radically optimized admin panel loading by eliminating blocking GeoIP requests, implementing smart log reading (200KB) with a 1000-row display limit to prevent UI freezing (full files are still processed during download/copy).
* ⚡ **Performance:** Log writes are now **~50× faster** on busy sites, with **~5× lower memory** use during rotation. Leftover `.log.1` files from older versions are cleaned up automatically.

</details>

---

## 🔓 Upgrade to PRO

| Feature | 🆓 Free | 🛡️ PRO |
|---------|:-------:|:-------:|
| 🤖 Bot Blocking by User-Agent | ✅ | ✅ |
| 🚫 HTTP/1.0 Scanner Blocking | ✅ | ✅ |
| 🔍 Suspicious Headers Check | ✅ | ✅ |
| 🛡️ Brute Force Protection (wp-login, XML-RPC) | ✅ | ✅ |
| 📁 WordPress System Files Hiding | ✅ | ✅ |
| ⏱️ Rate Limiting (flood control) | ✅ | ✅ |
| ✅ IP Whitelist (manual + auto) | ✅ | ✅ |
| 📧 Email Attack Notifications | ✅ | ✅ |
| 🗑️ Auto Log Cleanup | ✅ | ✅ |
| 📊 Admin Security Widget | ✅ | ✅ |
| 🔒 Force HTTPS | ✅ | ✅ |
| 🧪 Automated Security Test (17 tests) | ✅ | ✅ |
| 🤖 AI Scraping Protection | ✅ | ✅ |
| 🛡️ XSS & Hidden Files Protection | ✅ | ✅ |
| 🔗 Referer Check | ✅ | ✅ |
| 🚫 404 Detection (vulnerability scanners) | ✅ | ✅ |
| 🔵 URL Firewall | ✅ | ✅ |
| 🚫 User-Agent Blacklist | ✅ | ✅ |
| 📋 Event Feed (audit log) | ✅ | ✅ |
| 🔒 Secure Cookies | ✅ | ✅ |
| 🛡️ Content Security Policy (CSP) | ✅ | ✅ |
| 🛡️ Security Headers (HSTS, X-Frame-Options, Referrer-Policy, Permissions-Policy) | ✅ | ✅ |
| ✂️ File Editor Lock (`DISALLOW_FILE_EDIT`) | ✅ | ✅ |
| 🔌 REST API Rate Limiting | ✅ | ✅ |
| **🔓 PRO Features** | | |
| 🧠 Visitor Behavioral Analysis | ❌ | ✅ |
| ☁️ Cloudflare Turnstile (smart captcha) | ❌ | ✅ |
| 🔐 Two-Factor Authentication (2FA) | ❌ | ✅ |
| 🛡️ DDoS Protection (Advanced) | ❌ | ✅ |
| 🌍 Geo-Blocking by Country | ❌ | ✅ |
| 📝 Content Copy Protection | ❌ | ✅ |
| 📊 File Integrity Monitoring | ❌ | ✅ |
| 🔍 Malware Scanner | ❌ | ✅ |
| 🚫 Advanced SQL Injection Protection | ❌ | ✅ |
| 🛡️ WAF — Request Exploit Protection | ❌ | ✅ |
| 📤 File Upload Protection | ❌ | ✅ |
| 📧 Weekly Security Report | ❌ | ✅ |
| 💾 File System Protection | ❌ | ✅ |
| 🕷️ SEO Crawler Blocking | ❌ | ✅ |
| 📧 Anti-Spam (comments, registrations) | ❌ | ✅ |
| 🌐 Pulse Sync — Global Threat Network | ❌ | ✅ |
| 👻 Ghost IP Protection | ❌ | ✅ |
| 🔒 Security Admin PIN (settings lock) | ❌ | ✅ |
| 🧬 WordPress Core Integrity Check | ❌ | ✅ |
| 🛡️ Threat Intelligence (global threat database) | ❌ | ✅ |

**[View PRO plans & pricing](https://cyberpulse-security.com/#pricing)** — from $10/month.

---

## 🌐 Official Website

Visit **[cyberpulse-security.com](https://cyberpulse-security.com/)** for:
- 📊 Full Free vs PRO comparison table
- 💰 Pricing plans in multiple currencies
- ❓ FAQ and documentation
- 📧 Support contact

---

## 📄 License

GNU General Public License v2.0 — see [LICENSE](LICENSE)

---

**🛡️ Developed by [gataurus](https://github.com/gataurus) | [cyberpulse-security.com](https://cyberpulse-security.com/)**
