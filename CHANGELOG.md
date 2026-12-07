# Changelog

All notable changes to DomainQ are listed here. Downloads are on the [Releases page](https://github.com/seagen-lab/DomainQuery_Android/releases).

## 0.6.0 (2026-12-07)

### Added

- **AI apps (MCP):** DomainQ can now run an MCP (Model Context Protocol) server on your phone, so AI apps such as Claude, ChatGPT, Codex or Cursor can check domains with DomainQ's own engine. Turn it on in **Settings → AI apps (MCP)**.
  - Tools: `search_domains`, `domain_details`, `domain_history`, `list_tlds`, `list_tld_groups`, `save_tld_group` and `server_status`, plus five saved prompts (name ideas, domain report, drop watch, brand check, bulk check). They are the same tools and results as the desktop DomainQ MCP server.
  - Lookups run on your phone and ask the registries directly, as in the app. Results share the app's cache, TLD lists and concurrency setting.
  - Apps on the same phone connect to `http://127.0.0.1:8787/mcp`; a computer connected by USB can use `adb forward`.
- **Temporary Cloudflare tunnel:** one switch gives the server a temporary public `https://….trycloudflare.com` address for AI apps on other devices. No Cloudflare account or domain is needed. The address changes each time the tunnel starts. It uses Cloudflare's open-source `cloudflared` client (Apache 2.0), included in the app for 64-bit ARM phones.
- **Connect prompt:** **Copy connect prompt** copies a paragraph to paste into your AI app; it adds DomainQ by itself and checks it once. **Copy URL** is for apps that only take a URL. Both include an access token; **Reset token** disconnects every app that has the old one.
- **Keep running in the background:** the server runs as a foreground service with a notification. The MCP screen shows whether DomainQ is exempt from battery optimization and opens the autostart and background settings of Xiaomi, Huawei, Honor, OPPO, OnePlus, vivo and Samsung phones.

## 0.5.1 (2026-12-07)

### Changed

- **A TLD after words with spaces** now applies to the whole name: `song generator.music` checks `songgenerator.music` and `song-generator.music`, instead of `song` and `generator` separately. To search a keyword and a domain side by side, separate them with a comma. Copied text keeps a domain apart from the words around it.
- **Available only** and **Expired** are separate views: turning one on turns the other off. On a narrow screen the second chip moves to its own line, so the count and the buttons stay visible.

### Fixed

- **.cn lookups (including the Chinese-script .cn domains, xn--fiqs8s and xn--fiqz9s)** work again through a VPN or proxy. When CNNIC's WHOIS server doesn't answer by its name, DomainQ asks your DNS service for the server's real address and queries it directly; only the server name `whois.cnnic.cn` is sent, never the domain you check. If CNNIC still can't be reached, the result says so instead of "Lookup failed", and a search with many .cn names no longer stalls.
- Second-level names such as `.com.cn` and `.org.cn` are recognized as suffixes, and names CNNIC doesn't open to the public (such as `.gov.cn` or `.edu.cn`) are never shown as available.

## 0.5.0 (2026-12-07)

### Added

- **Expired filter:** when a search finds registered domains that are past their expiry date, in redemption or pending delete, an **Expired N** chip appears next to **Available only** to show just those. The two chips can be combined.
- **When it drops:** expired domains get a tag such as **Drops in ~34d** or **Drops in 36–59d**, and the detail screen has a **When it drops** card with the stage, the expected date, the registry's timeline and its source.
  - The estimate uses the registry's own status and "last changed" date, plus its published timeline: ICANN for generic TLDs; Nominet, DENIC, Afnic, EURid, SIDN, DNS Belgium, SWITCH, Red.es and others for country TLDs.
  - Country TLDs without a published timeline (for example .io, .ai, .co) show the stage only.
- **History card** on the detail screen:
  - The registry's dated events for the current registration (registered, transferred, last changed, expiry).
  - On tap, the Wayback Machine's captures of the home page: first and latest capture, a bar for each year (tap a year to open its calendar), and links to the earliest and latest pages. It points out when captures predate the current registration, and when an available domain was used before.
- Exported images use the same expired tags.

## 0.4.1 (2026-12-07)

### Changed

- **A TLD you type joins the search.** When a full domain uses a TLD that is not among your selected TLDs, such as `musicgenerator.si`, that TLD is added for this search only, so every group tries it: hyphen variants, phrase combinations and short forms too (`music-generator.si`). It is listed first in each group, and your TLD selection is not changed.

## 0.4.0 (2026-12-06)

### Added

- **Related sites:** DomainQ notices when a registered domain you check shares a fingerprint with other domains you have checked on this device, and pops up a notice in the app (**View** opens the domain). Result rows show a **N related** tag, and the detail screen has a **Related sites** card with each match marked **Strong** or **Weak**. Tap a domain in the card to open it.
  - **Same name servers:** compared on every lookup. Registrar and DNS-host defaults (Namecheap, GoDaddy, Google, Azure, Vercel, NS1 and others) and parking pages are ignored. A shared Cloudflare name-server pair is a weak hint, because Cloudflare reuses pairs across accounts.
  - **Same analytics and ad codes** (opt-in, Settings → **Detect analytics and ad codes**): reads the home page of domains you search by full name or open, plus any Google Tag Manager container it loads, and looks for the IDs of 30+ tools: Google Analytics (GA4 and Universal), Tag Manager, Google Ads, AdSense, Meta Pixel, Microsoft Clarity, Microsoft Ads, Hotjar, Yandex Metrica, TikTok, Baidu Tongji, CNZZ, 51.la, GrowingIO, Umami, Plausible, Fathom, Matomo, StatCounter, Mixpanel, Amplitude, Segment, Heap, PostHog, LinkedIn, Pinterest, Snapchat, X, Reddit, HubSpot, Crisp, tawk.to, Intercom, Klaviyo, Crazy Egg, Mouseflow and Cloudflare Web Analytics. It also notes self-hosted analytics servers and redirects to another site.
  - An ID shared by more than 25 of your checked domains (a theme or plugin default, for example) is shown as weak.
  - Everything is matched on your device against domains you have checked yourself. Nothing is collected on a schedule and nothing is uploaded. Clearing the lookup cache clears these records too.

## 0.3.1 (2026-11-18)

### Added

- **Short forms for phrases with filler words:** `reference to video` also checks `reference2video` / `reference-2-video` (to → 2, for → 4) and `referencevideo` / `reference-video`, tagged **Short form**.
- **QR code on exported long images:** the footer links to the download page.

### Changed

- The update dialog shows release notes as plain text.

## 0.3.0 (2026-11-18)

### Added

- **Price comparison** in the detail screen: first-year, renewal and transfer prices from registrars' official public price lists (Porkbun, OVHcloud), sorted by renewal price, converted with ECB reference rates; choose the display currency in Settings.
- **Words with spaces** form one name: `nano banana` checks `nanobanana` plus hyphen combinations such as `nano-banana` (setting: Spaces join words).
- **Full domains also try other TLDs:** `coolapp.io` checks `coolapp.io` first, then `coolapp.com`, `coolapp.ai`… (setting: Also try other TLDs).
- **Web addresses are cleaned** in the search box and clipboard suggestions: `https://www.example.com/page?x=1` becomes `example.com`.
- **Share with friends** (Settings → About): send a ready-made message with the download link, or a branded image with a QR code, both written in the app's current language.

## 0.2.0 (2026-11-17)

### Added

- **Expiry and availability reminders for favorites.** Alerts at 30, 7 and 1 days before expiry, when a domain has expired, and when it enters redemption or pending delete. Background recheck every 6, 12 or 24 hours. Tap a notification to open the domain.
- **Background searches** keep running when you leave the app, with a progress notification, a "search finished" alert and a one-tap **Run in background** button. A running search also appears at the top of **History** with **View** and **Stop**.
- **Export** results as CSV, Excel (.xlsx), PDF or a long image styled like the app; share to other apps or save to a file.
- **Full-screen TLD manager:** search by suffix or country name, category tabs, quick sets, custom suffixes (e.g. `com.cn`) and bulk edit.
- **Update check:** once a day (can be turned off) DomainQ looks for a newer release on GitHub and offers to download it. Version number and **Check for updates now** are under Settings → About.
- **Light theme**, with System / Light / Dark under Settings → Display.
- **Clipboard suggestions:** offers to search copied text when you return to the app, asked once per copy.
- **Recent searches** as chips on the empty search page, and **Collapse all / Expand all** for result groups.
- **Animations:** collapsing groups, filtering, live counters, a progress bar under the search box, tab and detail transitions.
- **Interface size** setting.
- French, Italian, German and Russian (9 languages in total).
- Links to the system notification settings and app permission settings.

### Changed

- **DNS precheck is now off by default.** Results use registry data only unless you turn it on.

## 0.1.0 (2026-11-17)

Initial release.

- Bulk availability search: a keyword across many TLDs, or a list of full domains.
- All ~1,400 IANA TLDs, second-level suffixes (such as `com.cn`, `co.uk`) and IDN support.
- TLD presets: Common, Popular, Countries, All.
- Direct registry lookups via RDAP with WHOIS fallback, with per-server rate limiting.
- Smart variants: hyphen variants, domain hacks and drop vowels.
- Grouped, collapsible results with an "Available only" filter and status tags.
- Domain details with dates, registrar, status codes, name servers and raw RDAP/WHOIS data.
- Similarweb traffic estimate for registered domains.
- Register guide for available domains, opened in an in-app browser.
- Favorites and History.
- Phone, landscape and two-pane foldable/tablet layouts; dark theme.
- Settings for default TLDs, variants, concurrency, cache duration, language, text size, Google Drive sync and cache clearing.
- Languages: English, Simplified Chinese, Traditional Chinese, Japanese, Korean.
