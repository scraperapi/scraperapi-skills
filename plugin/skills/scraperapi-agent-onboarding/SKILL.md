---
name: scraperapi-agent-onboarding
description: >
  Entry point for agents and developers new to ScraperAPI. Read first when integrating ScraperAPI
  into an agent or app, setting up the MCP server for Claude Code or other LLM tools, choosing the
  right ScraperAPI product, or getting an API key. Trigger on: "how do I use ScraperAPI", "set up
  ScraperAPI", "connect ScraperAPI to Claude", "which ScraperAPI product should I use", "get web
  data for my agent", "fetch web pages from my project", "ScraperAPI getting started". After
  reading, route to the narrower skill that owns the chosen path. If the user already named a
  language or SDK, n8n, Zapier, or the sapi CLI, use that skill directly instead.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "🌐"
    homepage: https://www.scraperapi.com
---

# ScraperAPI — Agent Onboarding

ScraperAPI gives agents and apps access to public web data: any public URL returned as HTML, text
or markdown (JavaScript rendering and retries are handled for you), structured JSON from supported
sources (Google, Amazon, Walmart, eBay, Home Depot, Redfin, and AI answer results in beta), and a
crawler for many pages of one site.

This skill is the entry point. Read it once, pick a path, then hand off to the narrower skill that
owns that path.

## Getting an API key

All paths require a ScraperAPI key. If you don't have one:

1. Sign up at https://www.scraperapi.com/ — free trial includes 5,000 credits
2. Copy your key from https://dashboard.scraperapi.com/
3. Use it in place of `YOUR_API_KEY` in the examples below. Never commit a real key to source control.

Verify the key before doing real work. The account check costs no credits:

```bash
curl "https://api.scraperapi.com/account?api_key=YOUR_API_KEY"
```

- `200` with JSON: the key is valid. Tell the user their `planName` and `creditsLeft`.
- `200` with a `message` starting "You have exhausted the API Credits": the key is valid but the
  account has no credits, and requests will return `403`. Stop and tell the user to upgrade or
  enable overages at https://dashboard.scraperapi.com/billing. (A `message` starting "You are
  approaching your credit limit" is only a warning: continue, and tell the user.)
- `401`: the key is wrong or missing. Do not retry with the same key or guess at others, because
  unrecognised keys get temporarily blocked. Ask the user for the key.

Before a request that costs more than 1 credit (JavaScript rendering, premium geolocations, search
or e-commerce sources), check what it will cost. This is also free and does not fetch the target.
Pass the same parameters the real request will use, because they change the price, and URL-encode
the target:

```bash
curl "https://api.scraperapi.com/account/urlcost?api_key=YOUR_API_KEY&url=https%3A%2F%2Fhttpbin.org%2Fhtml&render=true"
# {"credits":10}
```

It returns a price only, so compare `credits` with `creditsLeft` yourself. Then run one low-credit
test request before building further.

---

## Choose your path

| Situation | Path |
|-----------|------|
| LLM agent needs web data **during this session** | **Path A** — MCP Server |
| **Adding ScraperAPI to app code** | **Path B** — SDK / REST integration |
| Quick request, or environment without Node/Python | **Path C** — REST API directly |
| Need an API key first | **Path D** — Auth only (above) |

If your task spans paths, do them in order: get key → MCP or SDK → test one real request before
building.

---

## Path A — MCP Server (LLM tool layer)

Use this when the consumer is an LLM agent (Claude Code, custom agent loop) that should call
ScraperAPI as tools. The MCP server exposes 35 tools over a single connection: `scrape` to fetch
any URL, structured data from Google, Amazon, Walmart, eBay, Home Depot and Redfin, AI answer
results (beta), the crawler, and the AI Parser.

### Remote server (recommended)

No installation required. All 35 tools available.

If you installed the ScraperAPI plugin, this server is already configured — the plugin asks for
your API key when you enable it. Otherwise, add it to your Claude Code project settings or MCP
client config:

```json
{
  "mcpServers": {
    "ScraperAPI": {
      "type": "http",
      "url": "https://mcp.scraperapi.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_SCRAPERAPI_API_KEY>"
      }
    }
  }
}
```

