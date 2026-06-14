# Setup

## Prerequisites

- Python 3.11+
- Redis local installation or Docker
- Node.js required by Playwright Chromium installation
- Git
- OpenRouter API key
- Optional Jina API key for higher Reader API rate limits

## Installation Steps

```bash
git clone <repository-url>
cd multi-agent-research-assistant
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
cp .env.example .env
# Fill in your API keys in .env
streamlit run app.py
```

## Redis Setup

### Option 1: Local Redis

Install Redis using your operating system package manager, then start the service.

```bash
redis-server
redis-cli ping
```

Expected output:

```text
PONG
```

### Option 2: Docker Redis

```bash
docker run --name research-assistant-redis -p 6379:6379 -d redis:latest
```

Verify:

```bash
docker ps
redis-cli ping
```

## API Keys Setup

| Variable | Where to Get It | Notes |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | openrouter.ai/keys | Create a free account and add credits before running Claude Opus 4.8. |
| `OPENROUTER_BASE_URL` | OpenRouter docs | Use `https://openrouter.ai/api/v1` for OpenAI-compatible calls. |
| `OPENROUTER_MODEL` | OpenRouter model page | Use `anthropic/claude-opus-4-8` for Claude Opus 4.8. |
| `JINA_API_KEY` | jina.ai | Optional. The free tier works without a key but is more rate-limited. |
| `duckduckgo-search` | No API key | Install the package and use `DDGS().text(query, max_results=N)`. |

## Verify Installation

Run a lightweight import check after installing dependencies:

```bash
python - <<'PY'
import streamlit
import langgraph
import langchain
import langchain_openai
import playwright
import bs4
import httpx
import redis
import pydantic
import dotenv
import loguru
print("imports ok")
PY
```

Expected output:

```text
imports ok
```

Then verify Redis:

```bash
redis-cli ping
```

Expected output:

```text
PONG
```

## Common Errors & Fixes

| Error | Cause | Fix |
| --- | --- | --- |
| `OPENROUTER_API_KEY is missing` | `.env` was not created or key was not filled in | Copy `.env.example` to `.env` and add your OpenRouter key. |
| `ModuleNotFoundError: No module named 'playwright'` | Python dependencies were not installed in the active virtual environment | Activate the virtual environment and run `pip install -r requirements.txt`. |
| `Executable doesn't exist at ... chromium` | Playwright Python package is installed but Chromium browser binaries are missing | Run `playwright install chromium`. |
| `Redis connection refused` | Redis server is not running or Docker container is stopped | Start Redis locally or run the Docker one-liner in this guide. |
| `duckduckgo-search` returns empty results | Temporary DuckDuckGo rate limiting or network issue | Sleep and retry, reduce query complexity, or lower `DDG_MAX_RESULTS`. |
| `JinaReaderError` followed by Playwright failure | Page blocks automated access, requires login, or is paywalled | Log and skip the URL; do not bypass authentication or paywalls. |
| `OpenRouter 401 Unauthorized` | Invalid or expired API key | Regenerate the key at openrouter.ai/keys and update `.env`. |
| `pydantic_core._pydantic_core.ValidationError` | Tool input schema mismatch | Check tool schemas in `docs/TOOLS.md` and validate inputs before invoking tools. |
