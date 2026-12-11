---
name: scraperapi-scraper-builder
description: >
  Build a new, complete script that fetches public pages through ScraperAPI and extracts data from
  them. Use this skill whenever the user wants runnable code written from scratch for a site.
  Trigger on: "build me a script that extracts [data] from [website]", "write code that fetches
  product pages from [ecommerce site]", "I need [data] from [website]", "create a script that
  extracts [fields] from [URL]", "write a crawler script for [URL]". Samples the site, decides
  structured endpoint vs. raw HTML, JavaScript rendering, country view and sync vs. async batch,
  then generates a Python or Node.js script with bounded retries, error handling, pagination and
  credit estimates. Not for questions about the SDK in existing code (use the language's SDK
  skill, e.g. scraperapi-python-sdk), shell one-liners with the sapi tool (use scraperapi-cli), or
  no-code automations (use scraperapi-n8n or scraperapi-zapier).

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
      anyBins:
        - python
        - node
    emoji: "🛠️"
    homepage: https://docs.scraperapi.com/
---

# ScraperAPI Extraction Script Builder

Build complete extraction scripts that fetch public pages through ScraperAPI. Work through four phases: gather requirements, sample the target site, make architecture decisions, then generate a complete runnable script.

Scope: public pages only. Do not build scripts that log in, fetch pages behind a login, or collect personal contact details of individuals.

## Phase 1 — Gather Requirements

Before writing code, collect the following. Pull from the user's prompt; ask only what is missing.

| Info | Default if not specified |
|------|--------------------------|
| Target URL or website | Required — ask if missing |
| Data fields to extract | Ask if vague ("product info" → which fields exactly?) |
| Volume | Infer: single URL / paginated / bulk list of URLs |
| Language | Ask if not clear from context; Python is a reasonable default |
| Output format | stdout JSON |
| Country view needed? | Infer from site type; confirm for e-commerce pricing |

---

## Phase 2 — Sample the Site

**Before making any architecture decisions, fetch 1–2 sample pages from the target site using ScraperAPI** to see what the page actually returns. This replaces guesswork with evidence and costs 1–2 requests at the site's rate (1 credit on most sites, 5 on Amazon, 25 on Google; check any URL for free with `/account/urlcost`).

### What to fetch

Fetch at most two pages:
1. **A listing or category page** (the main target) — e.g., a product grid, search results, or article index
2. **A detail page** (only if the user needs data from individual items) — e.g., a single product or article

Use a **standard request** for the sample:

```
GET https://api.scraperapi.com/?api_key=YOUR_API_KEY&url=<target_url>
```

### What to observe

**1. Response status**

| Status | Meaning |
|--------|---------|
| 200 | Proceed to content analysis |
| 401 | Invalid API key. Stop and ask the user for the key |
| 403 | The account can't make this request, usually out of credits; it says nothing about the site. Stop and tell the user |
| 404 | The page does not exist. Check the URL with the user |
| 429 | Concurrency limit; note for the architecture phase |
| 500 | ScraperAPI retried for up to 70 seconds and could not return the page (not charged). Retry the same request up to 3 times with backoff. If it still fails, tell the user the site could not be fetched and stop; do not change parameters to get a different result |

**2. Content completeness** (for 200 responses)

Signals that the page builds its content with JavaScript, so `render=true` is needed:
- Empty app containers: `<div id="root"></div>`, `<div id="app"></div>`, `<div id="__next"></div>` with no children
- Framework markers in `<script>` tags: `_next`, `__nuxt__`, `react`, `vue`, `angular`
- Response is mostly `<script>` and `<div>` tags with little visible text
- Target data fields (from Phase 1) are absent from the HTML

If the target data is visibly present in the HTML → do not enable `render`.

**3. Pagination structure**

Look for the site's pagination scheme in `<a>` hrefs and link tags:
- `<a rel="next">` or `<link rel="next">` → follow-the-next-link pattern
- `?page=N`, `?p=N`, `/page/N/` in hrefs → page-number pagination
- `?start=N` or `?offset=N` → offset-based pagination
- No pagination links + `data-infinite-scroll` or "Load more" button → JavaScript-driven infinite scroll (requires `render=true`)

Note the exact URL pattern — this feeds directly into the pagination loop in Phase 4.

**4. Data structure** (when target fields are visible)

- Identify the repeating container element (e.g., `<li class="product-item">`, `<div class="listing-card">`)
- Note CSS selectors for each target field from Phase 1
- Check for embedded structured data: `<script type="application/ld+json">` (JSON-LD) or `data-*` attributes — these are often cleaner to parse than raw HTML

**5. JSON the page loads** (bonus)

Scan inline `<script>` blocks for `fetch(` or `axios.get(` calls to public JSON paths on the same site (e.g., `/api/products`, `/_next/data/`). If the page loads its data that way, fetching that JSON URL is usually simpler and more stable than parsing HTML.

### Site Profile — output of this phase

Summarize findings as a table before proceeding. Every row maps to a specific decision in Phase 3.

