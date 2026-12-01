# Blocked pages: diagnose, then act

## Block types

| Symptom | Likely cause | First move |
|---|---|---|
| 403 immediately, even with a browser-like client | TLS/client fingerprint or IP | Change client, do **not** retry |
| 429 with an HTML body | Rate limit | Back off, then change client |
| "Just a moment...", `cf-chl` | Cloudflare challenge | Browser rung, cookies/profile |
| `sensor_data`, obfuscated JS | Akamai / bot manager | Browser rung, no beacon replay |
| 200 with an empty shell | JS SPA or soft block | Render, or find the API |
| Login or consent wall | Auth/cookie missing | Click consent, reuse session |

## The decisive test: client or IP?

> If a scripted client **and** an automation browser both get 403, but a browser **you started yourself** on the same IP loads the page, the block is the **client** (TLS, CDP, automation flags) - not the address.

Consequence: **change the client, not the IP.** Every retry against a bot manager extends the block. First another impersonation, then a browser, then a profile/cookie.

## Escalation order

1. **Headers and UA** of a real browser, including `Accept-Language` and `Sec-*`.
2. **TLS impersonation**: `curl_cffi` with `impersonate="chrome"` (latest). A pinned old version such as `chrome124` is itself a fingerprint signal today. Firefox impersonation can be *worse* on some sites.
3. **Session and cookies**: reuse a session, export a cookie jar from your own browser, click consent once and reuse it.
4. **Persistent browser profile**: one profile = one fingerprint seed.
5. **Stealth browser**: Camoufox (patched Firefox, unlimited parallel sessions) for parallel jobs; CloakBrowser (Chromium with C++ patches) for the best disguise but one session at a time.
6. **Human behaviour**: `humanize=True`, scrolling, short pauses, homepage warm-up, actively dismissing consent overlays.
7. **Your own Chrome via CDP**: last local rung when framework detection hits.

**Do not:** 403 loops, IP hammering, generic web-proxy relays carrying cookies or auth (man-in-the-middle by construction), CAPTCHA farms.

## Measured, with a caveat

| Route | Result (mobile.de, 2026-07-21) |
|---|---|
| `curl_cffi` chrome120/124/131, safari17_0 | HTTP 200, but only a 2,594 B block page |
| `curl_cffi` firefox133 | HTTP 403 |
| Scrapling fetcher | HTTP 403 |
| CloakBrowser | HTTP 200, 1.59 MB, 1.61 M listings |
| Camoufox (2026-10-25) | HTTP 200, 124 cards, ~17 s |

Anti-bot hit rates from the browser benchmark: nodriver ~100 %, Playwright ~26 %. Playwright is a remote-control framework, not a stealth tool.

**Caveat:** all of these were measured from a data-centre IP. Without stating whether a proxy was in play, the percentages are not comparable. Treat them as direction, not as law.

## Portal matrix (examples, live 2026-10-25)

| Portal | HTTP rung | Working route |
|---|---|---|
| autoscout24 | 200 | curl_cffi |
| kleinanzeigen | 200 | curl_cffi chrome120/124 |
| caraworld | 200 | curl_cffi |
| mobile.de | 403 (Akamai) | Camoufox / Chrome+CDP with warm-up and profile |
| immowelt | 403/404 inconsistent | browser rung |
| immoscout24 (web) | 401/403 | mobile API (OkHttp impersonation) |

After a 403: wait 10-15 minutes, do not retry immediately.

## On this phone

There is no `curl_cffi`, no Camoufox, no CDP. What exists: `http_request` (with custom headers), `extract_web_text`, `fetch_web_page`, and the in-app browser (`browser_open`, `browser_read_page`, `browser_click`, `browser_type`).

So the practical order here is: `extract_web_text` -> `http_request` with a real UA -> `browser_open` + `browser_read_page` -> report the block honestly. Never claim a page you could not read.
