---
name: scraperapi-ruby-sdk
description: >
  Best-practices reference for the ScraperAPI Ruby SDK (scraperapi gem).
  Consult whenever the user is writing, debugging, or reviewing Ruby code that calls ScraperAPI.
  Use when user asks: "fetch a web page with Ruby and ScraperAPI", "ScraperAPI Ruby example",
  "how do I use the ScraperAPI gem", "Ruby ScraperAPI render", "ScraperAPI Ruby country_code",
  "ScraperAPI gem sessions", "ScraperAPI Ruby error handling". Covers gem setup, all request
  parameters, error handling by status code, and credit costs.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "💎"
    homepage: https://docs.scraperapi.com/resources/sdks
---

# ScraperAPI — Ruby SDK Best Practices

**Requires:** Ruby >= 2.0, `gem install scraperapi` (or `gem 'scraperapi'` in Gemfile), a ScraperAPI API key.

## Setup

```ruby
require "scraper_api"

client = ScraperAPI::Client.new("YOUR_API_KEY")
```

Replace `YOUR_API_KEY` with your key from https://dashboard.scraperapi.com. Never commit a real key to source control.

## Basic Usage

```ruby
# Simple GET — returns raw HTML string via .raw_body
html = client.get("https://example.com/").raw_body
puts html

# With a single parameter
html = client.get("https://example.com/", render: true).raw_body

# With multiple parameters
html = client.get(
  "https://example.com/",
  render: true,
  country_code: "us"
).raw_body
```

Parameters are passed as keyword arguments after the URL. `.raw_body` extracts the HTML string from the response object.

## Decision Guide

| Situation | Approach |
|-----------|---------|
| Single URL, synchronous | `client.get(url, **params).raw_body` |
| Page loads content via JavaScript | Pass `render: true` |
| Page needed from one of the premium geolocations | Pass `premium: true` |
| The user asks for `ultra_premium` | Pass `ultra_premium: true` |
| Multi-step / paginated flow on same domain | Use `session_number:` |
| 20+ URLs or batch jobs | Use async endpoint via `Net::HTTP` or `Faraday` |
| Supported platform (Amazon, Google, etc.) | Use structured data endpoint directly |

## Parameter Reference

### Rendering

```ruby
# Render JavaScript before returning HTML
# Use when: page is a React/Vue/Angular SPA, or the first response comes back empty/partial content
# Cost: 10 credits per request (instead of 1)
html = client.get("https://example.com/", render: true).raw_body

# Wait for a specific DOM element (requires render: true)
html = client.get(
  "https://example.com/",
  render: true,
  wait_for_selector: ".product-list"
).raw_body
```

Don't add `render: true` by default — try without it first. It increases cost and latency.

### Country and Premium Geolocations

```ruby
# The page as it appears in a specific country — no extra credit cost
html = client.get("https://example.com/", country_code: "gb").raw_body

# Request the page from one of the premium geolocations
# Cost: 10 credits (25 with render: true)
html = client.get("https://example.com/", premium: true).raw_body

# Ultra-premium — set only when the user asks for it
# Cost: 30 credits (75 with render: true)
# Note: incompatible with keep_headers — custom headers are discarded
html = client.get("https://example.com/", ultra_premium: true).raw_body
```

`premium` and `ultra_premium` are mutually exclusive — never pass both.

### Sessions

```ruby
# Keep several requests in one session (same session_number)
# Sessions expire 15 minutes after last use; any integer is a valid session ID
html1 = client.get("https://example.com/page1", session_number: 42).raw_body
html2 = client.get("https://example.com/page2", session_number: 42).raw_body
```

### Headers and Device Type

```ruby
# Forward custom headers to the target site
# Note: keep_headers is ignored when ultra_premium: true
html = client.get(
  "https://example.com/",
  keep_headers: true
  # Pass additional headers via the underlying request object as needed
).raw_body

# Emulate a mobile or desktop browser user-agent
html = client.get("https://example.com/", device_type: "mobile").raw_body
```

### Autoparse

```ruby
# Return structured JSON instead of HTML for supported sites
# Use for Amazon, Google, and other supported platforms when you want clean data
json_result = client.get("https://amazon.com/dp/B09V3KXJPB", autoparse: true).raw_body
```

