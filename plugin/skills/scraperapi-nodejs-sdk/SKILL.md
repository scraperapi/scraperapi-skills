---
name: scraperapi-nodejs-sdk
description: >
  Best-practices reference for the ScraperAPI Node.js / JavaScript SDK (scraperapi-sdk npm
  package). Consult whenever the user is writing, debugging, or reviewing JavaScript or TypeScript
  code that calls ScraperAPI. Use when user asks: "how do I use scraperapi-sdk in Node",
  "ScraperAPI JavaScript example", "ScraperAPI TypeScript", "ScraperAPI async await Node.js",
  "ScraperAPI POST request JavaScript", "Node.js ScraperAPI render", "ScraperAPI account info
  Node". Covers CommonJS and ESM imports, Promises and async/await, all request parameters,
  POST/PUT requests, account info, error handling, and credit costs. To write a complete new
  extraction script from scratch, use scraperapi-scraper-builder; for the Async Jobs API in depth (batches,
  webhooks), use scraperapi-async.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "🟩"
    homepage: https://docs.scraperapi.com/resources/sdks
---

# ScraperAPI — Node.js SDK Best Practices

**Requires:** Node.js 18+ (the snippets use the global `fetch`), `npm install scraperapi-sdk`, a ScraperAPI API key.

## Setup

```js
// CommonJS
const scraperapiClient = require('scraperapi-sdk')('YOUR_API_KEY');

// ES Modules / TypeScript — the default export is a factory function, not a class
import scraperapi from 'scraperapi-sdk';
const scraperapiClient = scraperapi('YOUR_API_KEY');
```

The package ships type definitions in `dist/` but doesn't declare them in `package.json`, so TypeScript reports a missing declaration file. Add `declare module 'scraperapi-sdk';` to a `.d.ts` file in your project, or set `noImplicitAny: false`.

Replace `YOUR_API_KEY` with your key from https://dashboard.scraperapi.com. Never commit a real key to source control.

## Decision Guide

| Situation | Pattern |
|-----------|---------|
| Single URL, result needed now | `scraperapiClient.get(url)` |
| 20+ URLs or batch work | Async Jobs API — `fetch/axios` to `async.scraperapi.com/jobs` |
| Supported platform (Amazon, Google, Walmart, eBay, Home Depot, Redfin) | Structured Data endpoint — `api.scraperapi.com/structured/<vertical>` |
| Page loads content via JavaScript | `.get(url, { render: true })` |
| Page needed from one of the premium geolocations | `.get(url, { premium: true })` |
| Need to POST a form or JSON body to the target | `.post(url, options)` |

## Basic Usage

```js
// GET — resolves to { body, headers, statusCode }, not a string
const res = await scraperapiClient.get('https://example.com/');
if (res.statusCode === 200) console.log(res.body);

// With parameters
const res = await scraperapiClient.get('https://example.com/', {
  render: true,
  country_code: 'us',
});

// Without async/await (Promise chain)
scraperapiClient.get('https://example.com/')
  .then(res => console.log(res.statusCode, res.body))
  .catch(err => console.error(err)); // network errors only, see Error Handling
```

Every method (`get`, `post`, `put`) resolves even when ScraperAPI returns 401, 403, 429 or 500, so always check `res.statusCode` before using `res.body`.

## POST and PUT Requests

```js
// POST — forward a JSON body to the target site
const res = await scraperapiClient.post('https://example.com/api', {
  body: JSON.stringify({ query: 'example' }),
  headers: { 'Content-Type': 'application/json' },
});

// PUT — same signature, different HTTP method
const res = await scraperapiClient.put('https://example.com/resource', {
  body: JSON.stringify({ name: 'updated' }),
  headers: { 'Content-Type': 'application/json' },
});
```

## Parameter Reference

### Rendering

```js
// Render JavaScript before returning HTML
// Use when: page uses React/Vue/Angular, or the first response comes back empty content
// Cost: 10 credits per request (instead of 1)
const res = await scraperapiClient.get('https://example.com/', { render: true });

// Wait for a specific element before capturing (requires render: true)
const res = await scraperapiClient.get('https://example.com/', {
  render: true,
  wait_for_selector: '.product-list',
});

// Screenshot (auto-enables rendering)
const res = await scraperapiClient.get('https://example.com/', { screenshot: true });
```

