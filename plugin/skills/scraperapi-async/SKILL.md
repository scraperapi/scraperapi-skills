---
name: scraperapi-async
description: >
  Reference for ScraperAPI's Async Jobs REST API: submit fetch jobs in the background and get
  results by polling or webhook, including batch jobs. Consult when the user is fetching many
  URLs, needs non-blocking requests, or wants webhook delivery. Use when user asks: "how do I
  fetch 1000 URLs with ScraperAPI", "ScraperAPI async jobs", "batch requests with ScraperAPI",
  "submit a job and poll for results", "ScraperAPI webhook callback", "ScraperAPI
  batchjobs endpoint". Covers single and batch jobs, webhook callbacks, apiParams, async-only
  parameters, binary responses, retention, and error handling. It is language-agnostic: for SDK
  client code, use the language's SDK skill; to crawl a whole site by following links, use
  scraperapi-crawler.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "⚡"
    homepage: https://docs.scraperapi.com/asynchronous-api
---

# ScraperAPI Async Jobs API

The Async API runs fetch jobs in the background and keeps retrying each one for up to 24 hours.
Results are retrieved by polling a status URL or received automatically via webhook.

## When NOT to use Async

- **Single URL, result needed immediately** → use the Standard API (`api.scraperapi.com`) — simpler and returns inline.
- **Need to follow links across a site** → use the [Crawler](https://docs.scraperapi.com/scraperapi-crawler-v2.0/introduction).
- **Need data on a schedule** → use [DataPipeline](https://docs.scraperapi.com/data-pipeline/what-is-datapipeline).

Use Async when: fetching 20+ URLs, the target site is slow to respond, you want webhook delivery,
or you need PDFs/images.

## Endpoints

| Action | Method | URL |
|--------|--------|-----|
| Submit single job | POST | `https://async.scraperapi.com/jobs` |
| Submit batch (up to 50k) | POST | `https://async.scraperapi.com/batchjobs` |
| Check / retrieve job | GET | `https://async.scraperapi.com/jobs/<jobId>` |
| Cancel job | DELETE | `https://async.scraperapi.com/jobs/<jobId>` |

Auth: `apiKey` in the JSON request body (note: `apiKey` camelCase, unlike the Standard API's `api_key`).

## Single Job

```python
import requests, time

API_KEY = "YOUR_API_KEY"

# Submit
r = requests.post(
    "https://async.scraperapi.com/jobs",
    json={
        "apiKey": API_KEY,
        "url":    "https://example.com/product/123",
        "apiParams": {
            "render":       True,
            "country_code": "us",
        }
    }
)
job = r.json()
# {"id": "...", "status": "running", "statusUrl": "...", "url": "..."}

# Poll
def poll(status_url, interval=5, max_wait=120):
    deadline = time.time() + max_wait
    while time.time() < deadline:
        data = requests.get(status_url).json()
        if data["status"] == "finished":
            return data["response"]["body"]
        if data["status"] == "failed":
            raise RuntimeError(f"Job failed: {data.get('failReason')}")
        time.sleep(interval)
    raise TimeoutError("Job did not finish in time")

html = poll(job["statusUrl"])
```

Finished job response shape:
```json
{
  "id": "...",
  "status": "finished",
  "statusUrl": "...",
  "url": "https://example.com/product/123",
  "response": {
    "headers": { "content-type": "text/html", "sa-final-url": "...", "sa-statuscode": "200" },
    "body": "<!doctype html>...",
    "statusCode": 200
  }
}
```

## Batch Jobs (up to 50,000 URLs)

```python
jobs = requests.post(
    "https://async.scraperapi.com/batchjobs",
    json={
        "apiKey": API_KEY,
        "urls": [
            "https://example.com/page/1",
            "https://example.com/page/2",
            # ... up to 50,000
        ],
        "apiParams": {"country_code": "us"}
    }
).json()
# Returns a list of {id, status, statusUrl, url} — one per submitted URL

results = [poll(job["statusUrl"]) for job in jobs]
```

For workloads over 50,000 URLs, split into multiple batch requests. Use webhooks (below) instead
of polling when batches are large — polling 10,000 status URLs serially is slow.

## Webhook Callbacks

Use webhooks to receive results without polling. ScraperAPI POSTs the completed job payload to
your URL when the job finishes.

```python
requests.post(
    "https://async.scraperapi.com/jobs",
    json={
        "apiKey": API_KEY,
        "url":    "https://example.com/",
        "callback": {
            "type": "webhook",
            "url":  "https://example.com/scraperapi/callback"
        }
    }
)
```

Webhook mechanics:
- By default, only successful jobs trigger the callback.
- Set `"expectUnsuccessReport": true` to also receive failed job payloads.
- ScraperAPI retries delivery 3 times; if all fail, the job is cancelled.
- Webhook URL must be publicly accessible.
- For testing without a server, use [webhook.site](https://webhook.site).

Failed job callback payload:
```json
{
  "id": "...",
  "attempts": 50,
  "status": "failed",
  "failReason": "failed_due_to_timeout",
  "url": "https://example.com/"
}
```

## All Request Body Parameters

```json
{
  "apiKey":               "YOUR_KEY",
  "url":                  "https://example.com",
  "urls":                 ["url1", "url2"],
  "method":               "GET",
  "headers":              { "Accept-Language": "en-US" },
  "body":                 "foo=bar",
  "callback":             { "type": "webhook", "url": "https://..." },
  "expectUnsuccessReport": false,
  "timeoutSec":           600,
  "meta":                 { "jobLabel": "batch-42" },
  "apiParams": {
    "autoparse":          false,
    "country_code":       "us",
    "keep_headers":       false,
    "device_type":        "desktop",
    "follow_redirect":    true,
    "premium":            false,
    "ultra_premium":      false,
    "render":             false,
    "wait_for_selector":  ".content",
    "screenshot":         false,
    "retry_404":          false,
    "output_format":      "html",
    "max_cost":           10
  }
}
```

Set `apiParams` when you submit the job, for the content you need: `render` for pages built with
JavaScript, `country_code` for a country's view of the page, `device_type` for the mobile or
desktop version, `premium` for one of the premium geolocations.

### Async-exclusive parameters

| Parameter | Type | Purpose |
|-----------|------|---------|
| `expectUnsuccessReport` | boolean | Receive webhook payload for failed jobs too |
| `timeoutSec` | integer | Override default job timeout (seconds) |
| `meta` | object | Custom metadata — echoed back in every response/callback for correlation |

`meta` is especially useful for tracking which batch or workflow a job belongs to:
```json
{ "meta": { "batchId": "run-2024-06", "sourceFile": "urls.csv" } }
```

### Passing a POST request to the target site

```python
requests.post(
    "https://async.scraperapi.com/jobs",
    json={
        "apiKey":  API_KEY,
        "url":     "https://api.example.com/search",
        "method":  "POST",
        "headers": {"content-type": "application/x-www-form-urlencoded"},
        "body":    "query=espresso&page=1",
    }
)
```

## Binary Responses (PDFs and Images)

When the target URL returns binary content, the response body is Base64-encoded in
`response.base64EncodedBody`.

```python
import base64

r = requests.post(
    "https://async.scraperapi.com/jobs",
    json={"apiKey": API_KEY, "url": "https://example.com/report.pdf"}
)
job = r.json()

# ... wait or poll ...
result = requests.get(job["statusUrl"]).json()
pdf_bytes = base64.b64decode(result["response"]["base64EncodedBody"])
with open("report.pdf", "wb") as f:
    f.write(pdf_bytes)
```

## Retention Policy

Job results are stored for **up to 72 hours** (24 hours guaranteed) after the job finishes.
After that, the data is deleted — resubmit the job if you need it again.

Retrieve results before the retention window closes. For long pipelines, prefer webhooks so
results are pushed to your system immediately upon completion.

## Error Handling

On an error, report the status and a plain reason to the user, then stop. Async already retries each
job for up to 24 hours, so do not resubmit a failed job with different parameters to get a
different result.

| Status | Meaning | Action |
|--------|---------|--------|
| Job `finished`, `statusCode: 200` | Success | Use `response.body` |
| Job `finished`, `statusCode: 404` | The target page does not exist (charged) | Check the URL; do not resubmit |
| Job `finished`, `statusCode: 500` | ScraperAPI could not return the page (not charged) | Report that the site could not be fetched and stop |
| Job `failed`, `failReason: failed_due_to_timeout` | Still failing after 24 hours of retries | Report it; check that the URL is correct and the site is reachable |
| HTTP 400 on submission | Malformed request body or invalid parameter | Fix the request; do not retry it unchanged |
| HTTP 401 on submission | Invalid or missing API key | Do not retry with the same key; ask the user for it |
| HTTP 403 on submission | The account can't make this request: usually credits are used up; also when the cost is above `max_cost` or the plan doesn't include a parameter | Do not retry. Tell the user the message in the response body. For credits: upgrade or enable overages at https://dashboard.scraperapi.com/billing |
| HTTP 429 on submission | Too many submissions at once | Retry the same submission with backoff, at most 3 times, in smaller batches |

Use `max_cost` in `apiParams` to cap per-request credit spend — requests that would exceed the
cap return a 403 rather than consuming more credits than expected.

## Credit Cost

The Async API uses the same credit costs as the Standard API:

| Request type | Credits |
|---|---|
| Standard | 1 |
| `render: true` | 10 |
| `premium: true` | 10 |
| `premium: true` + `render: true` | 25 |
| `ultra_premium: true` | 30 |
| `ultra_premium: true` + `render: true` | 75 |
| Failed jobs | 0 |

Those are the costs on most sites. Some sites cost more per request, before any parameters:

| Site | Credits |
|---|---|
| Amazon, Walmart, eBay | 5 |
| Home Depot, and some other sites | 10 |
| Google, Bing (all subdomains) | 25 |

You're charged for `200` and `404` responses, and for requests you cancel before ScraperAPI's 70s
of retries finish. Each response's `sa-credit-cost` header shows what it cost; preview a cost
without spending credits with `GET https://api.scraperapi.com/account/urlcost?api_key=...&url=...`
(pass the request's own parameters; they change the price). Source: https://docs.scraperapi.com/getting-started/quick-start/credits-and-requests-costs

## Documentation

- [Async API overview](https://docs.scraperapi.com/asynchronous-api/overview)
- [Batch jobs](https://docs.scraperapi.com/asynchronous-api/batch-requests)
- [Dashboard & credits](https://dashboard.scraperapi.com/)
