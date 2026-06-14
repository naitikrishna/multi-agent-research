# 🕵️ Multi-Agent Research Assistant

Autonomous research reports powered by LangGraph, OpenRouter, DuckDuckGo Search, Jina Reader, Playwright fallback scraping, Streamlit, and Redis caching.

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue)](https://www.python.org/)
[![LangGraph 1.2.5](https://img.shields.io/badge/LangGraph-1.2.5-green)](https://www.langchain.com/langgraph)
[![OpenRouter](https://img.shields.io/badge/OpenRouter-API-orange)](https://openrouter.ai/)
[![Streamlit 1.58.0](https://img.shields.io/badge/Streamlit-1.58.0-red)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Features

- Multi-agent orchestration with LangGraph `StateGraph` and explicit routing.
- Free web search using `duckduckgo-search` with no API key or signup.
- Clean content extraction with Jina Reader API for JS-heavy and article-style pages.
- Playwright + BeautifulSoup4 fallback scraper for pages Jina cannot read.
- Claude Opus 4.8 summarization and report generation through OpenRouter.
- Redis-backed caching for reader responses and reusable page summaries.
- Streamlit UI for topic input, progress feedback, and structured report display.
- Production-minded error handling, rate limits, chunking, and source attribution.

## Architecture Overview

The user submits a research topic in Streamlit. The LangGraph orchestrator agent routes the request to a research agent, reader/summarizer agent, and report writer agent using shared typed state. The system searches the web, extracts and summarizes relevant pages, caches reusable content in Redis, then returns a structured Markdown research report.

## Quick Start

1. **Clone**
   ```bash
   git clone <repository-url>
   cd multi-agent-research-assistant
   ```

2. **Install**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   playwright install chromium
   cp .env.example .env
   ```

3. **Run**
   ```bash
   streamlit run app.py
   ```

## Project Structure

```text
multi-agent-research-assistant/
├── README.md                 # Project overview, quick start, architecture summary, and documentation links
├── LICENSE                   # MIT license for the project
├── requirements.txt          # Python runtime and development dependencies
├── .env.example              # Template for OpenRouter, Jina, Playwright, Redis, and app configuration
├── .gitignore                # Local environment, virtualenv, cache, and generated artifact exclusions
└── docs/                     # Production architecture, setup, agent, tool, scraper, flow, roadmap, and contribution guides
    ├── ARCHITECTURE.md       # System architecture, component responsibilities, data flow, and state management
    ├── TECH_STACK.md         # Dependency versions, framework decisions, gateway decisions, and Python version rationale
    ├── SETUP.md              # Prerequisites, installation, Redis setup, API keys, verification, and troubleshooting
    ├── AGENTS.md             # LangGraph agent roles, node names, state schema, inputs, outputs, and communication rules
    ├── TOOLS.md              # LangChain-compatible tool schemas for search, reader, scraper, summarizer, and report generation
    ├── SCRAPER.md            # Jina Reader and Playwright fallback content extraction strategy
    ├── FLOW.md               # User flow, LangGraph state machine, conditional routing, and example walkthrough
    ├── ROADMAP.md            # MVP, enhanced features, production readiness, and stretch goals
    └── CONTRIBUTING.md       # Code style, branch naming, commits, PR checklist, tests, and local dev tips
```

## Tech Stack

| Library / Service | Role |
| --- | --- |
| Python 3.11+ | Runtime target for async I/O, type hints, and modern standard-library features |
| LangGraph 1.2.5 | State-machine orchestration for multi-agent workflows |
| LangChain 1.3.9 | Tool abstractions, prompts, model wrappers, and agent utilities |
| LangChain OpenAI 1.3.2 | OpenAI-compatible model integration for OpenRouter |
| OpenRouter | Unified LLM gateway for Claude Opus 4.8 and future model fallbacks |
| `duckduckgo-search` 8.1.1 | Free web search with no API key |
| Jina Reader API | Primary URL-to-Markdown content extraction |
| Playwright 1.60.0 | Headless Chromium fallback for JS-rendered or Jina-blocked pages |
| BeautifulSoup4 4.15.0 | HTML cleanup and text extraction in fallback scraper |
| Streamlit 1.58.0 | Interactive frontend for input and report rendering |
| Redis 8.0.0 | Cache for reader responses, summaries, and repeated query artifacts |
| Pydantic 2.13.4 | Typed request, state, and response schemas |
| HTTPX 0.28.1 | Async HTTP client for Jina Reader and OpenRouter calls |
| Loguru 0.7.3 | Structured, readable application logging |
| Ruff 0.15.17 | Fast linting and formatting checks |
| Black 26.5.1 | Code formatting |
| Pytest 9.0.3 | Test runner and mock-based integration tests |

## Screenshots

<!-- Add demo GIF here -->

## What This Project Demonstrates

- **Multi-agent design patterns:** LangGraph nodes, typed shared state, conditional routing, bounded loops, and clear separation between research, extraction, summarization, and report writing.
- **Production-grade web scraping:** Two-tier extraction with Jina Reader as the default and Playwright + BeautifulSoup4 as a resilient fallback.
- **LLM orchestration:** Claude Opus 4.8 via OpenRouter for chunked page summaries, evidence synthesis, and final report generation.
- **Streaming UI:** Streamlit interface for topic entry, status feedback, and Markdown report output suitable for portfolio demos.
- **Async Python:** HTTPX, Playwright, Redis, and LangGraph-friendly async boundaries for scalable I/O-heavy workflows.
- **Redis caching:** Reduces repeated API calls, improves demo responsiveness, and shows production cost-control thinking.
- **Reliability engineering:** Timeouts, retries, chunking, non-serializable state avoidance, rate limiting, and explicit error paths.
- **FAANG-ready architecture:** Clear component boundaries, observability hooks, testable tool schemas, and roadmap toward REST APIs, auth, rate limits, and deployment.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Tech Stack](docs/TECH_STACK.md)
- [Setup](docs/SETUP.md)
- [Agents](docs/AGENTS.md)
- [Tools](docs/TOOLS.md)
- [Scraper](docs/SCRAPER.md)
- [Flow](docs/FLOW.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributing](docs/CONTRIBUTING.md)

## License

MIT
