---
name: scraperapi-java-sdk
description: >
  Best-practices reference for the ScraperAPI Java SDK (com.scraperapi:sdk Maven artifact).
  Consult whenever the user is writing, debugging, or reviewing Java code that calls ScraperAPI.
  Use when user asks: "fetch a web page with Java and ScraperAPI", "ScraperAPI Java example",
  "how do I add ScraperAPI to my Maven project", "Java ScraperAPI render", "ScraperAPI Java fluent API",
  "ScraperAPI Java country_code", "ScraperAPI Java error handling", "ScraperAPI Java retry".
  Covers Maven/Gradle setup, the fluent builder API, all request parameters,
  async jobs, structured data calls, error handling, and credit costs.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "☕"
    homepage: https://docs.scraperapi.com/resources/sdks
---

# ScraperAPI — Java SDK Best Practices

**Requires:** Java 8+ for the SDK, Maven or Gradle, a ScraperAPI API key. The samples that call the API directly use `java.net.http` (Java 11+).

## Setup

### Maven

```xml
<dependency>
  <groupId>com.scraperapi</groupId>
  <artifactId>sdk</artifactId>
  <version>1.2</version>
</dependency>
```

### Gradle

```groovy
implementation 'com.scraperapi:sdk:1.2'
```

### Client instantiation

```java
import com.scraperapi.ScraperApiClient;

ScraperApiClient client = new ScraperApiClient("YOUR_API_KEY");
```

Replace `YOUR_API_KEY` with your key from https://dashboard.scraperapi.com. Never commit a real key to source control.

## How the SDK Behaves

