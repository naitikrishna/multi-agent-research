# Architecture

## System Overview

Multi-Agent Research Assistant is a LangGraph-based research pipeline that turns a natural-language topic into a sourced Markdown report. Streamlit collects the user's topic, LangGraph coordinates specialized agents, Jina Reader extracts clean page content, Playwright + BeautifulSoup4 provides a fallback scraper, Redis caches reusable extraction and summarization work, and Claude Opus 4.8 through OpenRouter performs summarization and final report synthesis.

The architecture intentionally separates search, extraction, summarization, and writing into independent nodes. This keeps the workflow testable, observable, and extensible without coupling agents directly to each other.

## High-Level Architecture Diagram

```text
User Input (Streamlit)
        │
        ▼
┌─────────────────────┐
│   Orchestrator      │  ← LangGraph StateGraph
│   Agent             │
└────────┬────────────┘
         │ dispatches to
  ┌──────┼──────────────┐
  ▼      ▼              ▼
[Web   [Scraper    [Summarizer
Search  Tool]       Tool]
Tool]
  │      │              │
  └──────┴──────────────┘
                 │
                 ▼
        [Report Writer Agent]
                 │
                 ▼
        Structured Report Output
```

## Component Responsibility Table

| Component | Responsibility | Technology |
| --- | --- | --- |
| Streamlit UI | Captures research topic, displays progress, renders final Markdown report | Streamlit 1.58.0 |
| Orchestrator Agent | Entry point for workflow, validates input, routes between research, reader/summarizer, and report writer | LangGraph 1.2.5 `StateGraph` |
| Research Agent | Finds relevant public URLs for the query | `duckduckgo-search` 8.1.1 |
| Reader + Summarizer Agent | Fetches page content, falls back to browser scraping, chunks long pages, summarizes content | Jina Reader API, Playwright 1.60.0, BeautifulSoup4 4.15.0, OpenRouter |
| Report Writer Agent | Synthesizes all summaries into a structured research report | Claude Opus 4.8 via OpenRouter |
| Cache Layer | Stores Jina responses, page summaries, and repeated query artifacts | Redis 8.0.0 |
| Configuration | Provides API keys, timeouts, rate-limit controls, model names, and Redis settings | `.env`, `python-dotenv` 1.2.2 |
| Observability Hooks | Logs routing decisions, cache hits, scraper failures, and model errors | Loguru 0.7.3, optional LangSmith |

## Data Flow

1. **User submits topic** in Streamlit as a plain-text research query.
2. **Streamlit invokes LangGraph** with an initial state containing `topic`, user metadata, and runtime configuration.
3. **Orchestrator Agent runs** in `orchestrator_node`, validates the topic, and writes routing intent to shared state.
4. **Research Agent runs** in `research_node`, searches DuckDuckGo, and stores up to `DDG_MAX_RESULTS` URLs as `{url, title, snippet}`.
5. **Conditional routing checks search results.** If no results are found, the graph ends with an error message. If results exist, the graph continues.
6. **Reader + Summarizer Agent runs** in `reader_summarizer_node` for each selected URL.
7. **Jina Reader is attempted first.** A successful HTTP 200 with non-empty Markdown is cached in Redis and summarized.
8. **Playwright fallback runs** when Jina times out, returns an error, or produces empty content.
9. **Long pages are chunked** into approximately 2,000-token chunks with 200-token overlap, summarized per chunk, and merged.
10. **Summaries are stored** in shared state as `{url, summary, key_points[], reader_method}`.
11. **Report Writer Agent runs** in `report_writer_node`, synthesizes all summaries into a Markdown report with title, executive summary, key findings, sources, and conclusion.
12. **Streamlit displays the report** and may cache the final report by normalized topic and source set.

## State Management

LangGraph manages shared state through a typed `TypedDict` schema. Every node receives the current graph state and returns only the fields it updates. This prevents agents from directly calling each other and makes each step auditable.

Recommended state fields:

```python
from typing import Annotated, TypedDict, Literal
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
    research_results: list[ResearchResult]
    page_summaries: list[PageSummary]
    final_report: str
    errors: list[str]
    cache_hits: int
    cache_misses: int
    routing_reason: str
    messages: Annotated[list, add_messages]
```

State management principles:

- Use reducers for append-only fields such as `research_results`, `page_summaries`, and `errors`.
- Store serializable data only: URLs, strings, counters, booleans, and dictionaries.
- Do not store HTTP clients, Playwright browser objects, Redis clients, or callbacks in state.
- Use `routing_reason` to make conditional edges explainable during debugging.
- Keep `final_report` as a replaceable value so the latest writer output wins.
- Use checkpointing for resumable long-running research sessions and future human-in-the-loop review.
