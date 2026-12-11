---
name: scraperapi-crawler
description: >
  Product-usage reference for ScraperAPI's Crawler — crawl an entire site or section by following
  links automatically. Consult when the user needs to extract data from many pages of a site
  without knowing the URLs upfront.
  Use when user asks: "crawl an entire website with ScraperAPI", "fetch all pages on a domain",
  "follow links and fetch each page", "how do I use the ScraperAPI crawler API",
  "crawl a site map", "extract data from every product page on a site",
  "ScraperAPI crawler job API". Covers job creation, URL regex patterns, depth vs budget,
  per-page fetch parameters, job states, webhooks, scheduling, and credit costs.
  Also invoke when the user is building a site-wide crawl and asks which ScraperAPI product to use.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "🕷️"
    homepage: https://docs.scraperapi.com/scraperapi-crawler-v2.0
---

# ScraperAPI Crawler

The Crawler discovers and fetches linked pages automatically, starting from a seed URL and
following links that match your regex pattern. Use it when you need data from many pages of a
site but don't have the URLs upfront.

## When NOT to use the Crawler

- **You have a known URL list** → use the [Async API](https://docs.scraperapi.com/asynchronous-api/overview) instead; it's cheaper and more predictable.
- **You need a single page** → use the Standard API (`api.scraperapi.com`).
- **The content is behind login** → the Crawler only accesses publicly available pages.
- **Free plan, need depth > 1** → free accounts are capped at `max_depth: 1`.

## Endpoints

| Action | Method | URL |
|--------|--------|-----|
| Start a crawl | POST | `https://crawler.scraperapi.com/job` |
| Cancel a crawl | DELETE | `https://crawler.scraperapi.com/job/<jobId>` |

Auth: include `api_key` in the JSON body (POST) or as a query parameter (DELETE).

Starting a job returns `{"status": "initiated", "jobId": "<jobId>"}`.

## Starting a Crawl

```python
import requests

API_KEY = "YOUR_API_KEY"

job = requests.post(
    "https://crawler.scraperapi.com/job",
    json={
        "api_key":            API_KEY,
        "start_url":          "https://example.com/blog/",
        "url_regexp_include": "(?<full_url>https?://example\\.com/blog/.*)",
        "url_regexp_exclude": ".*\\.(pdf|png|jpg|zip)",
        "max_depth":          3,
        "crawl_budget":       500,
        "api_params": {
            "country_code": "us",
            "render":       False,
        },
        # Required: results are delivered to this webhook (see Webhooks)
        "callback": {
            "type": "webhook",
            "url":  "https://example.com/crawler-results"
        },
    }
).json()

job_id = job["jobId"]
print(f"Started: {job_id}")
```

## Required Parameters

| Parameter | Description |
|-----------|-------------|
| `api_key` | Your ScraperAPI key (`YOUR_API_KEY` in the examples; never commit a real key) |
| `start_url` | Seed URL — where the crawl begins |
| `url_regexp_include` | Regex defining which URLs to crawl (see patterns below) |
| `max_depth` **or** `crawl_budget` | Must provide at least one; providing both applies whichever limit is hit first |
| `callback` | `{"type": "webhook", "url": "..."}`. Only webhook callbacks are supported |

## URL Regex Patterns

`url_regexp_include` and `url_regexp_exclude` are standard regexes. Include patterns **must** use
named capture groups: `(?<full_url>...)` for absolute URLs, `(?<relative_url>...)` for relative.

```
# All pages on a domain
(?<full_url>https?://example\.com/.*)

# Only blog posts
(?<full_url>https?://example\.com/blog/.*)

# Only HTML pages — exclude files by requiring no extension
(?<full_url>https?://example\.com/[^.]*$)

# Relative paths (for sites that use relative links)
(?<relative_url>/products/.*)
```

**Exclusion patterns** (`url_regexp_exclude` — plain regex, no capture group needed):

```
# Skip binary files
.*\.(pdf|png|jpg|jpeg|gif|svg|zip|mp4)

# Skip auth and admin pages
.*(login|logout|signup|admin|auth).*
```

Start with a narrow `url_regexp_include` and validate on a small test run before scaling up — a
pattern like `.*` will follow external links and crawl the entire internet.

## Depth vs Budget

| Use `max_depth` when | Use `crawl_budget` when |
|---------------------|------------------------|
| Site structure is known and bounded | Site size is unknown |
| You want a specific section (e.g., 3 hops from landing page) | You want to cap credit spend |
| Small site | Large site with unpredictable link density |

Use **both** together for safe exploration: `max_depth: 3, crawl_budget: 500` stops at whichever
limit is hit first.

Depth 0 = start URL only. Depth 1 = start URL + every page it links to. Depth 2 = one level
deeper, and so on.

## Per-Page Fetch Parameters (`api_params`)

Controls how each discovered page is fetched. All standard ScraperAPI parameters are supported:

```json
{
  "render":       true,
  "premium":      false,
  "ultra_premium": false,
  "country_code": "us",
  "device_type":  "desktop",
  "output_format": "markdown"
}
```

Set these when you start the job, for the content you need: `render` for pages built with
JavaScript, `country_code` for a country's view, `device_type` for the mobile or desktop version,
`premium` for one of the premium geolocations. `render: true` costs 10 credits per page instead
of 1, so add it only if the site builds its content with JavaScript.

## Tracking a Crawl

There is no documented REST endpoint for polling a crawl's progress (in a session with the
ScraperAPI MCP server, the `crawler_job_status` tool reports it). Track it through the webhook:
each fetched page arrives as its own payload, and a final summary payload arrives when the crawl
ends. Job states: `delayed` → `running` → `completed` / `failed` / `cancelled` → `in delivery` →
`delivered`.