### Local server (self-hosted)

If you prefer a local server or the remote endpoint is unavailable. Requires Python 3.11+.

```bash
pip install scraperapi-mcp-server
```

```json
{
  "mcpServers": {
    "ScraperAPI": {
      "command": "python",
      "args": ["-m", "scraperapi_mcp_server"],
      "env": { "API_KEY": "<YOUR_SCRAPERAPI_API_KEY>" }
    }
  }
}
```

The local server (version 1.2.0 or later) exposes the same 35 tools as the remote one; only the
transport and the key setting differ.

### After MCP setup

Hand off to the **`scraperapi-mcp`** skill. It owns tool selection, parameters, credit cost
guidance, and error handling for all 35 MCP tools. Also check the
[MCP setup reference](../scraperapi-mcp/references/setup.md) for variant detection and
troubleshooting.

---

## Path B — SDK / REST integration (app code)

Use this when you're building an application, script, or workflow that calls ScraperAPI from code.

### Smoke test first

Verify the key with the free account check above first. Then run one real request before writing
integration logic: the account check does not fetch a page, so this is what shows a fetch works
end to end, before problems hide inside your app's error paths. It costs 1 credit:

```python
import requests

r = requests.get(
    "https://api.scraperapi.com/",
    params={"api_key": "YOUR_API_KEY", "url": "https://httpbin.org/html"},
    timeout=70,
)
print(r.status_code, r.text[:200])
```

A `200` with HTML in the body confirms you're wired up.

### Pick the right API