## Async Jobs (for Batches)

The SDK is synchronous — each `client.get` blocks until the response arrives (up to 70 seconds).
For 20+ URLs, submit async jobs via the REST endpoint.

```ruby
require "net/http"
require "json"

API_KEY = "YOUR_API_KEY"

def submit_job(url, api_params = {})
  uri = URI("https://async.scraperapi.com/jobs")
  payload = { apiKey: API_KEY, url: url, apiParams: api_params }
  response = Net::HTTP.post(uri, payload.to_json, "Content-Type" => "application/json")
  JSON.parse(response.body) # { "id" => "...", "statusUrl" => "..." }
end

def poll_job(job, max_wait: 120, interval: 5)
  deadline = Time.now + max_wait
  while Time.now < deadline
    uri = URI(job["statusUrl"])
    data = JSON.parse(Net::HTTP.get(uri))
    return data.dig("response", "body") if data["status"] == "finished"
    raise "Job #{job['id']} failed" if data["status"] == "failed"
    sleep interval
  end
  raise "Job #{job['id']} timed out"
end

# Submit all URLs, then collect results
urls = ["https://example.com/page1", "https://example.com/page2"]
jobs = urls.map { |u| submit_job(u) }
results = jobs.map { |j| poll_job(j) }
```

## Structured Data Endpoints

For supported platforms, use structured endpoints to get clean JSON without parsing HTML.

```ruby
require "net/http"
require "json"

def structured_get(vertical, params = {})
  query = URI.encode_www_form({ api_key: API_KEY }.merge(params))
  uri = URI("https://api.scraperapi.com/structured/#{vertical}?#{query}")
  response = Net::HTTP.get_response(uri)
  raise "Error #{response.code}" unless response.is_a?(Net::HTTPSuccess)
  JSON.parse(response.body)
end

# Google SERP
results = structured_get("google/search", { query: "best espresso machine" })

# Amazon product details
product = structured_get("amazon/product", { asin: "B09V3KXJPB" })

# eBay search
listings = structured_get("ebay/search", { query: "mechanical keyboard" })
```

## Error Handling

The SDK raises exceptions on HTTP errors. Check the status code to determine the right action.

```ruby
def safe_fetch(client, url, params = {})
  client.get(url, **params).raw_body
rescue => e
  status = e.respond_to?(:response) ? e.response&.code&.to_i : nil
  case status
  when 401 then raise "Invalid API key — check your API key"
  when 403 then raise "The account can't make this request, usually out of credits — see https://dashboard.scraperapi.com/billing (don't retry)"
  when 429 then raise "Rate limit hit — reduce concurrency or switch to async"
  when 500, 503 then raise "ScraperAPI could not return the page after retrying for up to 70 seconds (not charged)"
  else raise
  end
end
```

Status codes: 200 success, 400 malformed request (fix it, don't retry), 401 invalid key (don't retry), 403 the account can't make this request, usually credits used up, also `max_cost` exceeded or a parameter the plan doesn't include (don't retry), 404 target page not found (charged), 429 concurrency limit, 500 ScraperAPI retried for up to 70 seconds and could not return the page (not charged).

On an error, report the status and a plain reason, then stop. Retrying the same request unchanged is fine for 429 and 500: at most 3 times, with backoff. Do not change parameters after a failure to get a different result.

## Credit Cost Reference

| Request type | Credits |
|---|---|
| Standard | 1 |
| `render: true` | 10 |
| `premium: true` | 10 |
| `premium: true, render: true` | 25 |
| `ultra_premium: true` | 30 |
| `ultra_premium: true, render: true` | 75 |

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

- [Ruby SDK getting started](https://docs.scraperapi.com/resources/sdks)
- [JavaScript rendering](https://docs.scraperapi.com/javascript-rendering/overview)
- [Sessions](https://docs.scraperapi.com/control-and-optimization/sticky-sessions)
- [API status codes](https://docs.scraperapi.com/responses-and-formats/api-status-codes)
- [Dashboard & credits](https://dashboard.scraperapi.com/)
