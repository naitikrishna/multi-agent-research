# Agents

This project uses four LangGraph agents. Agents do not call each other directly; they read and update a shared typed state through graph nodes.

## Agent 1: Orchestrator Agent

- **Role:** Entry point for the workflow. Decomposes the user query, validates intent, manages overall flow, and writes routing decisions into state.
- **LangGraph node name:** `orchestrator_node`

### Inputs

| Field | Type | Description |
| --- | --- | --- |
| `topic` | `str` | User-submitted research topic. |
| `config` | `dict` | Runtime settings such as `DDG_MAX_RESULTS`, `SCRAPER_MAX_PAGES`, and `REPORT_MAX_TOKENS`. |
| `messages` | `list` | Optional conversation history for future human-in-the-loop workflows. |

### Outputs

| Field | Type | Description |
| --- | --- | --- |
| `routing_reason` | `str` | Explanation for the next routing decision. |
| `errors` | `list[str]` | Validation errors, if any. |
| `research_results` | `list[dict]` | Empty until the Research Agent runs. |
| `page_summaries` | `list[dict]` | Empty until the Reader + Summarizer Agent runs. |

### Decision Logic

- If `topic` is empty or too short, route to `END` with a user-facing validation error.
- If the topic is valid, route to `research_node`.
- If a prior cached final report exists for the same normalized topic and source set, route to `report_writer_node` or return the cached report depending on UI behavior.
- If a downstream node has failed repeatedly, route to `END` with an error summary instead of retrying indefinitely.

### Stopping Conditions

- Invalid topic.
- No search results found.
- All selected URLs failed extraction and summarization.
- Final report already generated.
- Maximum graph recursion or retry budget reached.

## Agent 2: Research Agent

- **Role:** Uses the `duckduckgo-search` Python package to find top public URLs for the query.
- **LangGraph node name:** `research_node`
- **Max URLs to collect:** Configured via `DDG_MAX_RESULTS`.

### Inputs

| Field | Type | Description |
| --- | --- | --- |
| `topic` | `str` | Normalized research query. |
| `DDG_MAX_RESULTS` | `int` | Maximum number of URLs to return. |

### Outputs

`research_results`: list of dictionaries.

```json
[
  {
    "url": "https://example.com/article",
    "title": "Example article title",
    "snippet": "Short result snippet from DuckDuckGo."
  }
]
```

### Decision Logic

- Normalize whitespace in the query.
- Call `DDGS().text(query, max_results=N)`.
- Deduplicate URLs by normalized hostname and path.
- Prefer public, indexable pages over PDFs, login pages, and error pages.
- Add a 0.5 second sleep between repeated DDG calls.

### Stopping Conditions

- No results found.
- Query triggers repeated DuckDuckGo throttling.
- `research_results` reaches `DDG_MAX_RESULTS`.

## Agent 3: Reader + Summarizer Agent

- **Role:** For each URL, fetches clean Markdown via Jina Reader API, falls back to Playwright + BeautifulSoup4 if Jina fails, chunks long pages, and summarizes content with OpenRouter.
- **LangGraph node name:** `reader_summarizer_node`
- **Primary path:** Jina Reader API because it is fast, serverless, and handles many JS-heavy sites without a local browser.
- **Fallback path:** Playwright headless Chromium + BeautifulSoup4 for Jina-blocked, empty, or error responses.
- **LLM model:** `anthropic/claude-opus-4-8` through OpenRouter.

### Inputs

| Field | Type | Description |
| --- | --- | --- |
| `research_results` | `list[dict]` | Candidate URLs from the Research Agent. |
| `SCRAPER_MAX_PAGES` | `int` | Maximum number of pages to process per query. |
| `JINA_TIMEOUT_SECONDS` | `int` | Timeout for Jina Reader calls. |
| `PLAYWRIGHT_TIMEOUT_MS` | `int` | Timeout for fallback browser scraping. |

### Outputs

`page_summaries`: list of dictionaries.

```json
[
  {
    "url": "https://example.com/article",
    "summary": "Concise summary of the page.",
    "key_points": ["Important point 1", "Important point 2"],
    "reader_method": "jina"
  }
]
```

### Chunking Strategy

- Long pages over approximately 10,000 tokens are split into chunks.
- Chunk size: about 2,000 tokens.
- Overlap: about 200 tokens.
- Each chunk is summarized independently.
- Chunk summaries are merged into a page-level summary before final report generation.

### Stopping Conditions

- All URLs processed up to `SCRAPER_MAX_PAGES`.
- Remaining URLs are duplicates or invalid.
- Repeated Jina and Playwright failures for a URL.
- Cache hit returns an existing page summary.

## Agent 4: Report Writer Agent

- **Role:** Takes all page summaries and generates a final structured Markdown report.
- **LangGraph node name:** `report_writer_node`

### Inputs

| Field | Type | Description |
| --- | --- | --- |
| `topic` | `str` | Original research topic. |
| `page_summaries` | `list[dict]` | Summaries and key points from the Reader + Summarizer Agent. |
| `REPORT_MAX_TOKENS` | `int` | Maximum final report generation budget. |

### Outputs

`final_report`: structured Markdown string.

```markdown
# {Title}

## Executive Summary

## Key Findings

## Sources

## Conclusion
```

### Decision Logic

- If no page summaries exist, return an error report explaining that no sources were processed.
- If summaries are sparse, write a concise report and clearly mark evidence limitations.
- If summaries are sufficient, synthesize cross-source findings with citations.
- Always include source URLs in the `Sources` section.

### Stopping Conditions

- Final report generated.
- Report generation fails after retry budget.
- Input summaries are insufficient and no safe report can be produced.

## LangGraph State Schema

```python
from typing import Annotated, Literal, TypedDict
from langgraph.graph import add_messages

class ResearchResult(TypedDict):
    url: str
    title: str
    snippet: str

class PageSummary(TypedDict):
    url: str
    summary: str
    key_points: list[str]
    reader_method: Literal["jina", "playwright", "skipped"]
    error: str | None

class ResearchState(TypedDict, total=False):
    topic: str
    research_results: Annotated[list[ResearchResult], "append"]
    page_summaries: Annotated[list[PageSummary], "append"]
    final_report: str
    errors: Annotated[list[str], "append"]
    cache_hits: int
    cache_misses: int
    routing_reason: str
    messages: Annotated[list, add_messages]
```

## Agent Communication

Agents communicate only through shared state. The Orchestrator writes routing intent, the Research Agent appends `research_results`, the Reader + Summarizer Agent appends `page_summaries`, and the Report Writer Agent replaces `final_report`.

Rules:

- No direct agent-to-agent method calls.
- No shared mutable objects such as Redis clients, HTTP clients, or Playwright browser instances in state.
- Use reducers for list fields so concurrent or repeated node updates do not silently overwrite prior results.
- Write explicit errors to `errors` so conditional edges can terminate gracefully.
- Keep routing decisions observable through `routing_reason`.
