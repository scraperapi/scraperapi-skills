---
name: scraperapi-php-sdk
description: >
  Best-practices reference for the ScraperAPI PHP SDK (scraperapi/sdk Composer package).
  Consult whenever the user is writing, debugging, or reviewing PHP code that calls ScraperAPI.
  Use when user asks: "fetch a web page with PHP and ScraperAPI", "ScraperAPI PHP example",
  "how do I use the ScraperAPI PHP SDK", "PHP ScraperAPI render", "ScraperAPI PHP country_code",
  "ScraperAPI PHP Composer install", "ScraperAPI PHP error handling". Covers Composer setup,
  all request parameters, POST requests, error handling, and credit costs.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "🐘"
    homepage: https://docs.scraperapi.com/resources/sdks
---

# ScraperAPI — PHP SDK Best Practices

**Requires:** PHP 7.0+, Composer, `composer require scraperapi/sdk`, a ScraperAPI API key.

## Setup

```php
<?php
require __DIR__ . '/vendor/autoload.php';
use ScraperAPI\Client;

$client = new Client('YOUR_API_KEY');
```

Replace `YOUR_API_KEY` with your key from https://dashboard.scraperapi.com. Never commit a real key to source control.

## Basic Usage

```php
// Simple GET — returns HTML string via ->raw_body
$html = $client->get("https://example.com/")->raw_body;
echo $html;

// With a single parameter
$html = $client->get("https://example.com/", ["render" => true])->raw_body;

// With multiple parameters
$html = $client->get(
    "https://example.com/",
    [
        "render"       => true,
        "country_code" => "us",
    ]
)->raw_body;
```

Parameters are passed as an associative array. `->raw_body` extracts the HTML string from the response object.

## Decision Guide

| Situation | Approach |
|-----------|---------|
| Single URL, synchronous | `$client->get($url, $params)->raw_body` |
| Page loads content via JavaScript | Add `"render" => true` |
| Page needed from one of the premium geolocations | Add `"premium" => true` |
| The user asks for `ultra_premium` | Add `"ultra_premium" => true` |
| Multi-step / paginated flow on same domain | Use `"session_number"` |
| POST a form or JSON body to target | `$client->post($url, $options)->raw_body` |
| 20+ URLs or batch jobs | Use async endpoint via cURL or Guzzle |
| Supported platform (Amazon, Google, etc.) | Use structured data endpoint directly |

## Parameter Reference

### Rendering

```php
// Render JavaScript before returning HTML
// Use when: page is a React/Vue/Angular SPA, or the first response comes back empty/partial content
// Cost: 10 credits per request (instead of 1)
$html = $client->get("https://example.com/", ["render" => true])->raw_body;

// Wait for a specific DOM element (requires render: true)
$html = $client->get("https://example.com/", [
    "render"            => true,
    "wait_for_selector" => ".product-list",
])->raw_body;

// Screenshot (auto-enables rendering)
$html = $client->get("https://example.com/", ["screenshot" => true])->raw_body;
```

Start without `render`. Add it only when the response is missing expected content — it increases cost and latency.

### Country and Premium Geolocations

```php
// The page as it appears in a specific country — no extra credit cost
$html = $client->get("https://example.com/", ["country_code" => "de"])->raw_body;

// Request the page from one of the premium geolocations
// Cost: 10 credits (25 with render)
$html = $client->get("https://example.com/", ["premium" => true])->raw_body;

// Ultra-premium — set only when the user asks for it
// Cost: 30 credits (75 with render)
// Note: incompatible with custom headers — keep_headers is ignored
$html = $client->get("https://example.com/", ["ultra_premium" => true])->raw_body;
```

`premium` and `ultra_premium` are mutually exclusive — never set both.

### Sessions

```php
// Keep several requests in one session (same session_number)
// Sessions expire 15 minutes after last use; any integer is a valid session ID
$html1 = $client->get("https://example.com/page1", ["session_number" => 42])->raw_body;
$html2 = $client->get("https://example.com/page2", ["session_number" => 42])->raw_body;
```

### Headers and Device Type

```php
// Forward custom headers to the target site
// Note: keep_headers is ignored when ultra_premium is true
$html = $client->get("https://example.com/", [
    "keep_headers" => true,
])->raw_body;
// Pass headers in the request options array alongside ScraperAPI params

// Emulate a mobile or desktop browser user-agent
$html = $client->get("https://example.com/", ["device_type" => "mobile"])->raw_body;
```

### Autoparse and Response Format

```php
// Return structured JSON instead of HTML for supported sites (Amazon, Google, etc.)
$json = $client->get("https://amazon.com/dp/B09V3KXJPB", ["autoparse" => true])->raw_body;
$data = json_decode($json, true);

// Markdown output — useful for text pipelines
$md = $client->get("https://docs.example.com/", ["output_format" => "markdown"])->raw_body;
```

