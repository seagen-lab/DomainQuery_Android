# DomainQ User Guide

This guide covers every feature of DomainQ. Some features (reminders, background searches, clipboard suggestions, recent searches, interface size, and some languages) are newer than v0.1.0; see the [Changelog](../CHANGELOG.md) for which version introduced what.

- [Installing](#installing)
- [Searching](#searching)
- [Choosing TLDs](#choosing-tlds)
- [Smart variants](#smart-variants)
- [Reading the results](#reading-the-results)
- [Domain details](#domain-details)
- [Expired domains](#expired-domains)
- [History](#history)
- [Related sites](#related-sites)
- [AI apps (MCP)](#ai-apps-mcp)
- [Background searches](#background-searches)
- [Clipboard suggestions](#clipboard-suggestions)
- [Favorites and reminders](#favorites-and-reminders)
- [History and recent searches](#history-and-recent-searches)
- [Settings](#settings)
- [Layouts](#layouts)

## Installing

1. Download the APK from the [latest release](https://github.com/seagen-lab/DomainQuery_Android/releases/latest).
2. Open it on your device. If Android asks, allow your browser or file manager to install unknown apps.
3. Optional: [verify the signature](FAQ.md#how-do-i-verify-the-apk-signature) before installing.

DomainQ needs Android 8.0 or later.

## Searching

Type into the search box on the **Search** tab and press search. There are two kinds of input:

- **A keyword**, such as `coolapp`. DomainQ checks it against every selected TLD (`coolapp.com`, `coolapp.io`, ...).
- **Words with spaces**, such as `nano banana`. They are treated as one name: DomainQ checks `nanobanana` and the hyphen combinations (`nano-banana`; with three words also `nano-bananapro`, `nanobanana-pro`, `nano-banana-pro`). Several spaces in a row count as one. A TLD on the last word belongs to the whole name: `song generator.music` (or `song generator .music`) checks `songgenerator.music` and `song-generator.music` first, then the same names with your other selected TLDs. To search a keyword and a domain side by side, separate them with a comma. If the words include filler words, short forms are checked too, tagged **Short form**: `reference to video` also checks `reference2video`, `reference-2-video` (to → 2, for → 4) and `referencevideo`, `reference-video` (filler words such as to, for, the, of, and left out, as long as two words remain). Turn this off with **Settings > Spaces join words** to make spaces separate keywords again.
- **One or more full domains**, such as `coolapp.io` or `example.com example.net`. Separate them with spaces, new lines or commas. The domain you typed is checked first, then the same name with your other selected TLDs (`coolapp.com`, `coolapp.ai`, ...). Turn this off with **Settings > Also try other TLDs** to check only what you typed.
  If the TLD you typed is not one of your selected TLDs, it is added for that search only: `musicgenerator.si` also checks `music-generator.si` and the other variants with `.si`, listed first in each group. Your TLD selection itself does not change.
- **A web address**, such as `https://www.example.com/page?x=1`. The protocol, `www.`, port, path and parameters are removed and `example.com` is checked.

New lines, commas and semicolons always separate entries.

You can also enter:

- Second-level suffixes such as `example.com.cn` or `example.co.uk`.
- Internationalized domain names (IDN) in their native script. They are converted to Punycode for the lookup.

### How lookups work

DomainQ asks each TLD's registry directly:

1. **RDAP** first, using the server list from the IANA RDAP bootstrap.
2. **WHOIS** (port 43) as a fallback when a TLD has no RDAP server, using the server listed at `whois.iana.org`.

Requests are rate-limited per server so registries are not flooded. You can tune how many lookups run in parallel with **Concurrency** in Settings.

An optional **DNS precheck** (off by default) queries public DNS-over-HTTPS resolvers first. See [Settings](#settings).

## Choosing TLDs

Tap the **tune icon** inside the search box. The badge on it shows how many TLDs are currently selected.

- **Presets:** Common, Popular, Countries, All. All covers the ~1,400 TLDs in the IANA root zone.
- Select or deselect individual TLDs to build your own set.
- Your default set is configured under **Settings > Default TLDs**.

TLDs only apply to keyword searches. Full domains are checked as entered.

## Smart variants

For keyword searches, DomainQ can also check related names. Each kind can be turned on or off in Settings.

| Variant | Example | Notes |
| --- | --- | --- |
| Hyphen variants | `nanobanana3` → `nano-banana-3`, `nano-banana3`, `nanobanana-3` | Word boundaries come from an on-device English word list. |
| Domain hacks | `coolapp` → `cool.app`, `coo.la` | Uses the end of the keyword as the TLD. |
| Drop vowels | `greenapple` → `grnp.pl` | Removes vowels, then looks for a matching domain hack. |
| Short forms | `reference to video` → `reference2video`, `referencevideo` | For words typed with spaces that include filler words (to, for, the, of, and…). Follows **Spaces join words**. |

Domain hacks only use TLDs where anyone can register a second-level name. Brand TLDs (such as `.apple`) and country TLDs that only allow third-level registrations (such as `.np`) are skipped. See the [FAQ](FAQ.md#why-is-a-domain-hack-like-grnp-not-suggested).

## Reading the results

Results are grouped by name. Hyphen variants are grouped with their base name; domain hacks and no-vowel variants get their own groups.

- Tap a group header to collapse or expand it. Use **Collapse all / Expand all** to toggle every group.
- Turn on **Available only** to hide registered domains. Rows that are still being checked stay visible until they resolve.
- When some results have expired (past their expiry date, in redemption or pending delete), an **Expired N** chip appears. Turn it on to show only those. **Available only** and **Expired** are separate views: turning one on turns the other off. Each new search starts with it off.

Each row shows a status and may show tags:

| Tag | Meaning |
| --- | --- |
| Year (e.g. `2009`) or `Nd ago` | When the domain was registered. Recent registrations show days ago. |
| For sale | The name servers point to a known domain parking service. |
| Expiry countdown | The domain expires soon. |
| Drops in ~Nd, Drops in N–Md | The domain has expired: about when anyone can register it again. See [Expired domains](#expired-domains). |
| Restricted | The TLD has registration requirements (for example, residency or a trademark) or is not open to the public. |
| Unknown | The lookup did not give a clear answer. The reason (for example, a timeout or an unreachable server) is shown. For .cn and the Chinese-script xn--fiqs8s and xn--fiqz9s, CNNIC's WHOIS server is sometimes unreachable through a VPN or proxy; DomainQ then asks your DNS service (**Settings > DNS service**) for its real address and queries it directly. If that fails too, the note says so. |

Tap any row to open its details.

## Domain details

For a **registered** domain:

- Registered, expiry and updated dates
- Registrar
- Status codes (for example `clientTransferProhibited`, `redemptionPeriod`)
- Name servers
- The raw RDAP or WHOIS response
- **Traffic estimate** from Similarweb: monthly visits, global and country rank, bounce rate, pages per visit, average visit duration, traffic sources and top countries. On some networks Similarweb blocks the request; use **Open on Similarweb** to view it in a browser instead. This can be turned off in Settings.
- **When it drops**, for an expired domain (see [Expired domains](#expired-domains))
- **Preview site** opens the website in an in-app browser.

For an **available** domain:

- A **Register** guide with links to Cloudflare, Spaceship, NameSilo, Namecheap and Porkbun. Links open in a half-screen in-app browser (Custom Tab), so you can compare prices and return to DomainQ quickly.

For every domain, the **History** card shows the registry's record and the website's past (see [History](#history)).

From the detail screen you can also add the domain to **Favorites**.

## Expired domains

DomainQ reads where an expired domain is in the registry's deletion cycle and estimates when anyone can register it again.

| Stage | What it means | How the date is worked out |
| --- | --- | --- |
| Expired | Past its expiry date. The owner can still renew it, and the registrar may auction it instead. | A range: deleted today at the earliest, at the end of the grace period at the latest, plus the redemption and pending-delete periods. |
| Redemption | The registrar has deleted it, but the owner can still restore it. | From the day the registry moved it into redemption (its "last changed" date), plus redemption and pending delete. |
| Pending delete | It can no longer be restored. The registry releases it when this stage ends. | From the day it entered pending delete. |
| Being restored | The owner is restoring it. | No date: it normally won't be released. |

The timelines are the ones the registries publish:

- **Generic TLDs** (.com, .net, .org, .app, .xyz and the rest): grace up to 45 days, redemption 30 days, pending delete 5 days (ICANN). Verisign (.com, .net) releases names in its daily run on the 6th day of pending delete, around noon UTC.
- **.uk:** released 95 days after expiry (Nominet, until 11 May 2027).
- **.us, .in, .me, .so, .to, .cc:** 45 / 30 / 5 days.
- **.de, .fr:** 30-day redemption. **.eu, .nl, .be, .ch, .li:** 40-day quarantine. **.es:** free 10 days after expiry.
- **Other country TLDs** (for example .io, .ai, .co, .cn, .jp) don't publish a timeline, so DomainQ shows the stage without a date.

On the detail screen, the **When it drops** card shows the stage, the expected date, the registry's timeline and where it comes from. Dates are estimates: until a name is released, its registrar can still renew, auction or restore it, and backorder services try to register popular names the moment they drop. Add a domain to Favorites to get a reminder when it becomes available.

Expired .com and .net names that a registrar keeps for its own auction look like ordinary renewed domains in the registry, so DomainQ can't flag them.

## History

The **History** card on the detail screen has two parts:

- **Registry record** (registered domains): the dated events the registry publishes for the current registration, such as Registered, Transferred, Last changed and Expiry. For a domain in redemption or pending delete, the "last changed" date is shown as the day that stage began. Registries only keep the current registration; earlier owners are not published.
- **Website archive:** tap **Look up in the Wayback Machine** to see how often the Internet Archive captured the domain's home page: the first and latest capture, the total, and a bar for each year. Tap a year to open its capture calendar, or open the earliest page, the latest page or all captures in an in-app browser.
  - If captures go back before the current registration date, the domain most likely belonged to someone else before.
  - For an available domain, captures show that it was used before.
  - This sends the domain name to archive.org, only when you tap. The result is kept on your device for a day; clearing the lookup cache deletes it.

## Exporting results

Tap the export icon next to the result count to save or share the current results as **Excel (.xlsx)**, **CSV**, **PDF** or a **Long image**.

- The long image is styled like the app: grouped results with their tags and a summary at the top.
- Its footer has a QR code that opens the DomainQ download page, so whoever receives the image can install the app.
- **Save** writes a file where you choose; **Share** sends it to another app.

## Background searches

Large searches (for example, a keyword against All TLDs) can take a while.

- Tap **Run in background** to keep the search going while you use other apps.
- A pinned progress notification shows how far the search has got (for example `29 / 66 checked`) and has a **Stop** button. It stays until the search ends and can't be swiped away.
- When it finishes, you get a **Search finished** notification.

Notifications require the notification permission on Android 13 and later. See [Settings > Notifications](#notifications-and-permissions).

## Clipboard suggestions

When you return to DomainQ and the clipboard contains something that looks like a domain or keyword, DomainQ offers to search it.

- Web addresses are cleaned first: `https://www.example.com/a/b?x=1` is offered as `example.com`.
- Each copied item is offered only once.
- The clipboard is read only when the app comes to the foreground.
- Turn this off with **Settings > Clipboard suggestions**.

See the [Privacy Policy](PRIVACY.md#clipboard) for details.

## Price comparison

The detail screen shows what registrars charge for the domain's TLD, sorted by **renewal price** — the price you keep paying every year.

- For an **available** domain: first-year and renewal price per registrar; the lowest renewal is highlighted. Tap a row to open that registrar's order page.
- For a **registered** domain: transfer and renewal prices, useful when it is about to expire; in redemption, the restore price where available.
- Prices come from the registrars' own official public price lists (currently Porkbun and OVHcloud) and are converted to your display currency with the European Central Bank's daily reference rates. They exclude taxes, coupons and premium-name pricing, so always confirm at checkout.
- Price lists are downloaded at most once a day. No domain names are sent — only the full price lists are fetched.
- Turn this off, or change the display currency, under **Settings**.

## Related sites

DomainQ can tell you when a registered domain seems to belong to the same owner as other domains you have checked. It compares fingerprints that owners tend to reuse:

- **Name servers.** Every lookup records the domain's name servers. Defaults that thousands of unrelated owners share (registrar and DNS-host defaults such as Namecheap, GoDaddy, Google, Azure, Vercel or NS1) and parking pages are ignored. Cloudflare gives each account its own pair of name servers, but reuses pairs across accounts, so a shared Cloudflare pair is only a **weak** hint.
- **Analytics and ad codes** (opt-in). With **Detect analytics and ad codes** on, DomainQ reads the home page of each registered domain you search by its full name (up to 20 per search) or open in the detail screen, once a week at most. If the page loads a Google Tag Manager container, the container is read too. It looks for the IDs of 30+ tools, including Google Analytics, Tag Manager, Google Ads, AdSense, Meta Pixel, Microsoft Clarity, Hotjar, Yandex Metrica, TikTok, Baidu Tongji, CNZZ, 51.la, Umami, Plausible, Fathom, Matomo, Mixpanel, PostHog, HubSpot, Crisp and tawk.to. A self-hosted analytics server and a redirect to another site also count.

When a match is found:

- A notice pops up at the bottom of the screen, for example *Related: superuser.com and serverfault.com, askubuntu.com — Same Google Analytics tag*. Tap **View** to open the domain.
- Result rows show a **N related** tag.
- The detail screen shows a **Related sites** card. Each shared fingerprint is marked **Strong** (an analytics or ad ID) or **Weak** (name servers, or an ID shared by more than 25 of your domains, such as a theme default). Tap a domain to open it. Below that are the name servers and IDs found on this site, and **Read again** reads the home page now.

Keep in mind:

- Matches only come from domains you have checked on this device. DomainQ does not search the internet for other sites with the same ID.
- Some sites block automated visits (for example with a Cloudflare challenge); the card then says the page could not be read, and IDs found earlier are kept.
- A shared ID is strong evidence of a shared owner or agency, not proof.
- Records stay on your device. **Clear lookup cache** deletes them too.

## AI apps (MCP)

DomainQ can serve its lookups to AI apps (Claude, ChatGPT, Codex, Cursor and others) over MCP, the Model Context Protocol. Open **Settings → AI apps (MCP)**.

1. Turn on **Run MCP server**. A notification shows while it runs. The local endpoint is `http://127.0.0.1:8787/mcp` (if that port is busy, the screen shows the one in use).
2. To reach it from another device, turn on **Temporary Cloudflare tunnel**. After a few seconds the screen shows a public `https://….trycloudflare.com/mcp` address. No Cloudflare account or domain is needed; the address changes every time the tunnel starts.
3. Tap **Copy connect prompt** and paste it into your AI app. The prompt tells the app how to add DomainQ (Claude Code, Codex, Cursor, Claude Desktop, or apps that take a connector URL) and to check it once. Apps that only take a URL can use **Copy URL**.

On a computer connected by USB, you can skip the tunnel: run `adb forward tcp:8787 tcp:8787` and use `http://127.0.0.1:8787/mcp`.

What the AI app can do:

- `search_domains`: check keywords and domains across TLDs, with the same input rules and variants as the Search tab. Results include notable findings, such as names about to drop, parked or for-sale names, and domains that share name servers.
- `domain_details` and `domain_history`: registrar, dates, statuses, name servers, the release estimate of an expired name, registry events and (on request) Wayback Machine captures.
- `list_tlds`, `list_tld_groups` and `save_tld_group`: browse TLDs and keep named TLD groups.
- `server_status`: what the server is doing.
- Five saved prompts: name ideas, domain report, drop watch, brand check and bulk check.

Keep in mind:

- The prompt and the URL contain an access token. Share them only with your own AI apps. **Reset token** disconnects every app that has the old one; copy the prompt again to reconnect.
- Through the tunnel, requests pass through Cloudflare, and long searches return after at most 90 seconds without live progress. Unfinished lookups are listed so the app can ask again.
- The tunnel is available on 64-bit ARM phones (arm64-v8a). On other phones the local server still works.
- Android may stop background apps to save battery. Under **Keep running in the background**, exempt DomainQ from battery optimization, and on Xiaomi, Huawei, Honor, OPPO, OnePlus, vivo or Samsung phones open **Autostart and background settings** and allow DomainQ to run in the background.
- Turning off **Run MCP server** stops the tunnel too.

## Favorites and reminders

Add a domain to **Favorites** with the star on its result row or in its detail screen.

When **Reminders** are on, DomainQ rechecks your favorites in the background and notifies you when:

- A registered domain expires in **30, 7 or 1 days**
- A domain has **expired**
- A domain enters **redemption** or **pending delete**, which often means it may soon become available

Rechecks run every **6, 12 or 24 hours** (set in Settings). Use **Check now** to run one immediately; the last check time is shown below it. Tap a reminder notification to open that domain.

## History and recent searches

- **History** keeps one entry per query and TLD set. Tap an entry to run it again. Use **Clear all** to remove every entry.
- When the search box is empty, the Search screen shows **recent searches** as chips. Tap one to rerun it.

## Settings

### Search

| Setting | Description |
| --- | --- |
| Default TLDs | The TLD set selected for new searches. |
| Spaces join words | Treat `nano banana` as one name (`nanobanana`, `nano-banana`). When off, spaces separate keywords. |
| Also try other TLDs | For a full domain such as `coolapp.io`, also check `coolapp` with your other selected TLDs. |
| Hyphen variants | Check hyphenated versions of keywords. |
| Domain hacks | Check names that use part of the keyword as the TLD. |
| Drop vowels | Check vowel-less domain hacks. |
| Traffic estimate | Fetch Similarweb estimates on the detail screen for registered domains. |
| Find related sites | Compare name servers (and, with the next setting, analytics and ad IDs) with domains you have checked, and pop up a notice when they match. On by default. See [Related sites](#related-sites). |
| Detect analytics and ad codes | Read the home page of domains you search by full name or open, to find analytics and ad IDs. Off by default. The site sees one visit from your device, as if you opened it in a browser. |
| Price comparison | Show registrar prices on the detail screen. On by default. |
| Display currency | USD, EUR, CNY, GBP or JPY for price comparison. |
| Clipboard suggestions | Offer to search copied text when you return to the app. |
| DNS precheck (third-party) | Query Cloudflare, Google or AliDNS public DNS before the registry. Off by default; when off, only registry data is used. |
| Concurrency | Number of parallel lookups, 1 to 8. |
| Cache duration | How long lookup results are reused: Off, 1 h, 6 h, 24 h or 3 days. |

### Reminders

| Setting | Description |
| --- | --- |
| Reminders | Turn background rechecks of favorites on or off. |
| Interval | Every 6, 12 or 24 hours. |
| Check now | Run a recheck immediately. Shows the last check time. |

### Notifications and permissions

- **Notification permission** shows whether notifications are allowed and opens the system notification settings for DomainQ.
- **App permissions** opens DomainQ's page in Android's app settings.

### Appearance

| Setting | Description |
| --- | --- |
| Theme | System, Light or Dark. |
| Language | System default, English, Français, Italiano, Deutsch, Русский, Simplified Chinese, Traditional Chinese, Japanese, Korean. |
| Interface size | Scales the whole UI, 80% to 120%. |
| Text size | Scales text, 80% to 140%. |

### About

- **Share with friends** opens a sheet with two choices:
  - **Text link:** a short message with the download link. Copy it or share it to any app.
  - **QR code image:** a card in DomainQ's style with a QR code that opens the download page. Save it or share it.
  Both are written in the app's current language.
- **Version**, **Check for updates automatically** (once a day, from GitHub Releases) and **Check for updates now**.

### Data

| Setting | Description |
| --- | --- |
| Google Drive sync | Optional. Syncs your app data to the hidden app data folder in your own Google Drive. Some builds may not include it. |
| Clear lookup cache | Deletes cached lookup results and related-site records. Favorites and history are kept. |
| Android Auto Backup | Android can back up the app's data to your Google account and restore it on a new device. Managed in your system backup settings. |

## Layouts

- **Phone (portrait):** single-pane layout.
- **Landscape:** a navigation rail on the side.
- **Foldables and tablets:** two panes, with the result list on one side and domain details on the other.

Light and dark themes are available; by default DomainQ follows the system setting.

---

Questions not covered here? Check the [FAQ](FAQ.md) or open an issue on [GitHub Issues](https://github.com/seagen-lab/DomainQuery_Android/issues).
