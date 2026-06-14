# Tech Stack

All versions below reflect June 2026 package and API data gathered before writing this scaffold.

## Full Dependency Table

| Library | Version (June 2026) | Purpose | Why Chosen |
| --- | ---: | --- | --- |
| Python | 3.11+ | Runtime target | Supports modern type hints, `asyncio`, structured error handling, and broad cloud/runtime support. |
| langgraph | 1.2.5 | Multi-agent orchestration | Provides typed state graphs, conditional edges, checkpointing, and production-friendly agent topology control. |
| langchain | 1.3.9 | Tooling, prompts, model wrappers, and agent utilities | Mature integration layer for LangGraph, tools, chat models, and structured output patterns. |
| langchain-openai | 1.3.2 | OpenAI-compatible model integration | Works cleanly with OpenRouter by swapping `base_url` while keeping the familiar ChatOpenAI API. |
| openai | 2.41.1 | Low-level OpenAI-compatible client | Useful fallback client for OpenRouter calls and tests that need direct HTTP-compatible SDK behavior. |
| duckduckgo-search | 8.1.1 | Free web search | No API key, no signup, and simple `DDGS().text(query, max_results=N)` usage. |
| playwright | 1.60.0 | Headless Chromium fallback scraper | Handles JavaScript-rendered pages when Jina Reader cannot fetch content. |
| beautifulsoup4 | 4.15.0 | HTML parsing and cleanup | Lightweight parser for extracting article text from fallback-scraped HTML. |
| streamlit | 1.58.0 | Frontend UI | Fast interactive interface for topic input, status updates, and Markdown report rendering. |
| httpx | 0.28.1 | Async HTTP client | Supports sync and async calls, timeouts, retries, and easy mocking with `respx`. |
| redis | 8.0.0 | Cache client | Stores Jina responses and summaries to reduce repeated API calls and improve latency. |
| pydantic | 2.13.4 | Request, tool, and state schemas | Runtime validation, typed schemas, and structured output contracts. |
| python-dotenv | 1.2.2 | Environment variable loading | Simple `.env.example` to `.env` local configuration workflow. |
| loguru | 0.7.3 | Logging | Clean structured logs for routing, cache, scraper, and LLM events. |
| pytest | 9.0.3 | Test runner | Mature Python testing framework with strong mocking support. |
| black | 26.5.1 | Code formatter | Deterministic formatting with an 88-character default line length. |
| ruff | 0.15.17 | Linter and formatter checks | Fast linting, import sorting, and compatibility with Black formatting. |

## Framework Decision: LangGraph vs CrewAI

| Feature | LangGraph | CrewAI | Winner |
| --- | --- | --- | --- |
| Workflow model | Explicit state graph with nodes, edges, and conditional routing | Role-based crew abstraction with task delegation | LangGraph for auditable production graphs |
| State management | Typed shared state, reducers, checkpointing, and resume support | Shared task artifacts and role memory | LangGraph for deterministic state control |
| Debuggability | Clear node-by-node execution trace and conditional edges | Easier high-level mental model, but less graph-level visibility | LangGraph |
| Failure handling | Native conditional routing, bounded loops, retry/error nodes | Possible, but less explicit in graph topology | LangGraph |
| Multi-agent topology | Supervisor, hierarchical, pipeline, and parallel `Send` patterns | Team/crew/task hierarchy | Tie, with LangGraph preferred for production traceability |

Decision: LangGraph is the better fit because this project is a deterministic research pipeline with explicit branching, caching, fallbacks, and observable agent handoffs.

## LLM Gateway Decision: OpenRouter vs Direct Anthropic API vs Direct OpenAI

| Criterion | OpenRouter | Direct Anthropic API | Direct OpenAI API |
| --- | --- | --- | --- |
| Model flexibility | Very high: Claude, OpenAI, Gemini, Mistral, and specialized models through one API | Claude models only | OpenAI models only |
| Unified billing | Single wallet and usage view | Separate Anthropic billing | Separate OpenAI billing |
| Fallback support | Strong provider routing and model substitution options | Limited to Anthropic infrastructure | Limited to OpenAI infrastructure |
| Cost | Competitive and transparent per-model pricing | Direct Anthropic pricing | Direct OpenAI pricing |
| SDK compatibility | OpenAI-compatible endpoint works with `ChatOpenAI` and `openai` SDK | Requires Anthropic SDK or custom HTTP | Native OpenAI SDK |
| Best use case | Portfolio project needing Claude Opus 4.8 plus future model flexibility | Claude-only production deployment | OpenAI-only production deployment |

Decision: OpenRouter wins because the project targets Claude Opus 4.8 through `anthropic/claude-opus-4-8` while preserving the ability to test alternate models later without rewriting the orchestration layer.

## Content Extraction Decision: Jina Reader vs Playwright+BS4 vs requests

| Approach | JS Support | Setup Complexity | Cost | Reliability | When to Use |
| --- | --- | --- | --- | --- | --- |
| Jina Reader API | Strong server-side rendering support | Low: prepend `https://r.jina.ai/` to the URL | Free tier available; API key improves limits | High for public pages | Default path for all URLs |
| Playwright + BeautifulSoup4 | Excellent local browser rendering | Medium: install Chromium and manage browser lifecycle | Free, but local compute cost | High for JS pages; can be blocked by bot detection | Fallback when Jina fails or page is heavily dynamic |
| `requests` | None beyond raw HTML | Low | Free | Low for modern sites | Only for simple static pages or health checks |

Decision: Jina Reader is the primary extractor because it removes browser overhead and returns clean Markdown. Playwright + BS4 is retained as a resilient fallback for pages Jina cannot access.

## Search Decision: duckduckgo-search vs Tavily vs SerpAPI

`duckduckgo-search` wins for this scaffold because the project is designed to run without a paid search API key. Tavily and SerpAPI offer stronger SLAs, commercial reliability, and richer metadata, but they require accounts, billing setup, and external dependency management. DuckDuckGo Search provides a zero-signup, free baseline for a portfolio project and keeps the MVP accessible.

## Python Version

Python 3.11+ is the target runtime because it offers stable async I/O, robust type hinting, modern standard-library tooling, and wide support across serverless, container, and local development environments. Python 3.11 also aligns well with the latest versions of LangGraph, Pydantic, Black, Ruff, and HTTPX used in this project.
