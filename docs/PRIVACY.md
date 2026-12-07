# DomainQ Privacy Policy

**Effective date:** 2026-12-07

This policy explains what data the DomainQ Android app (package `app.seagenlab.domainquery`, published by seagen-lab) handles and where it goes.

## Summary

- No account or sign-in is required.
- No analytics, crash reporting, advertising or tracking SDKs.
- Your searches, favorites, history and settings are stored on your device.
- The app sends domain names to third parties only as needed to look them up, as described below.
- We (the publisher) do not operate any server that receives your data.

## Data stored on your device

DomainQ stores the following locally in its private app storage:

- Favorites and their last known status
- Search history and recent searches
- Cached lookup results (you can clear them in Settings, or set the cache duration to Off)
- Wayback Machine capture counts for domains you looked up there, kept for a day and deleted when you clear the lookup cache
- Related-site records: the name servers of registered domains you have checked and, if you turn on **Detect analytics and ad codes**, the analytics and ad IDs found on their home pages. They are used only to show related sites on your device, are not included in Google Drive sync, and are deleted when you clear the lookup cache.
- Settings and preferences
- If you use **AI apps (MCP)**: the server's access token, TLD groups saved by AI apps, and any prompt files you add. They are kept in private app storage and deleted when you uninstall the app.
- Clipboard fingerprints (see [Clipboard](#clipboard))

This data stays on your device unless you use Android Auto Backup or Google Drive sync (see below). Uninstalling the app deletes it.

## Network requests

DomainQ connects directly from your device to the following services. Each service receives your IP address and standard connection information as part of any internet request, and handles it under its own privacy policy.

| Recipient | When | What is sent |
| --- | --- | --- |
| **IANA** (iana.org servers, including `whois.iana.org`) | To download the TLD list, the RDAP bootstrap file, and to find a TLD's WHOIS server | Requests for public lists; a TLD name when looking up its WHOIS server |
| **TLD registries' RDAP and WHOIS servers** (as listed by IANA) | Every domain lookup | The domain name being checked |
| **Public DNS resolvers**: Cloudflare, Google, AliDNS (DNS-over-HTTPS) | If you turn on **DNS precheck** (**off by default**). Also, whatever that setting is, when CNNIC's WHOIS server (for .cn and the Chinese-script xn--fiqs8s and xn--fiqz9s) doesn't answer by its name, for example through a VPN or proxy: one request to the resolver selected in Settings, repeated at most once per DNS record lifetime | With DNS precheck: the domain name being checked. For CNNIC: only the server name `whois.cnnic.cn`, never the domain being checked |
| **Similarweb** | When you open the detail screen of a registered domain and **Traffic estimate** is on. Can be turned off in Settings. | The domain name |
| **Websites of domains you check** | Only if you turn on **Detect analytics and ad codes** (**off by default**): when you search a registered domain by its full name or open its details, at most once a week per domain, or when you tap **Read again** | One ordinary request for the home page (`https://` first, then `http://`), with a standard mobile browser user agent and no cookies, as if you opened the site in a browser |
| **Google Tag Manager** (`www.googletagmanager.com`) | With **Detect analytics and ad codes** on, when a home page loads a Tag Manager container | A request for that public container file (`gtm.js?id=GTM-…`); the domain name is not included |
| **Internet Archive** (`web.archive.org`) | Only when you tap **Look up in the Wayback Machine** on a domain's detail screen | The domain name, to read the capture calendar of its home page |
| **Google Drive** (your own account) | Only if you turn on **Google Drive sync** | Your DomainQ data, stored in your Drive's hidden app data folder (`appDataFolder`), which is only accessible to DomainQ |
| **Porkbun** (`api.porkbun.com`) and **OVHcloud** (`eu.api.ovh.com`) | When you open a domain's details with **Price comparison** on (on by default), at most once a day | A request for each registrar's full public price list; **no domain names** |
| **European Central Bank** (`ecb.europa.eu`) | With **Price comparison** on, at most once a day | A request for the public daily exchange-rate file |
| **GitHub** (`api.github.com`) | At most once a day when **Check for updates automatically** is on (on by default), or when you tap **Check for updates now** | A request for the latest public release of DomainQ; no personal data |
| **Cloudflare** (`trycloudflare.com` and Cloudflare's tunnel network) | Only while **Temporary Cloudflare tunnel** is on in **AI apps (MCP)** (**off by default**) | The tunnel connection itself. Requests from your AI apps, including the domains they ask about and their results, pass through Cloudflare to the server on your phone, under Cloudflare's policies |
| **Websites you choose to open** | When you tap **Preview site**, **Open on Similarweb**, a Wayback Machine link in the History card, or a registrar link in the Register guide | Opened in an in-app browser tab (Custom Tab) provided by your browser, subject to that browser's and website's policies |

With **Run MCP server** on (**off by default**), DomainQ listens on `127.0.0.1` (this phone only). AI apps that have the access token, on this phone or through the tunnel, can ask it to look up domains; those lookups make the same registry and Internet Archive requests described above.

Registrar links in the Register guide (Cloudflare, Spaceship, NameSilo, Namecheap, Porkbun) are ordinary links. DomainQ does not share any data with these registrars beyond opening their page.

## Clipboard

If **Clipboard suggestions** is on (it can be turned off in Settings):

- DomainQ reads the clipboard **only when the app comes to the foreground** (on resume), to offer a search for copied text that looks like a domain or keyword.
- Each copied item is checked once. To avoid asking twice about the same item, DomainQ stores only a fingerprint: the clipboard item's timestamp and a hash. The clipboard text itself is not stored or sent anywhere.
- Clipboard contents are only searched if you accept the suggestion.

## Notifications

DomainQ asks for the notification permission (Android 13 and later) to show:

- Progress and "search finished" notifications for background searches
- Reminders about your favorites (upcoming expiry, expired, redemption or pending delete)

Notifications are generated on your device. You can deny or revoke the permission at any time in Android settings; the rest of the app keeps working.

## Background work

When reminders are on, DomainQ periodically rechecks your favorites in the background (every 6, 12 or 24 hours). These rechecks make the same registry requests described above, for your favorite domains only.

When **Run MCP server** is on, DomainQ keeps a foreground service with a notification running, so AI apps can reach it until you turn it off.

## Backups

- **Android Auto Backup:** if backup is enabled on your device, Android may back up DomainQ's app data to your Google account under Google's policies, and restore it on reinstall or a new device. You control this in your system settings.
- **Google Drive sync:** optional and off unless you enable it. It requires you to sign in to Google and grant access to the app data folder only. DomainQ does not access any other files in your Drive. This feature may be unavailable in some builds.

## Children

DomainQ is a general-purpose utility, not directed at children, and does not knowingly collect personal information from anyone.

## Data sharing and sale

We do not sell, rent or share your data. We do not receive your data at all, except what you choose to include when contacting us through GitHub Issues.

## Your choices

- Turn off **Traffic estimate**, **Find related sites**, **Detect analytics and ad codes**, **Clipboard suggestions**, **DNS precheck**, **Reminders** or **Google Drive sync** in Settings, and **Run MCP server** or **Temporary Cloudflare tunnel** in **AI apps (MCP)**.
- Clear the lookup cache or history at any time.
- Delete all data by clearing the app's storage or uninstalling it.

## Changes

If this policy changes, the updated version will be published in this repository with a new effective date.

## Contact

For questions about this policy, open an issue on [GitHub Issues](https://github.com/seagen-lab/DomainQuery_Android/issues).