Start without `render: true`. Add it only when the response is missing expected content.

### Country and Premium Geolocations

```js
// The page as it appears in a specific country — no extra credit cost
const res = await scraperapiClient.get('https://example.com/', { country_code: 'gb' });

// Request the page from one of the premium geolocations
// Cost: 10 credits (25 with render: true)
const res = await scraperapiClient.get('https://example.com/', { premium: true });

// Ultra-premium — set only when the user asks for it
// Cost: 30 credits (75 with render: true)
// Incompatible with custom headers — keep_headers is ignored when ultra_premium is set
const res = await scraperapiClient.get('https://example.com/', { ultra_premium: true });
```

`premium` and `ultra_premium` are mutually exclusive — never set both.

### Sessions

```js
// Keep several requests in one session (same session_number)
// Sessions expire 15 minutes after last use
const page1 = await scraperapiClient.get('https://example.com/page1', { session_number: 42 });
const page2 = await scraperapiClient.get('https://example.com/page2', { session_number: 42 });
```

`session_number` can't be combined with `premium` or `ultra_premium`.

### Headers and Device Type

```js
// Forward your own headers to the target site
// Note: keep_headers is ignored when ultra_premium: true
const res = await scraperapiClient.get('https://example.com/', {
  keep_headers: true,
  headers: { 'Accept-Language': 'en-US', 'Referer': 'https://google.com' },
});

// Mobile or desktop version of the page
const res = await scraperapiClient.get('https://example.com/', { device_type: 'mobile' });
```

### Response Format and Autoparse

```js
// Structured JSON for supported sites (Amazon, Google, etc.)
const res = await scraperapiClient.get('https://amazon.com/dp/B09V3KXJPB', { autoparse: true });

// Markdown — useful for LLM pipelines or documentation tools
const res = await scraperapiClient.get('https://docs.example.com/', { output_format: 'markdown' });

// Plain text
const res = await scraperapiClient.get('https://example.com/', { output_format: 'text' });
```

## Account Information

```js
// Returns usage stats: concurrent request usage, total requests, account limits
const account = await scraperapiClient.account();
console.log(account);
```

Use this to monitor credit consumption and concurrency limits programmatically.

## Async Jobs (for Batches)

The sync SDK waits on each call and sets no timeout of its own. For 20+ URLs, use the async endpoint directly to fan out jobs.

```js
const API_KEY = 'YOUR_API_KEY';

async function submitJob(url, apiParams = {}) {
  const res = await fetch('https://async.scraperapi.com/jobs', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    // without expectUnsuccessReport, a job that fails never reaches "failed"
    body: JSON.stringify({ apiKey: API_KEY, url, apiParams, expectUnsuccessReport: true }),
  });
  return res.json(); // { id, status, statusUrl }
}

// Jobs can keep retrying for up to 24h; pick a deadline that fits your use case
async function pollJob(job, maxWaitMs = 600_000, intervalMs = 10_000) {
  const deadline = Date.now() + maxWaitMs;
  while (Date.now() < deadline) {
    const res = await fetch(job.statusUrl);
    const data = await res.json();
    if (data.status === 'finished') return data.response.body;
    if (data.status === 'failed') throw new Error(`Job ${job.id} failed`);
    await new Promise(r => setTimeout(r, intervalMs));
  }
  throw new Error(`Job ${job.id} timed out`);
}

// Batch — submit all, then collect; allSettled so one failed job doesn't lose the rest
const urls = ['https://example.com/p1', 'https://example.com/p2'];
const jobs = await Promise.all(urls.map(u => submitJob(u)));
const results = await Promise.allSettled(jobs.map(j => pollJob(j)));
```

## Structured Data Endpoints

For supported platforms, use structured endpoints instead of raw HTML — they return clean JSON
without parsing logic.

