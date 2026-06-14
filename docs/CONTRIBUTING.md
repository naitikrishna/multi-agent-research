# Contributing

## Code Style

- Formatter: Black 26.5.1
- Linter: Ruff 0.15.17
- Line length: 88 characters
- Imports: Ruff import sorting
- Types: Prefer explicit type hints for public functions, tools, and state schemas
- Comments: Avoid unnecessary comments; keep code self-documenting

## Branch Naming

Use lowercase, slash-separated branch names:

```text
feat/add-redis-cache
fix/jina-timeout-handling
docs/update-agent-schema
chore/pin-dependency-versions
```

Allowed prefixes:

- `feat/`
- `fix/`
- `docs/`
- `chore/`

## Commit Format

Use Conventional Commits:

```text
feat: add Playwright scraper
fix: handle Jina empty responses
docs: update setup instructions
chore: pin Redis client version
```

Keep commit subjects imperative and under 72 characters when possible.

## PR Checklist

- [ ] Tests added/updated
- [ ] Docs updated
- [ ] `.env.example` updated if new vars added
- [ ] `ruff check .` passes
- [ ] `black --check .` passes
- [ ] No secrets or API keys committed

## Running Tests

```bash
pytest tests/ -v
```

Recommended quality checks:

```bash
ruff check .
black --check .
```

## Local Dev Tips

### Mock OpenRouter API Calls

Use `pytest-mock` and `respx` for deterministic tests.

```python
import respx
from httpx import Response

@respx.mock
def test_report_generator_tool(mocker):
    respx.post("https://openrouter.ai/api/v1/chat/completions").mock(
        return_value=Response(
            200,
            json={
                "choices": [
                    {
                        "message": {
                            "role": "assistant",
                            "content": "# Mock Report\n\n## Executive Summary\n\nMock summary."
                        }
                    }
                ],
                "usage": {"prompt_tokens": 1, "completion_tokens": 1, "total_tokens": 2},
            },
        )
    )

    # Call the tool or graph node under test.
```

### Mock Jina Reader HTTP Calls

Use `respx` for `httpx`-based Jina Reader calls.

```python
import respx
from httpx import Response

@respx.mock
def test_jina_reader_tool():
    respx.get("https://r.jina.ai/https://example.com/article").mock(
        return_value=Response(200, text="# Example\n\nClean markdown content.")
    )

    # Call jina_reader_tool and assert the Markdown output.
```

### Mock Redis

Use `fakeredis` or a monkeypatched Redis client for unit tests that should not require a live Redis server.

### Mock DuckDuckGo Search

Patch `DDGS().text` or the wrapper around it so tests do not depend on live DuckDuckGo responses.

### Test Graph Routing Separately

Test conditional edge functions without invoking LLM calls. This keeps routing tests fast, deterministic, and independent of OpenRouter availability.
