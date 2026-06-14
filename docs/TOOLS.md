# Tools

All tools are designed as LangChain-compatible schemas and can be attached to LangGraph nodes or used independently in tests.

## Tool 1: `web_search_tool`

**Description:** Searches the public web with DuckDuckGo and returns top result metadata.

**Package:** `duckduckgo-search` 8.1.1. The current module import is `from ddgs import DDGS`.

**Input schema:**

```python
class WebSearchInput(BaseModel):
    query: str = Field(description="Research query to search")
    max_results: int = Field(description="Number of results to return", ge=1, le=20)
```

**Output schema:**

```python
class WebSearchOutput(TypedDict):
    results: list[dict[str, str]]
    errors: list[str]
```

**Return type:** `dict` containing `results` and `errors`.

**Implementation contract:**

```python
DDGS().text(query, max_results=N)
```

**Error handling strategy:**

- Sleep 0.5 seconds between repeated DuckDuckGo calls.
- Catch rate-limit or network exceptions and return an error instead of crashing the graph.
- Deduplicate results by normalized URL.
- Skip malformed URLs and non-HTTP schemes.

## Tool 2: `jina_reader_tool`

**Description:** Primary content extraction tool. Calls Jina Reader API to convert a URL into clean Markdown.

**Endpoint:** `GET https://r.jina.ai/{url}`

**Authentication:** Optional `Authorization: Bearer {JINA_API_KEY}` header for higher rate limits.

**Input schema:**

```python
class JinaReaderInput(BaseModel):
    url: str = Field(description="Target URL to read")
    timeout_seconds: int = Field(default=30, description="Request timeout")
```

**Output schema:**

```python
class JinaReaderOutput(TypedDict):
    url: str
    markdown: str
    reader_method: Literal["jina"]
    cached: bool
```

**Return type:** `dict` containing URL, Markdown content, method, and cache status.

**Error handling strategy:**

- Raise `JinaReaderError` on timeouts, non-200 responses, empty content, or invalid Markdown.
- Check Redis cache before calling Jina.
- Cache successful Markdown responses with `CACHE_TTL_SECONDS`.
- Include status code and response preview in logs.
- Trigger `playwright_scraper_tool` when Jina fails.

## Tool 3: `playwright_scraper_tool`

**Description:** Fallback scraper used only when Jina Reader cannot fetch a page.

**Technology:** Playwright headless Chromium + BeautifulSoup4.

**Input schema:**

```python
class PlaywrightScraperInput(BaseModel):
    url: str = Field(description="Target URL to scrape")
    timeout_ms: int = Field(default=30000, description="Browser page timeout")
    headless: bool = Field(default=True, description="Run Chromium headless")
```

**Output schema:**

```python
class PlaywrightScraperOutput(TypedDict):
    url: str
    text: str
    reader_method: Literal["playwright"]
    cached: bool
```

**Return type:** `dict` containing URL, cleaned plain text, method, and cache status.

**Error handling strategy:**

- Use only after Jina failure.
- Handle JS-heavy SPAs with `networkidle` plus explicit waits.
- Retry transient bot-detection or timeout failures with bounded backoff.
- Skip login, paywall, and authentication-required pages.
- Remove navigation, footer, scripts, styles, and ad containers before text extraction.

## Tool 4: `page_summarizer_tool`

**Description:** Summarizes extracted page content with Claude Opus 4.8 through OpenRouter.

**Model:** `anthropic/claude-opus-4-8`

**LangChain integration:**

```python
ChatOpenAI(
    base_url=OPENROUTER_BASE_URL,
    api_key=OPENROUTER_API_KEY,
    model=OPENROUTER_MODEL,
)
```

**Input schema:**

```python
class PageSummarizerInput(BaseModel):
    url: str = Field(description="Source URL")
    content: str = Field(description="Markdown or cleaned text to summarize")
    reader_method: Literal["jina", "playwright"] = Field(description="Extraction method used")
```

**Output schema:**

```python
class PageSummary(TypedDict):
    url: str
    summary: str
    key_points: list[str]
    reader_method: Literal["jina", "playwright"]
```

**Return type:** `dict` containing `summary`, `key_points`, and metadata.

**Chunking logic:**

- If content is greater than approximately 10,000 tokens, split into 2,000-token chunks with 200-token overlap.
- Summarize each chunk independently.
- Merge chunk summaries into a page-level summary.
- Preserve source URL and extraction method for citation tracking.

**Error handling strategy:**

- Retry transient OpenRouter 429 or 5xx responses with exponential backoff.
- Return a partial summary if at least one chunk succeeds.
- Mark the page as `skipped` if all summarization attempts fail.
- Log token usage and model response metadata when available.

## Tool 5: `report_generator_tool`

**Description:** Assembles final Markdown report from all page summaries using Claude Opus 4.8 through OpenRouter.

**Model:** `anthropic/claude-opus-4-8`

**Input schema:**

```python
class ReportGeneratorInput(BaseModel):
    topic: str = Field(description="Original research topic")
    page_summaries: list[PageSummary] = Field(description="Summaries from reader_summarizer_node")
    max_tokens: int = Field(default=4000, description="Maximum output tokens")
```

**Output schema:**

```python
class ReportGeneratorOutput(TypedDict):
    report: str
    source_urls: list[str]
```

**Return type:** `dict` containing Markdown report and source URL list.

**Expected report structure:**

```markdown
# {Title}

## Executive Summary

## Key Findings

## Sources

## Conclusion
```

**Error handling strategy:**

- If no summaries are available, return an error report instead of fabricating sources.
- If summaries conflict, preserve disagreement in `Key Findings`.
- Retry transient OpenRouter failures with bounded backoff.
- Keep final report under `REPORT_MAX_TOKENS`.
- Include every processed source URL in the `Sources` section.
