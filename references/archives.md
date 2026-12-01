# When nothing works: copies instead of live access

Order, cheap to expensive, with honest provenance.

| Route | What | Provenance |
|---|---|---|
| SSR hydration | data is already in the HTML | live |
| URL variants | AMP, `?output=1`, `?outputType=amp`, print | live |
| Cookie jar | logged-in or consent cookies | live |
| Jina Reader `r.jina.ai` | server-side rendering to Markdown | live |
| Wayback `archive.org/wayback/available?url=...` | snapshot plus timestamp | **snapshot** |
| archive.today | rotate `.ph -> .md -> .li -> .is` | **snapshot** |
| API pivot | `/api`, `/graphql`, RSS, sitemap | live |

```bash
curl -sL "https://archive.org/wayback/available?url=URL"
curl -sL "https://web.archive.org/cdx/search/cdx?url=URL&output=json&limit=10"
```

## Fake successes that return 200 and lie

- **Google Cache is dead** (removed February 2024, operator gone September 2024). It returns a search interstitial, not a copy.
- **AMP caches** are gone as a route: Google no longer serves AMP pages from its own cache. The old meta-refresh stub problem is moot because the vector no longer exists.
- **429 pages** from archive.today are several KB of HTML. Check the body, not just status and size.

## Detection markers

- Body below a byte minimum
- Meta refresh or JS redirect back to the original host
- Title "Just a moment", "Redirecting", "Attention Required"
- Paywall vocabulary: "subscribe to continue", "kostenpflichtig", "weiterlesen mit ..."

## Citation rule

Never present a snapshot as the live page. Cite it as "as archived 2026-08-06" with the snapshot URL. A wrong date is worse than a missing fact.
