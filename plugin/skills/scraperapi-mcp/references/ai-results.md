# AI Answer Tools (Beta) — Detailed Guide

Four MCP tools that send a prompt to an AI search product and return its answer as structured JSON, with the sources it cites. Use them to see what each product answers for a prompt, for example to check how a brand or a page appears in AI answers.

These tools are in **beta**: success rate and response time can vary. A call can take a few minutes. Retrying a failed call unchanged is fine, at most 3 times with backoff; if it still fails, report the status and stop.

| Tool | Product | Credits |
|------|---------|---------|
| `chatgpt_search` | ChatGPT (chatgpt.com) | 25 (75 with `sources: true`) |
| `perplexity_search` | Perplexity (perplexity.ai) | 25 |
| `google_gemini` | Gemini (gemini.google.com) | 25 |
| `google_ai_mode` | Google AI Mode in Search | 25 |

Parameter names below are the remote (hosted) server's camelCase names. The local server uses snake_case (`country_code`, `include_html`).

## Tool: `chatgpt_search`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | The prompt to send to ChatGPT |
| `sources` | boolean | No | Require cited sources for a successful response. Costs 75 credits instead of 25. Default: false |

Without `sources`, cited sources are returned when available but are not guaranteed. Set `sources: true` on the first call when the user needs the citations.

## Tool: `perplexity_search`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | The prompt to send to Perplexity |

## Tool: `google_gemini`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | The prompt to send to Gemini |
| `includeHtml` | boolean | No | Include raw HTML in the response |

## Tool: `google_ai_mode`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | One of `query` / `url` | The question to ask Google AI Mode |
| `url` | string | One of `query` / `url` | A Google AI Mode URL (a Google search URL that contains `udm=50`), used as-is instead of `query` |
| `tld` | string | No | Google TLD (e.g. `"com"`, `"co.uk"`) |
| `countryCode` | string | No | Two-letter country code: the answer as it appears in that country |
| `uule` | string | No | Google encoded location |
| `hl` | string | No | Interface language code |
| `gl` | string | No | Country for results |
| `includeHtml` | boolean | No | Include raw HTML in the response |

## Choosing a Tool

- For classic organic results, use `google_search`, not `google_ai_mode`.
- `google_ai_mode` is the AI answer inside Google Search; `google_gemini` is the Gemini chat app. They can answer differently.
- To compare products, send the same prompt to each tool and keep each answer with its sources. Four tools is 100 credits per prompt.

Docs: https://docs.scraperapi.com/structured-data-endpoints/ai-results