- **Method names are snake_case**, like the API parameters: `country_code`, `device_type`, `session_number`. There is no `countryCode()` or `sessionNumber()`.
- **`.result()` returns the response body as a `String`, whatever the status code.** It doesn't throw on 401, 403, 429 or 500, and you can't read the status code. It only throws (`kong.unirest.UnirestException`) on timeouts and connection errors.
- **Only six API parameters exist:** `render`, `premium`, `autoparse`, `country_code`, `device_type`, `session_number`. For anything else (`ultra_premium`, `wait_for_selector`, `output_format`, `max_cost`, `screenshot`…), call the API directly. See [Parameters the SDK Doesn't Have](#parameters-the-sdk-doesnt-have).
- **The timeout is 60 seconds by default**, but ScraperAPI can retry for up to 70 seconds, and requests you cancel before then are still charged. Set `.timeout(75_000)` (milliseconds) on every request.
- **`.retry(n)` doesn't retry n times.** Any value above 0 only turns on retries of dropped connections; non-200 responses are never retried. `.retry(0)` turns it off.
- **Each `.result()` call resets Unirest's global configuration.** If your app also uses Unirest, its settings get wiped.

## Basic Usage

The SDK uses a **fluent builder**: `client.get(url)` returns a request, you chain parameters onto it, and `.result()` sends it and blocks until the body comes back.

```java
// Simple GET, returns the body as a String
String html = client.get("https://example.com/").timeout(75_000).result();

// Multiple parameters
String html = client.get("https://example.com/")
    .render(true)
    .country_code("us")
    .timeout(75_000)
    .result();
```

## Decision Guide

| Situation | Approach |
|-----------|---------|
| Single URL, synchronous | `client.get(url).<params>.timeout(75_000).result()` |
| Page loads content via JavaScript | Chain `.render(true)` |
| Page needed from one of the premium geolocations | Chain `.premium(true)` |
| The user asks for `ultra_premium` | `apiGet` with `ultra_premium=true` (not in the SDK) |
| Wait for an element, Markdown output, cost cap | `apiGet` with `wait_for_selector`, `output_format`, `max_cost` (not in the SDK) |
| You need the status code | `apiGet` |
| Multi-step / paginated flow on same domain | Chain `.session_number("42")` |
| 20+ URLs or batch jobs | Async endpoint via `HttpClient` |
| Supported platform (Amazon, Google, etc.) | Structured data endpoint |

## Parameter Reference

### Rendering

```java
// Render JavaScript before returning HTML
// Use when: page is a React/Vue/Angular SPA, or the first response comes back empty content
// Cost: 10 credits per request (instead of 1)
String html = client.get("https://example.com/").render(true).timeout(75_000).result();
```

Don't call `.render(true)` by default — try without it first. It adds cost and latency.
To wait for a DOM element, use `apiGet` with `render=true` and `wait_for_selector`.

### Country and Premium Geolocations

```java
// The page as it appears in a specific country — no extra credit cost
String html = client.get("https://example.com/").country_code("gb").timeout(75_000).result();

// Request the page from one of the premium geolocations
// Cost: 10 credits (25 with render)
String html = client.get("https://example.com/").premium(true).timeout(75_000).result();
```

`ultra_premium=true` is only available through `apiGet`; set it only when the user asks for it (30 credits, 75 with render).
`premium` and `ultra_premium` are mutually exclusive — never set both. `ultra_premium` ignores custom headers.

### Sessions

```java
// Keep several requests in one session (same session_number)
// Sessions expire 15 minutes after last use. The SDK takes the session ID as a String.
String page1 = client.get("https://example.com/page1").session_number("42").timeout(75_000).result();
String page2 = client.get("https://example.com/page2").session_number("42").timeout(75_000).result();
```

### Headers, Device Type and Autoparse

```java
// Forward a custom header to the target site (the SDK sets keep_headers=true for you)
String html = client.get("https://example.com/").header("Accept-Language", "de-DE").timeout(75_000).result();

// Emulate a mobile browser user-agent
String html = client.get("https://example.com/").device_type("mobile").timeout(75_000).result();

// Return structured JSON for supported sites (Amazon, Google, etc.)
String json = client.get("https://amazon.com/dp/B09V3KXJPB").autoparse(true).timeout(75_000).result();
```

## POST and PUT Requests

```java
// POST a JSON body to the target site through ScraperAPI
String result = client.post("https://example.com/api")
    .header("Content-Type", "application/json")
    .body("{\"key\":\"value\"}")
    .timeout(75_000)
    .result();
```

`client.put(url)` works the same way.

## Parameters the SDK Doesn't Have

Call the API directly with `java.net.http`. This helper URL-encodes every value and returns the whole response, so you can check the status code. The structured and error-handling samples below reuse it.

```java
import java.net.URI;
import java.net.URLEncoder;
import java.net.http.*;
import java.nio.charset.StandardCharsets;
import java.time.Duration;
import java.util.*;
import java.util.stream.Collectors;

private static final String API_KEY = "YOUR_API_KEY";
private static final HttpClient HTTP = HttpClient.newHttpClient();

// GET https://api.scraperapi.com/<path>?api_key=...&<params>
public static HttpResponse<String> apiGet(String path, Map<String, String> params) throws Exception {
    Map<String, String> all = new LinkedHashMap<>(params);
    all.put("api_key", API_KEY);
    String query = all.entrySet().stream()
        .map(e -> e.getKey() + "=" + URLEncoder.encode(e.getValue(), StandardCharsets.UTF_8))
        .collect(Collectors.joining("&"));
    HttpRequest req = HttpRequest.newBuilder(URI.create("https://api.scraperapi.com/" + path + "?" + query))
        .timeout(Duration.ofSeconds(75))
        .GET()
        .build();
    return HTTP.send(req, HttpResponse.BodyHandlers.ofString());
}

// Ultra-premium
HttpResponse<String> resp = apiGet("", Map.of("url", "https://example.com/", "ultra_premium", "true"));

// Render and wait for an element, then return Markdown, never spending more than 10 credits
HttpResponse<String> resp = apiGet("", Map.of(
    "url", "https://example.com/",
    "render", "true",
    "wait_for_selector", ".product-list",
    "output_format", "markdown",
    "max_cost", "10"));
```

## Async Jobs (for Batches)

`.result()` blocks the calling thread. For 20+ URLs, submit async jobs via the REST endpoint and
collect results concurrently. These use `API_KEY` and `HTTP` from `apiGet` above, plus Jackson
(`com.fasterxml.jackson.core:jackson-databind`).

```java
import com.fasterxml.jackson.databind.ObjectMapper;

private static final ObjectMapper JSON = new ObjectMapper();

public static Map<String, Object> submitJob(String url) throws Exception {
    // without expectUnsuccessReport, a job that fails never reaches "failed"
    String body = JSON.writeValueAsString(Map.of("apiKey", API_KEY, "url", url, "expectUnsuccessReport", true));
    HttpRequest req = HttpRequest.newBuilder()
        .uri(URI.create("https://async.scraperapi.com/jobs"))
        .POST(HttpRequest.BodyPublishers.ofString(body))
        .header("Content-Type", "application/json")
        .build();
    HttpResponse<String> resp = HTTP.send(req, HttpResponse.BodyHandlers.ofString());
    if (resp.statusCode() / 100 != 2)
        throw new RuntimeException("Job submit failed: HTTP " + resp.statusCode() + " " + resp.body());
    return JSON.readValue(resp.body(), Map.class); // {id, statusUrl}
}

public static String pollJob(Map<String, Object> job, int maxWaitSec) throws Exception {
    long deadline = System.currentTimeMillis() + maxWaitSec * 1000L;
    while (System.currentTimeMillis() < deadline) {
        HttpRequest req = HttpRequest.newBuilder()
            .uri(URI.create((String) job.get("statusUrl")))
            .GET().build();
        Map<String, Object> data = JSON.readValue(
            HTTP.send(req, HttpResponse.BodyHandlers.ofString()).body(), Map.class);
        if ("finished".equals(data.get("status")))
            return ((Map<?, ?>) data.get("response")).get("body").toString();
        if ("failed".equals(data.get("status")))
            throw new RuntimeException("Job " + job.get("id") + " failed");
        Thread.sleep(5_000);
    }
    throw new RuntimeException("Job " + job.get("id") + " timed out");
}
```

## Structured Data Endpoints

For supported platforms, use structured endpoints instead of parsing raw HTML.

```java
public static String structuredGet(String vertical, Map<String, String> params) throws Exception {
    HttpResponse<String> resp = apiGet("structured/" + vertical, params);
    if (resp.statusCode() != 200)
        throw new RuntimeException("Error " + resp.statusCode() + ": " + resp.body());
    return resp.body();
}

// Google SERP
String serp = structuredGet("google/search", Map.of("query", "best espresso machine"));

// Amazon product
String product = structuredGet("amazon/product", Map.of("asin", "B09V3KXJPB"));

// Walmart search
String items = structuredGet("walmart/search", Map.of("query", "standing desk", "tld", "com"));
```

## Error Handling

`.result()` never tells you the status code, so an invalid key or exhausted credits come back as
an ordinary `String`. When you need to react to errors, use `apiGet` and switch on the status:

```java
public static String safeFetch(String url) throws Exception {
    HttpResponse<String> resp = apiGet("", Map.of("url", url));
    switch (resp.statusCode()) {
        case 200: return resp.body();
        case 401: throw new IllegalStateException("Invalid API key — check your API key");
        case 403: throw new IllegalStateException("The account can't make this request, usually out of credits — see https://dashboard.scraperapi.com/billing (don't retry)");
        case 429: throw new RuntimeException("Concurrency limit — retry with backoff, reduce concurrency or use async");
        case 500: case 503:
            throw new RuntimeException("ScraperAPI could not return the page after retrying for up to 70 seconds (not charged)");
        default: throw new RuntimeException("Request failed with HTTP " + resp.statusCode() + ": " + url);
    }
}
```

`HTTP.send` throws `java.net.http.HttpTimeoutException` if no response arrives within 75 seconds.

Status codes: 200 success, 400 malformed request (fix it, don't retry), 401 invalid key (don't retry), 403 the account can't make this request, usually credits used up, also `max_cost` exceeded or a parameter the plan doesn't include (don't retry), 404 target page not found (charged), 429 concurrency limit, 500 ScraperAPI retried for up to 70 seconds and could not return the page (not charged).

On an error, report the status and a plain reason, then stop. Retrying the same request unchanged is fine for 429 and 500: at most 3 times, with backoff. Do not change parameters after a failure to get a different result.

## Credit Cost Reference

| Request type | Credits |
|---|---|
| Standard `.result()` | 1 |
| `.render(true)` | 10 |
| `.premium(true)` | 10 |
| `.premium(true).render(true)` | 25 |
| `ultra_premium=true` (`apiGet`) | 30 |
| `ultra_premium=true&render=true` (`apiGet`) | 75 |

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

- [Java SDK getting started](https://docs.scraperapi.com/resources/sdks)
- [JavaScript rendering](https://docs.scraperapi.com/javascript-rendering/overview)
- [Premium geolocations](https://docs.scraperapi.com/control-and-optimization/geotargeting/premium-geo)
- [Autoparse / JSON response](https://docs.scraperapi.com/responses-and-formats/output-formats/json-response-autoparse)
- [Callbacks (async)](https://docs.scraperapi.com/asynchronous-api/callbacks-and-api-params)
- [Dashboard & credits](https://dashboard.scraperapi.com/)
