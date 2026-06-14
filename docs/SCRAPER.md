# Scraper

## Content Extraction Strategy Overview

The scraper uses a two-tier extraction strategy:

- **Tier 1 (Primary): Jina Reader API** — serverless, no browser overhead, handles many JS-heavy sites, and returns clean Markdown.
- **Tier 2 (Fallback): Playwright + BeautifulSoup4** — local headless Chromium for sites Jina cannot access.

This design keeps the common path fast while preserving resilience for dynamic or Jina-blocked pages.

## Tier 1 — Jina Reader API

### How it works

Call:

```text
GET https://r.jina.ai/{target_url}
```

Example:

```text
GET https://r.jina.ai/https://example.com/article
```

Jina Reader fetches the target page, renders or extracts the main content, and returns clean Markdown suitable for LLM summarization.

### Authentication

Optional header:

```http
Authorization: Bearer {JINA_API_KEY}
```

A Jina API key improves rate limits and is recommended for repeated portfolio demos or larger research runs.

### Benefits

- Zero browser overhead.
- Fast for most public pages, commonly around 1–2 seconds depending on target site and network conditions.
- Handles many JavaScript-rendered pages server-side.
- Returns Markdown instead of noisy raw HTML.
- Reduces local dependency complexity.

### Limitations

- Free tier is rate-limited.
- Cannot access pages requiring login, cookies, or interactive authentication.
- Some sites may block Jina or return sparse content.
- Final extraction quality depends on Jina's rendering and content-selection pipeline.

### When to use

Use Jina Reader first for every URL.

## Tier 2 — Playwright Fallback Strategy

### Trigger

Use Playwright fallback when Jina returns:

- HTTP error response.
- Timeout.
- Empty content.
- Captcha or bot-detection page.
- Sparse Markdown that appears unusable.

### Browser

Use headless Chromium through Playwright 1.60.0.

### Wait strategy

- Navigate to the target URL.
- Wait for `networkidle` when practical.
- Add explicit waits for likely article containers such as `article`, `main`, or semantic content selectors.
- Avoid waiting indefinitely on ad trackers or analytics endpoints.

### Timeout

Use the `PLAYWRIGHT_TIMEOUT_MS` environment variable. Default:

```text
30000
```

## BeautifulSoup Parsing

BeautifulSoup parsing is used only in the Playwright fallback path.

### Target tags

Extract text from:

- `<article>`
- `<main>`
- `<p>`
- `<h1>` through `<h4>`
- `<li>`
- `<blockquote>`

### Remove

Strip or ignore:

- `<nav>`
- `<footer>`
- `<script>`
- `<style>`
- `<noscript>`
- `<form>`
- ad containers such as common `.ad`, `.ads`, `.advertisement`, and `[class*="promo"]` selectors

### Output

Return cleaned plain text with normalized whitespace and preserved heading structure where possible.

## Content Chunking

Apply chunking to content from both tiers before summarization.

| Setting | Value |
| --- | ---: |
| Chunk size | ~2,000 tokens |
| Overlap | ~200 tokens |
| Long-page threshold | ~10,000 tokens |
| Summarizer | Claude Opus 4.8 via OpenRouter |

Why chunking matters: Claude Opus 4.8 has a very large context window, but chunked summarization improves focus, reduces missed details, and produces better per-section evidence summaries.

## Anti-Bot & Ethics

- Respect `robots.txt` before scraping.
- Rate limit DuckDuckGo calls with at least 0.5 seconds between requests; use at least 1.5 seconds for repeated searches or heavier demo runs.
- Rate limit Jina calls with at least 0.5 seconds between requests on the free tier.
- Use user-agent rotation only for the Playwright fallback path and only where permitted by the target site.
- Do not scrape paywalled content.
- Do not bypass authentication, CAPTCHA, or access controls.
- Prefer official APIs when available.
- Log skipped URLs and reasons instead of forcing access.

## Decision Flow Diagram

```text
URL received
    │
    ▼
Try Jina Reader (r.jina.ai/{url})
    │
    ├── SUCCESS (200, non-empty) ──→ Return Markdown ✅
    │
    └── FAIL (timeout / empty / 4xx) ──→ Try Playwright + BS4
                                                  │
                                                  ├── SUCCESS ──→ Return cleaned text ✅
                                                  │
                                                  └── FAIL ──→ Log & skip URL ⚠️
```

## Error Handling Table

| Scenario | Tier | Handling Strategy |
| --- | --- | --- |
| Jina timeout | Jina Reader | Retry once with bounded backoff; then call Playwright fallback. |
| Jina HTTP 404 | Jina Reader | Skip URL unless Playwright can verify a redirected or dynamic version. |
| Jina HTTP 403 or bot challenge | Jina Reader | Do not retry aggressively; call Playwright fallback once, then skip. |
| Jina returns empty Markdown | Jina Reader | Treat as failure and call Playwright fallback. |
| Playwright timeout | Playwright + BS4 | Log URL, mark as skipped, continue with next URL. |
| Playwright detects login or paywall page | Playwright + BS4 | Skip URL; do not bypass access controls. |
| BeautifulSoup extracts too little text | Playwright + BS4 | Mark as low-confidence; skip summarization if below minimum content threshold. |
| Redis cache unavailable | Cache layer | Continue without cache and log a cache-disabled warning. |
| DuckDuckGo rate limit | Search | Sleep, retry once, and reduce result count if needed. |