| Job in the app | API | Key docs |
|----------------|-----|----------|
| Fetch any public URL as HTML, text or markdown | Standard API | [docs](https://docs.scraperapi.com/synchronous-apis/using-the-api-endpoint) |
| Read pages built with JavaScript (React, Vue, SPAs) | Standard API + `render=true` | [docs](https://docs.scraperapi.com/javascript-rendering/overview) |
| Structured JSON: Google, Amazon, Walmart, eBay, Home Depot, Redfin, AI answer results (beta) | Structured Data API | [docs](https://docs.scraperapi.com/structured-data-endpoints/overview) |
| Many URLs at once (100+) | Async Jobs API (`scraperapi-async` skill) | [docs](https://docs.scraperapi.com/asynchronous-api/overview) |
| Every page of a site, following links | Crawler (`scraperapi-crawler` skill) | [docs](https://docs.scraperapi.com/scraperapi-crawler-v2.0/introduction) |
| Data on a schedule, delivered to a webhook or storage | DataPipeline (`scraperapi-datapipeline` skill) | [docs](https://docs.scraperapi.com/data-pipeline/what-is-datapipeline) |

### Python

```bash
pip install scraperapi-sdk
```

```python
from scraperapi_sdk import ScraperAPIClient

client = ScraperAPIClient("YOUR_API_KEY")
result = client.get("https://example.com", render=True, country_code="us")
print(result)
```

### Node.js

```bash
npm install scraperapi-sdk
```

```js
const scraperapi = require('scraperapi-sdk')('YOUR_API_KEY');
const result = await scraperapi.get('https://example.com', { render: true, country_code: 'us' });
console.log(result);
```

For anything beyond these snippets, hand off to the language's SDK skill:
`scraperapi-python-sdk`, `scraperapi-nodejs-sdk`, `scraperapi-java-sdk`, `scraperapi-php-sdk`, or
`scraperapi-ruby-sdk`. To have a complete extraction script written for a specific site, use
`scraperapi-scraper-builder`.

---

## Path C — REST API (no SDK required)

Use this when the environment can't run `pip` or `npm`, or when you only need a few requests.

**Base URL:** `https://api.scraperapi.com/`
**Auth:** `api_key` query parameter (or `apiKey` in the JSON body for async)

```bash
# Fetch a page
curl "https://api.scraperapi.com/?api_key=YOUR_API_KEY&url=https://example.com"

# A page built with JavaScript
curl "https://api.scraperapi.com/?api_key=YOUR_API_KEY&url=https://example.com&render=true"

# Structured data — Google search results
curl "https://api.scraperapi.com/structured/google/search?api_key=YOUR_API_KEY&query=espresso+machine"

# Structured data — Amazon product
curl "https://api.scraperapi.com/structured/amazon/product?api_key=YOUR_API_KEY&asin=B09V3KXJPB"

# Submit an async job
curl -X POST "https://async.scraperapi.com/jobs" \
  -H "Content-Type: application/json" \
  -d "{\"apiKey\": \"YOUR_API_KEY\", \"url\": \"https://example.com\"}"

# Poll async job status (the statusUrl returned by the submit call)
curl "https://async.scraperapi.com/jobs/<jobId>"
```

Choose parameters on the first request, for the content you need:

| Parameter | Use it for |
|-----------|------------|
| `render=true` | A page that builds its content with JavaScript |
| `country_code` | The page as it appears in a specific country |
| `device_type` | The mobile or desktop version of a page |
| `premium=true` | A page requested from one of the premium geolocations |

For every parameter, see the
[supported parameters](https://docs.scraperapi.com/control-and-optimization/supported-parameters).

### Common status codes

On an error, report the status and a plain reason to the user, then stop. Retrying the same
request unchanged is fine for `429` and `500`: at most 3 times, with backoff. Do not change
parameters after a failure to get a different result.

| Code | Meaning | Action |
|------|---------|--------|
| `200` | Success | Return / parse the body |
| `400` | Malformed request, such as a target URL that is not URL-encoded or an invalid parameter | Fix the request; do not retry it unchanged |
| `401` | Invalid or missing API key | Do not retry with the same key; ask the user for it |
| `403` | The account can't make this request. Usually credits are used up for this billing cycle; also when the cost is above `max_cost` or the plan doesn't include a parameter | Do not retry. Tell the user the message in the response body. For credits: upgrade or enable overages at https://dashboard.scraperapi.com/billing |
| `404` | The target page does not exist (charged) | Do not retry; check the URL |
| `429` | Too many concurrent requests for the plan | Retry the same request with backoff and fewer parallel calls; use async for batch work |
| `500` | ScraperAPI retried for up to 70 seconds and could not return the page (not charged) | Retry the same request with backoff, up to 3 times. If it still fails, tell the user the site could not be fetched and stop |

Set the client timeout to 70 seconds so the request isn't cut off while ScraperAPI is still
retrying.

---

## After onboarding — where to go next

Route to the narrowest skill or reference that fits the task:

| User says… | Go to |
|------------|-------|
| "read this URL" / "search Google for…" / "get Amazon, Walmart, eBay, Home Depot or Redfin data", in this session | `scraperapi-mcp` (picks the tool and parameters) |
| "a request failed" / "what does this status code mean" | `scraperapi-mcp` error section |
| "crawl a website" / "every page on this site" | `scraperapi-crawler` in app code; `scraperapi-mcp` → `crawler_job_start` in this session |
| "fetch 100+ URLs" / "batch job" / "webhook delivery" | `scraperapi-async` |
| "fetch this data on a schedule" / "managed recurring project" | `scraperapi-datapipeline` |
| "write a script that extracts [data] from [site]" | `scraperapi-scraper-builder` |
| Python, Node.js, Java, PHP or Ruby code that calls ScraperAPI | `scraperapi-python-sdk`, `scraperapi-nodejs-sdk`, `scraperapi-java-sdk`, `scraperapi-php-sdk`, `scraperapi-ruby-sdk` |
| "from the terminal" / shell scripts / cron / CI | `scraperapi-cli` |
| "build an n8n workflow" | `scraperapi-n8n` |
| "build a Zap" | `scraperapi-zapier` |
| "audit the SEO of my site" | `scraperapi-seo-audit` |
| "what does Google show for [keyword]" | `scraperapi-serp-intelligence` |
| "research the [X] market" | `scraperapi-market-research` |
| "research this company" / "build a company profile" | `scraperapi-lead-enrichment` |
| "track the price of [product]" | `scraperapi-price-monitoring` |
| "run the research agent script" | `scraperapi-research-agent` |

When in doubt, prefer structured data endpoints over parsing raw HTML for supported sources: they
return JSON, so there is no parsing logic to write or maintain.
