# Checklist

## The 8-step routine for a new source

1. Read `robots.txt`, terms of use and sitemap. (2 min)
2. Fetch the page with a browser UA; check status, size, title. (3 min)
3. Search the HTML for `__NEXT_DATA__`, JSON-LD, `application/json`. (3 min)
4. If data is missing: look at the network tab - XHR or GraphQL? (5 min)
5. Replay the endpoint with `curl` and a browser UA. (5 min)
6. Write the parser: CSS to JSON for lists, text extraction for articles. (5 min)
7. Add rate limit, timeout, retry, change gate. (5 min)
8. Two runs: diff the output, count tokens, test the browser rung on 403. (2 min)

**Success criterion:** the second run needs no browser and returns the same fields as the first. Otherwise the API derivation is not finished.

## 15 pitfalls

- [ ] Silent fallback - log it visibly, mark it in the result
- [ ] Unverified endpoint assumption - check against the real response
- [ ] Unverified structure assumption - check against the real response
- [ ] Missing retries - retries with a budget
- [ ] Misread empty response - check status code and challenge markers
- [ ] Blindly bypassing blocks - classify first, then answer
- [ ] Reaching for the browser too early - climb the ladder rung by rung
- [ ] Wrong TLS fingerprint - set it browser-like
- [ ] Leaving a browser running permanently - capture once, then use a client
- [ ] Judging data before extraction is complete - extract fully first
- [ ] Ignoring the token budget - cap it before you start
- [ ] Missing deduplication - its own layer
- [ ] No rate limit - its own layer
- [ ] No error handling - its own layer
- [ ] Escalating live instead of using an archive - archives first
- [ ] Automating before understanding - understand first

## Legal gate

- [ ] `robots.txt` state documented (date, URL, wording)
- [ ] Terms-of-use clause on scraping checked and quoted
- [ ] Data categories with and without personal reference recorded
- [ ] Legal basis documented
- [ ] Deletion deadline defined
- [ ] Release by a named person
- [ ] No IP rotation in use
- [ ] Cookie export only from your own account, never past a paywall
- [ ] CDP only in your own environment, no stealth spoofing
- [ ] HAR redacted before deletion, deletion logged
- [ ] Extracts shared only as aggregates