```
| Signal                  | Observed                              |
|-------------------------|---------------------------------------|
| HTTP status (standard)  | 200 / 404 / 500 / ...                 |
| JS rendering needed     | Yes / No / Uncertain                  |
| Pagination pattern      | ?page=N / rel=next / load-more / ...  |
| Target data visible     | Yes / No (skeleton HTML)              |
| Data container selector | e.g. div.product-card                 |
| Structured data (LD+J)  | Present / Not found                   |
| JSON data URL detected  | Yes (<path>) / No                     |
```

---

## Phase 3 — Architecture Decisions

Use the Site Profile from Phase 2 as primary evidence for each decision. Work through all five decisions in order, citing specific observations from the profile. Summarize all decisions as a table (see end of this section) before writing any code.

Parameters are chosen here, once, for the content the script needs. The generated script uses the same parameters on every request and never changes them after a failure.

### Decision 1 — Is there a Structured Data endpoint?

Check if the target site is one of the supported sources. If yes, use it — structured endpoints return parsed JSON, so there is no HTML parsing and no rendering decision. Skip Decision 2.

Supported endpoints and their required parameter (verify against [docs](https://docs.scraperapi.com/structured-data-endpoints/overview)):

| Endpoint path | Required |
|---|---|
| `amazon/product`, `amazon/offers` | `asin` |
| `amazon/search` | `query` |
| `walmart/product`, `walmart/review` | `product_id` (`walmart/review` also needs `tld`, `country_code`) |
| `walmart/search` | `query` |
| `walmart/category` | `category` |
| `ebay/product` | `product_id` |
| `ebay/search/v2` | `query` |
| `homedepot/search` | `search_term` (or `url`) |
| `homedepot/product`, `homedepot/reviews` | `item_id` (or `gtin`, or `url`) |
| `google/search`, `google/news`, `google/jobs`, `google/shopping` | `query` |
| `google/mapssearch` | `query`, `latitude`, `longitude` |
| `redfin/forsale`, `redfin/forrent`, `redfin/search`, `redfin/agent` | `url` |
| `chatgpt/search/v1`, `perplexity/search/v1`, `google/gemini` (AI answer results, beta) | `query` |
| `google/aimode` (AI answer results, beta) | `query` (or `url`) |

For any other site, fetch the HTML and parse it.

Endpoint pattern: `GET https://api.scraperapi.com/structured/<path>?api_key=...&<required_param>=...`

### Decision 2 — Does the page require JavaScript rendering?

Enable `render=true` only when the Site Profile confirms that target data was absent in the standard response. Cost: 10 credits/req instead of 1.

- Site Profile says "Target data visible: No" or "JS rendering needed: Yes" → enable `render=true`
- Site Profile says "Target data visible: Yes" → do not enable `render=true`
- Site Profile says "Uncertain" → fetch one more sample with `render=true` and compare

Do not enable `render=true` speculatively — the Phase 2 sample is the evidence.

### Decision 3 — What is the volume?

| Volume | Approach |
|--------|----------|
| 1–10 URLs | Sync loop, no special handling |
| 10–100 URLs | Sync with 1 req/sec rate limiting |
| >100 URLs | Async Jobs API (`POST https://async.scraperapi.com/batchjobs`) |

For async batches, the script submits all URLs, then polls until all jobs complete. See [references/code-templates.md](references/code-templates.md) for the async pattern.

### Decision 4 — Is a session needed?

Add `session_number=<int>` when several requests belong together, for example a paginated listing whose page state must be kept across requests. Pick any integer as the session ID; requests with the same `session_number` stay in one session.

### Decision 5 — Which country and device view?

- Add `country_code` (e.g., `us`, `uk`, `de`) when prices, availability or search results differ by country and the user needs a specific country's view.
- Add `device_type=mobile` or `desktop` when the site serves a different page to each and the user needs one of them.
- Add `premium=true` (10 credits, 25 with `render`) only when the country the user needs is one of the premium geolocations.

`premium` and `ultra_premium` are mutually exclusive. Set `ultra_premium` only if the user asks for it.

### Architecture summary table

Before generating code, print this table:

```
| Parameter      | Value          | Reason                        |
|----------------|----------------|-------------------------------|
| url            | ...            | target                        |
| render         | true/false     | (why)                         |
| country_code   | us / –         | (why)                         |
| device_type    | mobile / –     | (why)                         |
| premium        | true/false     | (why)                         |
| session_number | N / –          | (why)                         |
| volume mode    | sync/async     | (why)                         |
```

---

## Phase 4 — Generate Code

Ask for language if not already known (default: Python). Generate a **complete, runnable script** — not pseudocode or snippets. See [references/code-templates.md](references/code-templates.md) for the base templates to adapt.

Use the Site Profile from Phase 2 to pre-fill the parsing logic: if a data container selector was identified (e.g., `div.product-card`), write it directly into the `extract()` function rather than leaving a TODO. If JSON-LD was found, parse `<script type="application/ld+json">` instead of navigating the HTML tree. If a JSON data URL was found, target that URL instead of the page HTML.

### Python script structure

1. `argparse` CLI with `--url`, `--pages`, `--output`, `--max-credits`, plus flags for all ScraperAPI params decided in Phase 3
2. API key as the `YOUR_API_KEY` placeholder, with a guard that exits if it was not replaced (see the templates)
3. `fetch_page()` function that retries the same request with exponential backoff, at most 3 times, for 429 and 500 only
4. Status code handling per the error table below
5. Credit estimate printed to stderr before any requests
6. Pagination loop using the pattern identified in the Site Profile, with 1 req/sec rate limit for sync mode
7. `extract()` function pre-filled with selectors from the Site Profile (or a TODO if none were identified)
8. Output as JSON to stdout or `--output` file

### Node.js script structure

Same flags and behavior as above. Use `node-fetch@2` + `commander`. Match the user's existing module format (ESM vs. CommonJS) if known, otherwise default to CommonJS.

### Always include at the top of the generated script

```python
# Requirements: pip install requests  (Python)
# Requirements: npm install node-fetch@2 commander  (Node.js)
# Usage: python extract.py --url "https://example.com" --pages 5
```

---

## Credit Cost Reference

| Configuration | Credits per request |
|---------------|---------------------|
| Standard | 1 |
| `render=true` | 10 |
| `premium=true` | 10 |
| `premium=true` + `render=true` | 25 |
| `ultra_premium=true` | 30 |
| `ultra_premium=true` + `render=true` | 75 |

Those are the costs on most sites. Some sites cost more per request, before any parameters:

| Site | Credits |
|---|---|
| Amazon, Walmart, eBay | 5 |
| Home Depot, and some other sites | 10 |
| Google, Bing (all subdomains) | 25 |
| AI answer endpoints (beta) | 25 (`chatgpt/search/v1` with `sources=true`: 75) |

You're charged for `200` and `404` responses, and for requests you cancel before ScraperAPI's 70s
of retries finish. Each response's `sa-credit-cost` header shows what it cost; preview a cost
without spending credits with `GET https://api.scraperapi.com/account/urlcost?api_key=...&url=...`
(pass the request's own parameters; they change the price). Source: https://docs.scraperapi.com/getting-started/quick-start/credits-and-requests-costs

Print a cost estimate before executing: `# Estimated: 50 pages × 10 credits = ~500 credits`. On sites that cost more than 1 credit, base the estimate on the sample's `sa-credit-cost` header (or `/account/urlcost`) rather than the table, since the table alone undercounts there.

The generated script must include a `--max-credits` flag that aborts if the estimate exceeds the budget.

---

## Error Handling

The generated script reports the status and a plain reason, and never changes parameters after a failure.

| Status | Action |
|--------|--------|
| 200 | Parse and return |
| 400 | Abort — malformed request; fix the URL or parameter |
| 401 | Abort — invalid API key, do not retry |
| 403 | Abort — the account can't make this request, usually out of credits. Print the response body. Upgrade or enable overages at https://dashboard.scraperapi.com/billing; do not retry |
| 404 | Skip this URL — page does not exist (charged) |
| 429 | Retry the same request with exponential backoff, at most 3 times; switch to async for large batches |
| 500 | ScraperAPI could not return the page after its own retries (not charged). Retry the same request with exponential backoff, at most 3 times, then log the URL as failed and move on |

---

## Validation Checklist

Before presenting the script:

- [ ] Site Profile was produced in Phase 2 and each architecture decision cites it
- [ ] API key is the `YOUR_API_KEY` placeholder, never a real key
- [ ] Retries are bounded (at most 3), use backoff, cover only 429 and 500, and resend the same request
- [ ] No code path adds or changes parameters after a failed request
- [ ] Sync request timeout is at least 70s, so the client doesn't cancel (and pay for) a request ScraperAPI is still retrying
- [ ] `--max-credits` guard is present and enforced before the first request
- [ ] Credit estimate is printed to stderr before any requests are made
- [ ] If using a structured endpoint: path and required parameter match the Decision 1 table exactly
- [ ] If async: script includes polling loop or webhook handling, not just job submission
- [ ] `ultra_premium` and `premium` are not both set
- [ ] Setup instructions comment is at the top of the script
- [ ] A TODO comment marks where the user should add their parsing logic
- [ ] The script fetches public pages only: no login steps, no personal contact details

---

## References

- [references/code-templates.md](references/code-templates.md) — Python and Node.js base templates (sync + async)
- [ScraperAPI docs](https://docs.scraperapi.com/)
- [Structured Data endpoints](https://docs.scraperapi.com/structured-data-endpoints/overview)
- [Async API](https://docs.scraperapi.com/asynchronous-api/overview)
- [Parameter reference](https://docs.scraperapi.com/control-and-optimization/supported-parameters)
- [Dashboard](https://dashboard.scraperapi.com/)