## POST Requests

```php
// POST a JSON body to the target site through ScraperAPI
$options = [
    "body"    => json_encode(["key" => "value"]),
    "headers" => ["Content-Type" => "application/json"],
];
$result = $client->post("https://example.com/api", $options)->raw_body;
```

## Async Jobs (for Batches)

The SDK is synchronous — each `->get()` call blocks until the response (up to 70 seconds). For 20+ URLs, use the async REST endpoint.

```php
const API_KEY = 'YOUR_API_KEY';

function submitJob(string $url, array $apiParams = []): array
{
    $context = stream_context_create(['http' => [
        'method'  => 'POST',
        'header'  => 'Content-Type: application/json',
        'content' => json_encode(['apiKey' => API_KEY, 'url' => $url, 'apiParams' => $apiParams]),
    ]]);
    $response = file_get_contents('https://async.scraperapi.com/jobs', false, $context);
    return json_decode($response, true); // ["id" => "...", "statusUrl" => "..."]
}

function pollJob(array $job, int $maxWait = 120, int $interval = 5): string
{
    $deadline = time() + $maxWait;
    while (time() < $deadline) {
        $data = json_decode(file_get_contents($job['statusUrl']), true);
        if ($data['status'] === 'finished') return $data['response']['body'];
        if ($data['status'] === 'failed')   throw new \RuntimeException("Job {$job['id']} failed");
        sleep($interval);
    }
    throw new \RuntimeException("Job {$job['id']} timed out");
}

// Submit and collect
$urls = ['https://example.com/p1', 'https://example.com/p2'];
$jobs = array_map('submitJob', $urls);
$results = array_map('pollJob', $jobs);
```

## Structured Data Endpoints

For supported platforms, use structured endpoints instead of raw HTML — they return clean JSON without parsing logic.

```php
function structuredGet(string $vertical, array $params = []): array
{
    $query = http_build_query(array_merge(['api_key' => API_KEY], $params));
    $url   = "https://api.scraperapi.com/structured/{$vertical}?{$query}";
    $body  = file_get_contents($url);
    if ($body === false) throw new \RuntimeException("Request failed for {$vertical}");
    return json_decode($body, true);
}

// Google SERP
$results = structuredGet('google/search', ['query' => 'best espresso machine']);

// Amazon product details
$product = structuredGet('amazon/product', ['asin' => 'B09V3KXJPB']);

// Walmart search
$items = structuredGet('walmart/search', ['query' => 'standing desk', 'tld' => 'com']);
```

See [structured data docs](https://docs.scraperapi.com/structured-data-endpoints/overview) for all verticals and required fields.

## Error Handling

```php
function safeFetch(Client $client, string $url, array $params = []): ?string
{
    try {
        return $client->get($url, $params)->raw_body;
    } catch (\Exception $e) {
        $status = method_exists($e, 'getCode') ? (int) $e->getCode() : 0;
        switch ($status) {
            case 401: throw new \RuntimeException('Invalid API key — check your API key');
            case 403: throw new \RuntimeException("The account can't make this request, usually out of credits — see https://dashboard.scraperapi.com/billing (don't retry)");
            case 429: throw new \RuntimeException('Concurrency limit — retry with backoff, reduce concurrency or switch to async');
            case 500:
            case 503: throw new \RuntimeException('ScraperAPI could not return the page after retrying for up to 70 seconds (not charged)');
            default:  throw $e;
        }
    }
}
```

Status codes: 200 success, 400 malformed request (fix it, don't retry), 401 invalid key (don't retry), 403 the account can't make this request, usually credits used up, also `max_cost` exceeded or a parameter the plan doesn't include (don't retry), 404 target page not found (charged), 429 concurrency limit, 500 ScraperAPI retried for up to 70 seconds and could not return the page (not charged).

On an error, report the status and a plain reason, then stop. Retrying the same request unchanged is fine for 429 and 500: at most 3 times, with backoff. Do not change parameters after a failure to get a different result.

Also see the [status code docs](https://docs.scraperapi.com/responses-and-formats/api-status-codes).

## Credit Cost Reference

| Request type | Credits |
|---|---|
| Standard | 1 |
| `"render" => true` | 10 |
| `"premium" => true` | 10 |
| `"premium" => true, "render" => true` | 25 |
| `"ultra_premium" => true` | 30 |
| `"ultra_premium" => true, "render" => true` | 75 |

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

Add `"max_cost" => N` to any request to cap credit spend — returns 403 if the request would cost more than N credits.

## Documentation

- [PHP SDK getting started](https://docs.scraperapi.com/resources/sdks)
- [Retry failed requests](https://docs.scraperapi.com/responses-and-formats/api-status-codes)
- [API status codes](https://docs.scraperapi.com/responses-and-formats/api-status-codes)
- [Dashboard & credits](https://dashboard.scraperapi.com/)
