# Token budget: the real numbers

Measured on a 253 KB classifieds listing page (2026-07-10). Treat as a snapshot, not a law - re-measure before production decisions.

| Method | Tokens | Reduction | Time |
|---|---:|---:|---:|
| Raw HTML | 64,782 | - | - |
| BeautifulSoup `get_text` | 3,997 | -94 % | 168 ms |
| trafilatura Markdown | 909 | -99 % | 156 ms |
| selectolax CSS to JSON | 537 | -99 % | 6.5 ms |

Raw HTML in a prompt is the most expensive mistake in the trade: 99 % of it is markup the model never needed.

## What to strip before anything reaches the context

1. `<script>`, `<style>`, `<noscript>` blocks
2. `data-*`, `aria-*`, `nonce`, `integrity`, `crossorigin` attributes
3. Navigation, footer, cookie banners, related-links rails
4. Repeated whitespace
5. Base64 images and inline SVG

## Choosing the extraction

| Page type | Use | Why |
|---|---|---|
| Listing / table with a known schema | CSS to JSON (selectolax locally, or `browser_read_page` refs) | 537 vs 64,782 tokens |
| Article, documentation, detail page | trafilatura / `extract_web_text` | keeps tables and links, drops chrome |
| Short page, recall matters | trafilatura with `favor_recall=True` | catches the thin content |
| Mass scan | `fast=True` | speed over completeness |
| Never | trafilatura on listing pages | pulls navigation and footer into the result |

## Change gate: do not parse what did not change

Hash the page after stripping volatile parts. Parse only when the hash moved.

```python
import hashlib, re

def change_hash(html: str) -> str:
    s = re.sub(r"<script[^>]*>.*?</script>", "", html, flags=re.S | re.I)
    s = re.sub(r"<style[^>]*>.*?</style>", "", s, flags=re.S | re.I)
    s = re.sub(r"<noscript[^>]*>.*?</noscript>", "", s, flags=re.S | re.I)
    s = re.sub(r'\b(data-[\w-]+|aria-[\w-]+|nonce|integrity|crossorigin)=["\'][^"\']*["\']', "", s)
    s = re.sub(r"\s+", " ", s)
    return hashlib.sha256(s.encode()).hexdigest()
```

Keep a `--skip-change-gate` escape hatch. Do not apply it to session URLs, where every request is a different URL and the hash never matches.

## Deduplication order

1. Provider or portal ID
2. Canonical URL (`<link rel=canonical>` or header)
3. Content hash over `sha256(title + provider)`
4. TTL for stale entries (e.g. 30 days)
5. No LLM for dedup - deterministic keys are enough

## Agent rules

1. Map first (URLs only), then headings (is the page worth it?), then schema or full text. Never open everything blindly.
2. Structure before prompt: CSS to JSON or `page.evaluate()`, only the JSON goes to the model.
3. Bulk to disk, only the statistics into the context.
4. Hard caps: max tokens per page, max pages overall. A crawl without both is a bug.
5. JSON-LD first: 0 tokens, 0 requests.
