# Roadmap

## Phase 1 — Core MVP (Current)

- [ ] LangGraph orchestration setup
- [ ] `duckduckgo-search` integration (zero API key search)
- [ ] Jina Reader API integration (primary content extraction)
- [ ] Playwright + BS4 fallback scraper
- [ ] OpenRouter API integration (`anthropic/claude-opus-4-8`)
- [ ] Streamlit basic UI
- [ ] Redis caching for Jina responses
- [ ] Final report generation

## Phase 2 — Enhanced Features

- [ ] PDF report export
- [ ] Citation tracking with source URLs
- [ ] Multi-source fact comparison
- [ ] Streaming output in Streamlit (token-by-token)
- [ ] Query history saved to PostgreSQL
- [ ] Docker Compose setup

## Phase 3 — Production Ready

- [ ] FastAPI REST layer (expose as API)
- [ ] Auth (API key-based)
- [ ] Rate limiting + usage quotas
- [ ] Celery/BullMQ for background jobs
- [ ] Deployment: Railway or Render
- [ ] Observability: LangSmith tracing + Prometheus

## Stretch Goals

- Fine-tuned summarization model
- Browser extension version
- Multi-language reports
