# Flow

## Step-by-Step User Flow

1. User types a research topic in the Streamlit text input.
2. Streamlit creates an initial LangGraph state with `topic`, runtime configuration, and empty result lists.
3. LangGraph starts at `orchestrator_node`.
4. The Orchestrator Agent validates the topic and writes `routing_reason`.
5. The graph routes to `research_node`.
6. The Research Agent searches DuckDuckGo and stores up to `DDG_MAX_RESULTS` URLs.
7. If no results are found, the graph ends with a clear error message.
8. If results exist, the graph routes to `reader_summarizer_node`.
9. The Reader + Summarizer Agent processes URLs one at a time or in bounded parallel batches.
10. For each URL, the agent first tries Jina Reader.
11. If Jina succeeds, the Markdown is cached and summarized.
12. If Jina fails, Playwright + BeautifulSoup4 fallback scraping runs.
13. If fallback succeeds, the cleaned text is summarized.
14. If both extraction paths fail, the URL is logged and skipped.
15. After all selected URLs are processed, the graph routes to `report_writer_node`.
16. The Report Writer Agent generates a structured Markdown report.
17. Streamlit displays the final report and source list.
18. Optional final-report caching can store the output by normalized topic and source set.

## LangGraph State Machine Diagram

```text
START
  │
  ▼
[orchestrator_node]
  │
  ▼
[research_node] ──── (no results found) ──→ END with error
  │
  ▼
[reader_summarizer_node] ←─── (loop per URL)
  │
  ▼
[report_writer_node]
  │
  ▼
END → Return report to Streamlit
```

## Conditional Edge Logic

| Current Node | Condition | Next Node |
| --- | --- | --- |
| `orchestrator_node` | `topic` is empty or invalid | `END` with validation error |
| `orchestrator_node` | `topic` is valid | `research_node` |
| `research_node` | `research_results` is empty | `END` with no-results error |
| `research_node` | At least one URL found | `reader_summarizer_node` |
| `reader_summarizer_node` | More unprocessed URLs remain within `SCRAPER_MAX_PAGES` | `reader_summarizer_node` |
| `reader_summarizer_node` | All URLs processed | `report_writer_node` |
| `reader_summarizer_node` | All URLs failed | `END` with extraction failure |
| `report_writer_node` | Report generated successfully | `END` with `final_report` |
| `report_writer_node` | No usable summaries | `END` with source-insufficient error |

## Example Run Walkthrough

Topic: **"Latest advancements in quantum computing 2026"**

### Step 1: Streamlit

The user enters the topic. Streamlit sends this initial state to LangGraph:

```json
{
  "topic": "Latest advancements in quantum computing 2026",
  "research_results": [],
  "page_summaries": [],
  "final_report": "",
  "errors": []
}
```

### Step 2: Orchestrator Agent

`orchestrator_node` validates the topic and sets:

```json
{
  "routing_reason": "Valid research topic; route to web search."
}
```

### Step 3: Research Agent

`research_node` searches DuckDuckGo for the topic and collects URLs such as:

```json
[
  {
    "url": "https://example.com/quantum-computing-2026",
    "title": "Quantum computing advances in 2026",
    "snippet": "Overview of recent quantum processor and error-correction milestones."
  }
]
```

### Step 4: Reader + Summarizer Agent

`reader_summarizer_node` processes each URL:

1. Try `https://r.jina.ai/https://example.com/quantum-computing-2026`.
2. If Jina returns clean Markdown, cache it in Redis.
3. Summarize the Markdown with Claude Opus 4.8 through OpenRouter.
4. Store:

```json
{
  "url": "https://example.com/quantum-computing-2026",
  "summary": "The article covers advances in logical qubits, error correction, and quantum networking.",
  "key_points": [
    "Improved logical qubit error rates",
    "Progress in fault-tolerant architectures",
    "Expanded quantum networking experiments"
  ],
  "reader_method": "jina"
}
```

### Step 5: Report Writer Agent

`report_writer_node` synthesizes all page summaries into:

```markdown
# Latest Advancements in Quantum Computing 2026

## Executive Summary

Recent 2026 developments show continued progress in error-corrected logical qubits, scalable quantum processor designs, and quantum networking experiments.

## Key Findings

- Fault-tolerant architectures are improving through better logical qubit performance.
- Research teams are focusing on practical error correction rather than raw qubit count alone.
- Quantum networking demonstrations are expanding the path toward distributed quantum systems.

## Sources

- https://example.com/quantum-computing-2026

## Conclusion

Quantum computing in 2026 is moving from experimental scale toward more reliable, error-corrected systems.
```

### Step 6: Streamlit Display

Streamlit renders the Markdown report and displays the source list for user review.