```js
async function structuredGet(vertical, params) {
  const query = new URLSearchParams({ api_key: API_KEY, ...params });
  const res = await fetch(`https://api.scraperapi.com/structured/${vertical}?${query}`);
  if (!res.ok) throw new Error(`${res.status} ${res.statusText}`);
  return res.json();
}

// Google SERP
const serp = await structuredGet('google/search', { query: 'best espresso machine' });

// Amazon product
const product = await structuredGet('amazon/product', { asin: 'B09V3KXJPB' });

// Walmart search
const items = await structuredGet('walmart/search', { query: 'standing desk' });
```

See [structured data docs](https://docs.scraperapi.com/structured-data-endpoints/overview) for all verticals and required fields.

## Error Handling

The SDK only rejects on network errors (DNS, connection reset). HTTP errors from ScraperAPI resolve normally, so read `statusCode`. It also sets no timeout; ScraperAPI can take up to 70s, so cap the wait yourself.

```js
const withTimeout = (p, ms = 75_000) =>
  Promise.race([p, new Promise((_, rej) => setTimeout(() => rej(new Error('Timed out')), ms))]);

async function safeFetch(url, params = {}) {
  const res = await withTimeout(scraperapiClient.get(url, params)); // rejects on network error or timeout
  const { statusCode, body } = res;
  if (statusCode === 200 || statusCode === 404) return res; // 404 is the target's answer (charged)
  if (statusCode === 401) throw new Error('Invalid API key — check your API key');
  if (statusCode === 403) throw new Error("The account can't make this request, usually out of credits or over max_cost — see https://dashboard.scraperapi.com/billing (don't retry)");
  if (statusCode === 429) throw new Error('Concurrency limit — retry with backoff, reduce concurrency or switch to async');
  if (statusCode === 500) throw new Error('ScraperAPI could not return the page after retrying for up to 70 seconds (not charged)');
  throw new Error(`ScraperAPI ${statusCode}: ${body.slice(0, 200)}`);
}
```

`Promise.race` stops waiting but doesn't cancel the underlying request.

Status codes: 200 success, 400 malformed request (fix it, don't retry), 401 invalid key (don't retry), 403 the account can't make this request, usually credits used up, also `max_cost` exceeded or a parameter the plan doesn't include (don't retry), 404 target page not found (charged), 429 concurrency limit, 500 ScraperAPI retried for up to 70 seconds and could not return the page (not charged).

On an error, report the status and a plain reason, then stop. Retrying the same request unchanged is fine for 429 and 500: at most 3 times, with backoff. Do not change parameters after a failure to get a different result.

## Credit Cost Reference

| Request type | Credits |
|---|---|
| Standard | 1 |
| `render: true` | 10 |
| `premium: true` | 10 |
| `premium: true` + `render: true` | 25 |
| `ultra_premium: true` | 30 |
| `ultra_premium: true` + `render: true` | 75 |

Those are the costs on most sites. Some sites cost more per request:

| Site | Credits |
|---|---|
| Amazon, Walmart, eBay | 5 |
| Home Depot, and some other sites | 10 |
| Google, Bing (all subdomains) | 25 |

Combined costs vary by site; check the exact price with `/account/urlcost` or the `sa-credit-cost` header before a large run. Add `max_cost: N` to any request's options to cap what it can spend (ScraperAPI returns 403 instead).

You're charged for `200` and `404` responses, and for requests you cancel before ScraperAPI's 70s
of retries finish. Each response's `sa-credit-cost` header shows what it cost; preview a cost
without spending credits with `GET https://api.scraperapi.com/account/urlcost?api_key=...&url=...`
(pass the request's own parameters; they change the price). Source: https://docs.scraperapi.com/getting-started/quick-start/credits-and-requests-costs

## Documentation

- [Node.js SDK getting started](https://docs.scraperapi.com/resources/sdks)
- [API status codes](https://docs.scraperapi.com/responses-and-formats/api-status-codes)
- [Account information](https://docs.scraperapi.com/account-management/dashboard-and-billing)
- [Dashboard & credits](https://dashboard.scraperapi.com/)