## Webhooks

`callback` is required. ScraperAPI POSTs to your endpoint as each page is fetched (not just at
the end). Per-page payloads include `jobId`, `url`, `status`, `credits` (this page's cost),
`currentCost` (running total) and `currentDepth`; failed pages carry a `failReason`.

The final summary payload includes `jobId`, `jobState`, `jobCost`, `crawlBudget`, and the
`completed`, `cancelled` and `failed` URL lists.

```json
{
  "callback": {
    "type": "webhook",
    "url": "https://example.com/crawler-results"
  }
}
```

The webhook URL must be publicly reachable. ScraperAPI retries failed deliveries, and a failed
webhook does not stop the crawl itself. Results are stored for up to 7 days (a scheduled crawl's
new results replace the previous ones), so save each payload as it arrives.

## Scheduling

Omit `schedule` for a one-time crawl. Add it to run on a recurring interval:

```json
{
  "schedule": {
    "name": "weekly-blog-crawl",
    "interval": "daily"
  }
}
```

Available intervals: `once`, `hourly`, `daily`, `weekly`, `monthly`. Scheduling requires a paid
plan — free accounts can only run one-time crawls at `max_depth: 1`.

## Credit Cost

Crawler credit cost = **sum of all individual page requests** in the crawl. Each page costs the
same as a direct Standard API call with the same `api_params` (render, premium, etc.), at the
site's rate: 1 on most sites, 5 on Amazon/Walmart/eBay, 10 on Home Depot and some other sites.

Set `crawl_budget` to cap total credits. The crawl stops gracefully when the budget is reached —
it will not exceed it. `200` and `404` pages are charged; failed (`500`) ones are not.

Each webhook payload's `credits` field shows that page's cost and `currentCost` the total so far,
and the summary's `jobCost` gives the total; use them to calibrate `crawl_budget` for future runs.
If a single page would cost more than `crawl_budget`, the job fails to start.

## Error Handling

| Code | Meaning | Action |
|------|---------|--------|
| 200 | Job created | Continue |
| 400 | Malformed request | Check required fields and regex syntax |
| 401 | Invalid or missing API key | Do not retry with the same key; ask the user for it |
| 403 | The plan doesn't allow this job. On the free plan: `max_depth` above 1, or a `schedule` | Do not retry. Tell the user the message in the response body; they can lower `max_depth` to 1, drop `schedule`, or upgrade |

A page that fails inside a crawl arrives in the webhook with a `failReason` and is listed under
`failed` in the summary. Report those URLs; do not restart the crawl with other `api_params` to
get a different result.

## Documentation

- [Crawler overview](https://docs.scraperapi.com/scraperapi-crawler-v2.0/introduction)
- [Job lifecycle and parameters](https://docs.scraperapi.com/scraperapi-crawler-v2.0/crawler-api/job-lifecycle)
- [Callbacks, errors and best practices](https://docs.scraperapi.com/scraperapi-crawler-v2.0/crawler-api/callbacks-errors-and-best-practices)
- [Dashboard](https://dashboard.scraperapi.com/)
