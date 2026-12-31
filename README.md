<p align="center">
  <img src="https://ps.w.org/cyberpulse/assets/banner-1544x500.png" alt="CyberPulse Security — WordPress Security &amp; Bot Protection" width="100%">
</p>

# 🛡️ CyberPulse Security — WordPress Security & Bot Protection

**Free WordPress security plugin. Blocks AI scrapers, brute force attacks, bots, XSS, SQL injection, and vulnerability scanners. 13 languages, real-time dashboard.**

[![Download](https://img.shields.io/badge/download-v5.9.2.9-blue.svg)](https://github.com/gataurus/cyberpulse/releases/latest) [![WP Directory](https://img.shields.io/badge/WordPress-Directory-brightgreen.svg)](https://wordpress.org/plugins/cyberpulse) [![License](https://img.shields.io/badge/license-GPL%20v2-green.svg)](LICENSE) [![PHP](https://img.shields.io/badge/PHP-7.4+-purple.svg)](https://php.net) [![WordPress](https://img.shields.io/badge/WordPress-5.3+-blue.svg)](https://wordpress.org) [![Languages](https://img.shields.io/badge/languages-13-orange.svg)](#-features)

**Author:** [gataurus](https://github.com/gataurus)

**Plugin Page:** [WordPress.org/plugins/cyberpulse](https://wordpress.org/plugins/cyberpulse)

**Official Website:** [cyberpulse-security.com](https://cyberpulse-security.com/)

**PRO Version:** [Upgrade to PRO](https://cyberpulse-security.com/#pricing)

---

## 🚀 Features

### Core protection (FREE)

- 🤖 **AI Scraping Protection** — blocks GPTBot, ClaudeBot, PerplexityBot, CCBot, Bytespider, Google-Extended, Applebot-Extended, Meta-ExternalAgent, Qwen, Ernie, DeepSeek and KimiBot
- 🛡️ **Server-level `.htaccess` Protection** — optional (opt-in) blocking of sensitive files and AI bots directly at the Apache/LiteSpeed level
- 🕵️ **Multi-Layer Bot Detection** — 20+ independent checks, including outdated browsers and Mac+Chrome antidetect detection
- ⚖️ **Weighted Bot Score with Challenge Band** — weak signals together lead to a proof-of-work check instead of an outright ban; the challenge escalates (base difficulty 5 hex zeroes, up to 7 on repeat rounds)
- 🔒 **Brute Force Protection** — automatic permanent /24 subnet ban
- 🗄️ **Reliable Temporary Blocks** — stored in a dedicated database table (one row per block), so simultaneous blocks can never overwrite each other; mirrored to the option for rollback safety
- 🔐 **Force HTTPS** — automatic 301 redirect with proxy-loop protection
- ⏱️ **Smart Rate Limiting** — configurable global limit (default 45 req/min), with instant permaban escalation for severe bursts (`>= 2×` limit) or repeat offenders
- 🚀 **Lightweight 403 Blocks** — HEAD requests, empty User-Agents and CLI scanners get a plain 403 under 1 KB instead of the full branded block page
- ⚡ **Faster Edge Sync** — new or lifted temporary blocks schedule a sync within 30–60 seconds instead of waiting for the 5-minute maintenance run
- 🌍 **Offline Country Lookups** — bundled country table (252,603 prefixes) resolves visitor addresses locally, no third-party API call per request
- 🏢 **Datacenter Detection** — compact table built from live BGP announcements (38,353 prefixes), so rented servers are reliably identified as hosting
- 🎯 **Accurate Network Lookup** — "most specific prefix wins" rule, one-pass search window (0.3 ms per lookup)
- 🧨 **SQL Injection Detection** — URLs and form data scanned for `UNION SELECT`, stacked queries, time-based blind payloads, hex literals, `LOAD_FILE`, `INTO OUTFILE` — in the same pass as XSS
- 🛡️ **Security Headers** — `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `HSTS`, `X-XSS-Protection`, and CSP with `X-Frame-Options`; each independently switchable, with an option to keep them in `.htaccess` after deactivation
- 🛡️ **CSP Report-Only Mode** — test CSP policies without blocking page resources; included in the Security Score calculation
- 🛡️ **Custom Static 403 Page** — beautifully styled block page for server-level blocks
- ✂️ **File Editor Lock** — disables the built-in plugin/theme PHP editors (`DISALLOW_FILE_EDIT`, on by default), hiding both editor screens
- ⏱️ **REST API Rate Limiting** — 60 req/min for guests, 300 for logged-in users; whitelisted addresses, administrators and the server are exempt
- 🧮 **User-Agent Statistics Toggle** — the per-UA counters can be switched off, with a dedicated card on the Protection tab
- 🔐 **Banned Usernames** — instant 1st-attempt block for forbidden login names (`admin`, `root`, `test`, etc.), while real existing accounts are never blocked
- 🕵️ **oEmbed Author Privacy** — strips `author_name` / `author_url` from oEmbed discovery responses when REST API user protection is enabled
- 📧 **Emergency Administrator Email Unblock** — administrators who accidentally trigger a block can request a signed, single-use 30-minute unblock link sent to their administrator email from the 403 challenge screen
- 📦 **1-Click JSON Configuration Export & Import** — full JSON backup and restore for plugin settings, bot detection switches, and manual whitelists
- 🎛️ **Settings UX Strip & 1-Click Protection Profiles** — live protection progress bar (`N/M protections enabled`), prioritized clickable recommendations with score weights, 1-click profiles (**Soft / Moderate / Strict**), and a sticky section navigation bar; applying a profile updates inputs and switches in place without reloading the page
- 🧠 **Network Baselines** — requests are counted per network (`/24` for IPv4, `/64` for IPv6) instead of per address, so a farm rotating the last octet is visible; when a network sends 3× its usual traffic, or has no history and sends ≥50 requests/hour, its request limit is halved for the rest of that hour — no bans, just a lower ceiling; **off by default**, own switch in Flood / DDoS settings
- 🤖 **Expanded AI & RAG Extractor Signatures** — `JinaBot`, `FirecrawlAgent`, `Crawl4AI`, `Spider-Cloud`, `Novellum`, `Poseidon Research`, `Scrapfly`, `Brightbot` and other modern AI extraction agents; virtual `robots.txt` appends `Disallow: /` rules, `X-Robots-Tag: noai, noimageai` is sent, and automated headless browsers (`navigator.webdriver` / Playwright / Puppeteer) are detected on the 403 Proof-of-Work challenge
- 🔗 **Fixed-Window Referer Velocity Counters** — 1-minute, 5-minute, and per-page no-referer counters tracked through `cybersec_rate_window_hit()` instead of resetting the transient TTL on every request, preventing false blocks during continuous navigation
- 📊 **Real-Time Dashboard** — hourly attack histogram, security score, threat level, top country
- 🌐 **13 Interface Languages** — auto-detection (RU, EN, DE, FR, IT, ES, PT, NL, PL, TR, ZH, JA, KO)
- 🌗 **Dark & Light Theme** — CyberPulse Daylight for daytime work
- 📝 **Event Audit Log** — logins, settings changes, plugin activation
- 📧 **Email Attack Alerts**
- 🔍 **404 Scanner Detection** — auto-blocking
- 🧹 **Auto Log Cleanup**
- ✅ **IP Whitelist** — manual + automatic server and search-engine detection
- 🚫 **User-Agent Blacklist** with statistics
- 🧪 **Automated Security Test** — 17 self-checks with a progress bar and per-check verdicts
- 🧩 **Accurate Protection Badges** — status pills report the real module state through `cybersec_module_is_on()`, with a `cybersec_module_can_run` filter so a module can be vetoed without editing the template

### 🎨 Interface & UX

The admin panel keeps the original hacker aesthetic while feeling genuinely premium:

- 🎛️ **Settings UX Strip** — live protection progress bar, prioritized clickable recommendations, 1-click protection profiles (Soft / Moderate / Strict), and a sticky section navigation bar at the top of the Settings tab
- 🛡️ **Shield ECG heartbeat** — a two-layer SVG cardiogram in the header: the trace stays continuously visible while a soft green light pulse travels left-to-right along it
- 🎚️ **Tactile toggle switches** — every Settings checkbox is now a proper switch, with a subtle accent rim on cards whose protection is enabled
- 🎯 **Radial Security Score gauge** — the grade sits inside a circular progress ring that recalculates live after saving, no reload
- 📊 **Interactive 24-hour histogram** — hourly columns with tooltips, peak highlighting and the current hour marked
- 🖥️ **Interactive log console** — one-click filter chips (Total / Brute Force / User-Agent / Referer / 404), click-to-copy IP pills, and a fully localized empty-search state in all 13 languages
- 📐 **Table symmetry** — headers and action columns aligned, centred `Actions`, no clipped buttons, no mid-word ellipsis on reasons; live row search in TOP Offenders and Manual Whitelist
- 🪟 **Themed confirmation modal** — replaces native `confirm()` dialogs for blocks, unblocks and list resets
- 💾 **Floppy-disk icon** on every Save button
- 🐞 **Fixed:** the bottom Save button no longer scrolls the page up to the top button on first click
- 📱 **Mobile-ready** — wide protection tables scroll horizontally inside their card instead of collapsing into one-letter-wide vertical columns; every input and select fits a 375 px screen
- ☀️ **Light theme polish** — uniform, calm card elevation and a soft sticky-bar shadow instead of heavy black drop shadows
- 🎨 **Thematic section icons** in Settings — mail for notifications, server rack for `.htaccess`, lock for login, chip for AI scraping, radar for scanner detection, bolt for flood/DDoS

Full feature list: [wordpress.org/plugins/cyberpulse](https://wordpress.org/plugins/cyberpulse)

---

## ⬇️ Download

**[Download latest release](https://github.com/gataurus/cyberpulse/releases/latest)**

Or install directly from WordPress admin: **Plugins → Add New → search "CyberPulse"**

---

## 🧩 PRO Features in Detail

| # | Feature | What it does |
|---|---------|--------------|
| 1 | 🧠 **Visitor Behavioral Analysis** | Heuristic scoring of on-site behaviour: page speed, URL sequences, GET/POST ratios. Catches bots that present a perfect User-Agent but behave unnaturally. Threshold configurable. |
| 2 | ☁️ **Cloudflare Turnstile** | Smart "human or bot" check. No captcha for ~90% of real visitors. Free up to 1,000,000 checks/month — no domain transfer, no DNS change. |
| 3 | 🔐 **Two-Factor Authentication (2FA)** | Google Authenticator, Authy, Microsoft Authenticator, plus email fallback codes. A stolen password alone is useless. |
| 4 | 🌍 **Geo-Blocking** | Block or allow by country from a 195-country database, with blacklist/whitelist modes and optional redirect. |
| 5 | 📝 **Content Copy Protection** | Disables text selection, right-click, hotkeys (Ctrl+C/U/S, F12), image dragging and iframe embedding; optional auto source link on copy. |
| 6 | 📧 **Weekly Security Report** | Automated weekly summary to the administrator: attack count, top offenders, statistics. Configurable day and time. |
| 7 | 🔍 **Malware Scanner** | Daily scan of PHP, JS, INC and TXT files for eval-injections, base64 decoders and hidden files. Whitelist and exclusion folders; "This is safe" for false positives. |
| 8 | 🛡️ **DDoS Protection & Anti-Slowloris** | Three layers of Layer-7 protection with configurable thresholds, slow-connection blocking and automatic subnet bans. |
| 9 | 🛡️ **Threat Intelligence** | Global malicious IP database from two sources (blocklist.de, Tor exit nodes), auto-updating, with a built-in fallback list. |
| 10 | 📊 **File Integrity Monitoring** | Critical WordPress files checked every 6 hours with email alerts and a change history in the panel. |
| 11 | 🌐 **Pulse Sync — global threat network** | Collective immunity: when any CyberPulse PRO site blocks a malicious IP, every other site blocks it within 15 minutes. A block fires only after 2+ sites confirm the attack. |
| 12 | 👻 **Ghost IP Protection** | Rejects addresses with no Autonomous System Number and no reverse DNS. Known networks (AWS, Google Cloud, Cloudflare) are auto-whitelisted to avoid false positives. |
| 13 | 🕷️ **SEO Crawler Blocking** | Blocks Ahrefs, Semrush, Moz, DataForSEO, Screaming Frog and vulnerability scanners at the `.htaccess` level — before PHP loads. Flexible allowlist. |
| 14 | 📧 **Anti-Spam** | Multi-layer comment and registration protection: honeypot, submission speed, link limits, spam words, forbidden names, disposable emails, Spamhaus DNSBL, 5-comments-per-10-minutes per IP. |
| 15 | 🛡️ **WAF — request-level protection** | Inspects URLs, GET/POST parameters and JSON/XML bodies before WordPress handles them. Blocks path traversal, LFI, XSS and dangerous PHP function calls — a stopgap while a vulnerable plugin waits for an update. |
| 16 | 📤 **File Upload Protection** | Blocks dangerous and double extensions, MIME mismatches and malicious SVG payloads, preventing shell uploads through forms and the media library. |
| 17 | 🔒 **Security Admin PIN** | Locks the plugin settings and, optionally, plugin/theme/user management. Stored as a bcrypt hash; five wrong attempts cost a 15-minute wait; recoverable with a `wp-config.php` constant. |
| 18 | 🧬 **WordPress Core File Integrity** | Every core file compared against official checksums (~1,500 files, cached for a day). Changed and missing files are listed with expected vs actual hash and can be repaired from the official release. |
| 19 | 🔐 **Session Theft Protection** | Every login is bound to the browser family and network it came from. A stolen cookie stops working from another device: the session is revoked instantly, the event is logged and emailed. A browser update or a new mobile cell tower does not sign the owner out. |
| 20 | 🧯 **Component Risk Scanner & Quarantine Vault** | Every installed plugin and theme is checked against WordPress.org release metadata — removed from the directory, abandoned, or behind the current version. Suspicious files can be isolated in a protected quarantine vault without breaking the site, and restored in one click. |
| 21 | ✅ **Email Unblock Link & Email 2FA** | The 403 block page offers a one-time unblock link (valid 30 minutes, sent only to registered users, bound to the requesting IP). Six-digit email codes provide a second factor for anyone who does not use an authenticator app. |
| 22 | ☁️ **Cloudflare Edge Sync, AbuseIPDB & IP/ASN Inspector** | Blocked subnets are pushed straight to the Cloudflare perimeter; AbuseIPDB reputation checks catch known-bad hosts; a built-in offline IP/ASN inspector resolves country and operator from 252,603 prefixes without a single external request. Includes honeypot trap URLs and instant bans for forbidden usernames. |
| 23 | 🕸️ **XML Parser Detection** | A client claiming a browser User-Agent requests the sitemap or feed directly, without a Referer. A real browser reaches these files only via a link and always sends it — the contradiction between the claimed User-Agent and the observed behaviour is the parser signature. Search engines are exempt from this requirement on four independent grounds: a declared crawler User-Agent, a published crawler network, a crawler verified by PTR/ASN, or a present Referer. Logging only by default: every match is recorded and nothing is rejected until you decide. |
| 24 | 👥 **Distributed Scraper Farms** | A hundred different addresses sharing the same fingerprint on a single file is a farm, not visitors. A per-IP limit cannot see this: each address sends exactly one request. Requests are aggregated by fingerprint (User-Agent + sitemap file group) in a sliding window, and crossing the threshold writes a `DISTRIBUTED` entry to the log. The threshold and window are configurable: by default — 3 different addresses in 10 minutes. |

---

## 📊 Changelog

### 5.9.2.9 — Performance: Less Work on Front-End & Admin, Network Baselines

- ⚡ **Performance: less work on front-end requests and in the admin panel.** `.htaccess` and log-directory checks no longer initialize `WP_Filesystem` on every request; the dashboard shares one mtime/size-invalidated read of each log; tracked-page counts reuse the first read; unknown GeoIP addresses are queued instead of blocking a visitor request for up to seven seconds, and the cron resolver processes at most five addresses in a 15-second budget.
- 🛡️ **New: network baselines.** Requests are now counted per network (`/24` for IPv4, `/64` for IPv6) instead of per address, so a farm that rotates the last octet is visible even though no address repeats. When a network sends three times its own usual traffic, or has no history and sends at least 50 requests in an hour, its request limit is halved for the rest of that hour. Only that network is affected, and nobody is banned because of it: it is a lower ceiling, not a block. Counters older than 48 hours are removed with the regular cleanup. The module is off by default and has its own switch in the Flood / DDoS settings.

### 5.9.2.8 — Leaner Refusals & Compressed 403 Page

- 📉 **Improved: a refusal costs 13 bytes instead of a full challenge page.** Only a User-Agent that names a real browser gets the HTML page; every other client — declared crawlers, automation libraries, requests without a User-Agent — receives a bare 403.
- 🗜️ **Improved: the generated 403 page is compressed in `.htaccess`.** Roughly 22 MB of static refusals per day become about 3 MB on hosts with `mod_deflate`, and the rule is ignored where the module is absent.

### 5.9.2.7 — IPv6 Country Table & Searchable Page Log

- 🌍 **Improved: the bundled country table can now answer for IPv6.** The table format gained a second section for IPv6 records while the IPv4 section kept its offset and record size.
- 🎛️ **Improved: the tracked-pages log is searchable.** Type an address or a User-Agent fragment and the list narrows to matching entries.

### 5.9.2.6 — Accurate Protection Badges & Locale Sync Completion

- 🧩 **Protection badges now report the real module state, not the saved checkbox.** Status pills read the stored option directly ("what did the admin tick") rather than "is the site protected". No condition stands between setting and engine today, but once one appears (unsupported server feature, missing PHP extension, licence gate) every badge becomes a lie — the option stays 1 while the engine returns early. The PRO build had exactly that defect: 17 cards showed "Enabled" for modules whose engine had given up. The 13 setting-driven pills now go through one function, `cybersec_module_is_on()` — the single place a future condition belongs, including via the new `cybersec_module_can_run` filter, so a module can be vetoed without editing the template and badges follow automatically. Three pills were left alone: WordPress file editing depends on `DISALLOW_FILE_EDIT`, and the header and `.htaccess` pills depend on local computed state — none is a single setting.
- 🌍 **Fixed: a language switch did not take effect until a manual page reload.** `cybersec_translate()` kept the resolved locale in a `static $locale_cache`, so `cybersec_locale_reset()` — which only clears the `$GLOBALS['cybersec_locale_memo']` the resolver actually uses — had no effect on it. The translator now re-reads the memoized-in-a-global locale on each call, which restores the per-string cost to a single `isset()` while making the reset actually work.
- 🐞 **Fixed: the "Retry" label of a failed save was always English.** `cyberpulse-admin.js` asks for `t('retry', 'Retry')` in both the floating save bar and the native buttons, but the key was never declared in the localised `cybersecAdmin.i18n` object — so the fallback showed up inside an otherwise fully translated panel. The key is now localised, and a `Retry` entry (translated for all 13 locales) was added to the dictionaries.
- 🧹 **Completed the uninstall cron cleanup list.** `uninstall.php` cleared most of the plugin's scheduled events but left `cybersec_htaccess_fast_sync` and `cyberpulse_pulse_sync_event` queued, so WP-Cron kept firing hooks into a plugin that no longer existed. Both are cleared now.
- 🌐 **All 12 non-English dictionaries synced with the English one.** 57 strings added over 5.9.2.3–5.9.2.4 were missing from most locales — 47–57 keys per file — and 5 short recommendation strings were missing even from `ru_RU`. Every locale now carries the full key set (verified by a key-parity check against `cyberpulse-en_US.php`).

### 5.9.2.5 — Language Switch Fix, Retry i18n, Cron Cleanup & Locale Sync

- 🌍 **Fixed: a language switch did not take effect until a manual page reload.** `cybersec_translate()` kept the resolved locale in a `static $locale_cache`, so `cybersec_locale_reset()` — which only clears the `$GLOBALS['cybersec_locale_memo']` the resolver actually uses — had no effect on it. The AJAX save path re-renders the panel in the same request to build its JSON payload, so every string in that payload (including the confirmation toast) still came back in the old language, and the interface only changed after a manual refresh. The translator now re-reads the memoized-in-a-global locale on each call, which restores the per-string cost to a single `isset()` while making the reset actually work.
- 🐞 **Fixed: the "Retry" label of a failed save was always English.** `cyberpulse-admin.js` asks for `t('retry', 'Retry')` in both the floating save bar and the native buttons, but the key was never declared in the localised `cybersecAdmin.i18n` object — so the fallback showed up inside an otherwise fully translated panel. The key is now localised, and a `Retry` entry (translated for all 13 locales) was added to the dictionaries.
- 🧹 **Completed the uninstall cron cleanup list.** `uninstall.php` cleared most of the plugin's scheduled events but left `cybersec_htaccess_fast_sync` (scheduled on demand after a ban change) and `cyberpulse_pulse_sync_event` queued, so WP-Cron kept firing hooks into a plugin that no longer existed. Both are cleared now, and `cybersec_htaccess_fast_sync` matches the list already used by the deactivation hook.
- 🌐 **All 12 non-English dictionaries synced with the English one.** 57 strings added over 5.9.2.3–5.9.2.4 (settings UX strip, protection profiles, scanner detection, banned usernames, administrator email unblock, JSON export & import, CSP Report-Only, AI `robots.txt` directives, allowlist card) were missing from most locales — 47–57 keys per file — and 5 short recommendation strings were missing even from `ru_RU`. Every locale now carries the full key set (verified by a key-parity check against `cyberpulse-en_US.php`).

### 5.9.2.4 — Settings UX Strip, 1-Click Profiles, CSP Report-Only & Security Hardening

- 🎛️ **Settings UX Strip, 1-Click Protection Profiles & Section Bar** — added a live protection progress bar (`N/M protections enabled`), prioritized clickable recommendations with score weights, 1-click protection profiles (**Soft / Moderate / Strict**), and a sticky section navigation bar at the top of the Settings tab. Applying a profile now updates the visible settings inputs and switches in place, refreshes the protection summary, and shows a confirmation toast without reloading the page.
- 🛡️ **CSP Report-Only Mode & Security Score Integration** — added a `Content-Security-Policy-Report-Only` testing toggle so administrators can test CSP policies without blocking page resources, and included CSP in the Security Score calculation.
- 🔐 **Banned Usernames & oEmbed Author Privacy** — added instant 1st-attempt blocking for forbidden login names (e.g., `admin`, `root`, `test`, while never blocking real existing accounts) and stripped `author_name` / `author_url` from oEmbed discovery responses when REST API user protection is enabled.
- 📧 **Emergency Administrator Email Unblock on 403 Page** — site administrators who accidentally trigger a block can now request a signed, single-use 30-minute unblock link sent directly to their administrator email from the 403 challenge screen.
- 📦 **1-Click JSON Configuration Export & Import** — added full JSON backup and restore for plugin settings, bot detection switches, and manual whitelists.
- 🔗 **Fixed-Window Referer Velocity Counters** — `cybersec_safe_referer_check()` now tracks 1-minute, 5-minute, and per-page no-referer counters through `cybersec_rate_window_hit()` instead of resetting the transient TTL on every request, preventing false blocks when a legitimate visitor continuously navigates tracked pages for more than 5 minutes.
- 🤖 **Expanded AI & RAG Extractor Signatures + `robots.txt` / `noai, noimageai` Directives** — added `JinaBot`, `FirecrawlAgent`, `Crawl4AI`, `Spider-Cloud`, `Novellum`, `Poseidon Research`, `Scrapfly`, `Brightbot`, and other modern AI extraction agents; when AI bot blocking is enabled, CyberPulse now also appends `Disallow: /` rules to virtual `robots.txt`, sends `X-Robots-Tag: noai, noimageai`, and detects automated headless browsers (`navigator.webdriver` / Playwright / Puppeteer) on the 403 Proof-of-Work challenge.

### 5.9.2.3 — Perimeter Hardening, Malware Scanner & Diagnostics

- 🛡️ **Perimeter hardening** — four opt-in defences, all off by default: **Geo-Challenge** (challenge instead of blocking, humans pass and get a 24-hour pass), **Login Country Protection** (login page and XML-RPC limited to your own countries while the public site stays open), **Banned usernames** (immediate permanent block before the password is hashed; existing accounts never blocked), and **Honeypot trap URLs** (paths nobody has a reason to request, banned on first touch, optionally listed in `robots.txt`).
- 🧹 **Malware Scanner and Quarantine Vault** — official checksums from `downloads.wordpress.org` so a file matching its published MD5 is not reported for containing `eval()`; backdoor detection for executables under `wp-content/uploads/`; a Quarantine Vault with Restore and Delete that refuses core, root config and active-theme files; 16 signatures, up from 8 (WP-VCD, FilesMan/WSO/b374k/c99, `chr()` chains, `preg_replace /e`, admin-creating shells).
- 🛡️ **WAF and security headers** — signatures extended (traversal, LFI and wrappers, XSS, RCE, object injection, XXE, SSRF), WAF Excluded URLs for payment callbacks, a Dry-Run mode that records what it would block, browser hardening headers, and a Report-Only switch for the CSP.
- 🔍 **Diagnostics and integrations** — IP & ASN Inspector (country, operator, reverse DNS, block state, crawler identity, all offline), proxy and server health card, Trusted Proxy presets for Cloudflare/Fastly/QUIC.cloud/Sucuri, Cloudflare Edge Firewall sync and optional AbuseIPDB reputation checks.
- ⚙️ **Code structure** — five subsystems moved out of the 19,200-line core into their own modules; no public helper changed name or signature.
- 🎨 **Settings tab rework** — sticky submenu with per-section chips, Protection profiles (Light / Balanced / Strict), a protection summary, prioritised recommendations, inline field validation, and AJAX saving with no reload and no scroll jump.
- 🔐 **Security headers can outlive the plugin** — an option writes them into `.htaccess`, where they keep working after deactivation; while those rules are present PHP stops sending the same fields, so nothing is duplicated.

### 5.9.2.2 — Refined Interface & UX Polish

- 🛡️ **Shield ECG Heartbeat** — two-layer SVG cardiogram where the baseline remains continuously visible while a soft pulse travels smoothly left-to-right across the trace.
- 🎚️ **Custom Toggle Switches** — native checkboxes across the Settings panel are styled as tactile switches with subtle active-card border highlights.
- 🎯 **Radial Security Score Gauge & Interactive 24h Histogram** — a circular progress ring around the security grade (with live AJAX recalculation on save) and hourly block tooltips.
- 🖥️ **Interactive Log Console** — one-click quick-filter chips (Total, Brute Force, User-Agent, Referer, 404), click-to-copy IP pills, and full localisation for empty search states across all 13 languages.
- 📐 **Table Symmetry & Live Search** — aligned column headers and action buttons across all protection tables, live row filtering for TOP Offenders and Manual Whitelist, a themed confirmation modal replacing native `confirm()`, and a classic floppy-disk icon on every Save button.
- 🐞 **Fixed: the bottom Save button jumped to the top one** — the stale `onsubmit` hash write was removed and the pressed button is remembered.
- 🐞 **Fixed: temporary blocks could lose their reason** — `cybersec_add_temp_block()` now passes the reason through, and `ON DUPLICATE KEY UPDATE` never overwrites a stored reason with an empty one.
- 📱 **Mobile fixes** — wide tables scroll horizontally inside their card instead of collapsing into one-letter-wide columns.
- ☀️ **Light theme polish** — uniform card elevation and a soft sticky-bar shadow.

### 5.9.2.1 — Maintenance & Interface Polish

- 🧩 **Maintenance and interface polish.**
- 🎨 **Empty logs** now use an icon for their subject instead of a generic bubble.
- 🛡️ **Security headers** gain five switches (`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `HSTS`, `X-XSS-Protection`) and an option to keep them in `.htaccess` after deactivation.
- 💾 **Saving** no longer reloads the page, and an unsaved-changes bar offers **Save** or **Discard**.

### 5.9.2.0 — Challenge Bypass Fix, SQLi Detection, REST Rate Limiting & New Languages

- 🔒 **Fixed: the block page could be used to walk around the firewall.** The 403 page carries a proof-of-work challenge, and passing it was treated as proof of good faith: the address got a 24-hour auto-whitelist entry — which the `.htaccess` generator also turned into an edge exemption — plus a 24-hour transient that skipped every check in the firewall. A scraper could solve the challenge once and then browse unmolested for a day, and repeat that per address. The reward is now split by what a challenge can and cannot lift:

  - **Not lifted:** a permanent ban, an active temporary block, a blacklisted User-Agent, an AI-crawler signature, hidden-file probing (`.env`, `.git`, `wp-config`), XSS and automated-tool signatures.

  - **Lifted, once, for a short window:** only the weighted score band that produced the challenge page — the case the flow was built for, a real visitor whose connection looks like a datacenter.

  - A challenge no longer writes a whitelist entry at all, so it can no longer reach the `.htaccess` allow list. The exemption is a 15-minute transient, gated by `cybersec_human_grace_is_safe()`. Administrators unlocking a visitor from the emailed link are unaffected and still get their entry.

- ⚖️ **The challenge now escalates instead of costing the same every time.** The base difficulty rose from 4 to 5 hexadecimal zeroes (≈65k → ≈1M hashes), and an address that keeps coming back for a new challenge pays more on each round after the second (up to 7). The first two are deliberately unescalated: one challenge is the normal experience for a legitimate visitor behind a corporate VPN or a shared mobile address.
- 🧨 **New: SQL injection detection.** Request URLs and form data are checked for SQL injection syntax — `UNION SELECT`, `SELECT … FROM`, stacked queries, time-based blind payloads (`SLEEP`, `BENCHMARK`, `WAITFOR DELAY`), hex literals, `LOAD_FILE` and `INTO OUTFILE` — in the same pass that already scanned for XSS. Values are skipped unless they carry SQL punctuation, which keeps ordinary prose and passwords free of false positives; a match is logged with the signature that fired rather than a generic label.
- ✂️ **New: the built-in file editor can be turned off.** The plugin and theme PHP editors are a direct route from a hijacked administrator session to code execution, and an edit leaves no trace in the security log. The plugin now sets `DISALLOW_FILE_EDIT` (on by default) and hides both editor screens. A `DISALLOW_FILE_EDIT` already defined in `wp-config.php` is respected, and the setting can be switched off.
- 🧮 **User-Agent statistics can now be switched off.** The per-User-Agent counters behind the "User-Agent: Blocking and Statistics" table were always collected, with no way to stop them or to see that they were being written at all. They now have their own card on the Protection tab, so a site that does not use the table can stop the writes, and the panel shows the current state. The table is capped at the 1,000 most frequent entries either way.
- ⏱️ **New: REST API rate limiting.** The batch endpoint had a limiter, but every other route was unlimited — `/wp-json/wp/v2/posts?per_page=100&offset=…` could be walked page by page to mirror an entire site, and the API was the cheaper door than the HTML pages, which were already rate-limited. Guests are now limited to 60 requests per minute and logged-in users to 300. The block editor and the mobile apps stay well inside those numbers; a mirroring script does not. Whitelisted addresses, administrators and the server are exempt, and the limiter throttles rather than bans, so a legitimate integration that briefly exceeds the limit is not locked out.
- 🌍 **New languages:** Turkish, Dutch, and Polish added — bringing the total to 13 supported languages.

### 5.9.1.9 — Crawler 403 Fix, Bundled Geo/DC Tables & Network Lookup Fix

- 🤖 **Fixed:** verified search engines could be blocked with 403. A crawler sends no `Accept-Language` header, and the browser check treated that as a bot signature, so a genuine Googlebot or YandexBot could be refused. A declared crawler identity is now recognised as a legitimate client. Whether the address really belongs to that crawler is still verified against its network, so a forged User-Agent gains nothing.
- 🌍 **Country lookups no longer need the network.** The free build used to ask a third-party API for every country it displayed. It now ships the same bundled country table the PRO build uses (252,603 prefixes), so a visitor's address is resolved locally and is only sent to a geolocation provider when it is not in the table.
- 🏢 **Datacenter detection now covers real hosting address space.** The plugin used to rely on a hand-written list of 256 prefixes, which recognised only 0.2% of Amazon AWS, 0% of Oracle Cloud, 0% of Cloudflare and 2.7% of Microsoft Azure addresses. It now ships a compact table built from live BGP announcements (38,353 prefixes), so a rented server is identified as one.
- 🎯 **Fixed a wrong answer in the network lookup.** BGP prefixes nest — a /21 can contain a /24 owned by a different operator. The search could return the enclosing network instead of the specific one, and could miss an enclosing network entirely when it sat far back in the table. It now applies the same "most specific prefix wins" rule a router uses, and reads the search window in one pass (9× faster: 0.3 ms per lookup).
- 🌐 **The Chrome version floor is derived, not hardcoded.** The old fixed value (130) silently stops matching as Chrome advances, which let scrapers advertising a newer version through while flagging fewer and fewer real browsers. The floor now follows the actual release cadence and stays correct without maintenance.
- 🛡️ **Self-healing block table.** If the temporary-block table disappears (migration, partial restore, host move), the cached "table exists" verdict now resets instead of repeating a database error on every request.
- 🧹 **Cleaner uninstall.** Now also removes the highest-permaban marker and the seen-version flag, so a reinstall does not inherit state that hides the first alert or the upgrade notice.

---

## ⬆️ Upgrade to PRO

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
| 🧹 Auto Log Cleanup | ✅ | ✅ |
| 📊 Admin Security Widget | ✅ | ✅ |
| 🔐 Force HTTPS | ✅ | ✅ |
| 🧪 Automated Security Test (17 tests) | ✅ | ✅ |
| 🤖 AI Scraping Protection | ✅ | ✅ |
| 🛡️ XSS & Hidden Files Protection | ✅ | ✅ |
| 🧨 SQL Injection Detection | ✅ | ✅ |
| 🛡️ Server-level `.htaccess` Protection | ✅ | ✅ |
| 🔗 Referer Check | ✅ | ✅ |
| 🚫 404 Detection (vulnerability scanners) | ✅ | ✅ |
| 🔵 URL Firewall | ✅ | ✅ |
| 🚫 User-Agent Blacklist | ✅ | ✅ |
| 📋 Event Feed (audit log) | ✅ | ✅ |
| 🔒 Secure Cookies | ✅ | ✅ |
| 🛡️ Content Security Policy (CSP) | ✅ | ✅ |
| 🛡️ CSP Report-Only Mode | ✅ | ✅ |
| 🛡️ Security Headers (HSTS, X-Frame-Options, Referrer-Policy, Permissions-Policy) | ✅ | ✅ |
| ✂️ File Editor Lock (`DISALLOW_FILE_EDIT`) | ✅ | ✅ |
| 🔌 REST API Rate Limiting | ✅ | ✅ |
| 🔐 Banned Usernames | ✅ | ✅ |
| 📧 Emergency Admin Email Unblock | ✅ | ✅ |
| 📦 1-Click JSON Export & Import | ✅ | ✅ |
| 🎛️ 1-Click Protection Profiles (Soft / Moderate / Strict) | ✅ | ✅ |
| 🧠 Network Baselines (per-network traffic ceilings) | ✅ | ✅ |
| 🌗 Dark & Light Theme | ✅ | ✅ |
| 🌐 13 Interface Languages | ✅ | ✅ |
| 🎨 Refined Interface & UX (toggles, radial gauge, log chips, mobile tables) | ✅ | ✅ |
| 🧩 Accurate Protection Badges (`cybersec_module_is_on()`) | ✅ | ✅ |
| **🔓 PRO Features** | | |
| 🧠 Visitor Behavioral Analysis | ❌ | ✅ |
| ☁️ Cloudflare Turnstile (smart captcha) | ❌ | ✅ |
| 🔐 Two-Factor Authentication (2FA) | ❌ | ✅ |
| 🛡️ DDoS Protection (Advanced) | ❌ | ✅ |
| 🌍 Geo-Blocking by Country | ❌ | ✅ |
| 📝 Content Copy Protection | ❌ | ✅ |
| 📊 File Integrity Monitoring | ❌ | ✅ |
| 🔍 Malware Scanner | ❌ | ✅ |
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
| 🔐 Session Theft Protection (browser + network binding) | ❌ | ✅ |
| 🧯 Component Risk Scanner & Quarantine Vault | ❌ | ✅ |
| ✅ Email Unblock Link & Email 2FA | ❌ | ✅ |
| ☁️ Cloudflare Edge Sync & AbuseIPDB Reputation | ❌ | ✅ |
| 🛰️ Offline IP & ASN Inspector (252,603 prefixes) | ❌ | ✅ |
| 🍯 Honeypot Trap URLs & Banned Usernames | ❌ | ✅ |
| 🕸️ XML Parser Detection | ❌ | ✅ |
| 👥 Distributed Scraper Farms | ❌ | ✅ |

**[View PRO plans & pricing](https://cyberpulse-security.com/#pricing)** — from $10/month.

---

## 🌐 Official Website

Visit **[cyberpulse-security.com](https://cyberpulse-security.com/)** for:

- 📊 Full Free vs PRO comparison table with live filters
- 💰 Pricing plans in multiple currencies
- ❓ FAQ and documentation
- 📧 Support contact
- 🌍 13 localized versions (RU, EN, DE, FR, IT, ES, PT, NL, PL, TR, ZH, JA, KO)

The website documents the same four PRO capabilities listed above — Session Theft Protection, Component Risk Scanner & Quarantine Vault, Email Unblock Link & Email 2FA, and Cloudflare Edge Sync / AbuseIPDB / IP-ASN Inspector — with matching cards and comparison-table rows in every language.

---

## 📄 License

GNU General Public License v2.0 — see [LICENSE](LICENSE)

---

**🛡️ Developed by [gataurus](https://github.com/gataurus) | [cyberpulse-security.com](https://cyberpulse-security.com/)**
