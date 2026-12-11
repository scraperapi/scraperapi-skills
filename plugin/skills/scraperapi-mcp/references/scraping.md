# The `scrape` Tool — Detailed Guide

## Tool: `scrape`

Fetches a public URL and returns its content as HTML, text or markdown. JavaScript rendering and retries are handled by ScraperAPI.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `url` | string | — | **Required.** Target URL |
| `render` | boolean | false | Load the page in a browser so content built with JavaScript is included |
| `countryCode` | string | — | Two-letter country code: return the page as it appears in that country |
| `premium` | boolean | false | Request the page from one of the premium geolocations (incompatible with `ultraPremium`) |
| `ultraPremium` | boolean | false | Set only when the user asks for it (incompatible with `premium` and with custom headers) |
| `deviceType` | enum | — | `"mobile"` or `"desktop"`: return that version of the page |
| `outputFormat` | enum | raw HTML | `"text"`, `"markdown"`, `"html"`, `"csv"`, or `"json"` |
| `autoparse` | boolean | false | Return parsed JSON on supported sites; set `true` for csv/json output |
| `binaryTarget` | boolean | false | Set `true` when the URL points to a binary file (image, PDF); returns it in its native format instead of as text |

## Choosing Parameters

Set parameters on the first call, for the content the user needs. Each one is a content option, not a way to recover from an error.

### `render: true`
- The page is a JavaScript app (React, Vue, Angular, Next.js client-rendered)
- The content is loaded by API calls after the page opens
- A `200` response came back with an empty or skeleton page: the content is missing, so fetch again with `render: true`
- **Cost**: 10 credits instead of 1

### `countryCode`
- Content varies by country (pricing, availability, regulations, language)
- The user wants the page as someone in that country sees it

### `deviceType`
- The site serves different layouts for mobile and desktop
- The user needs the mobile version

### `premium: true`
- The page is needed from a country that is only in the premium geolocations
- **Cost**: 10 credits (25 with `render`)

### `ultraPremium: true`
- Only when the user asks for it
- **Cost**: 30 credits (75 with `render`)
- **Restriction**: cannot be used with `premium` or with custom headers

### `outputFormat`
- `"markdown"` — best for reading content, preserves structure; pass it explicitly
- `"text"` — plain text, no formatting
- `"html"` (same as the default) — raw HTML when you need to parse DOM structure
- `"csv"` / `"json"` — use with `autoparse: true` on supported sites

### `autoparse: true`
- The URL is on a supported site (Amazon, Google, etc.) where ScraperAPI can return parsed data
- Must be `true` when using `csv` or `json` output format

## Errors

A failed call returns an error with the HTTP status. Report the status and a plain reason to the user, then stop. Retrying the same call unchanged is fine for `429` and `500`: at most 3 times, with backoff. Do not change parameters after a failure to get a different result.

| Status | Meaning | Action |
|--------|---------|--------|
| `400` | Malformed request or invalid parameter | Fix the call; do not retry it unchanged |
| `401` | Invalid or missing API key | Do not retry; ask the user to check the key in the server configuration |
| `403` | The account can't make this request: usually credits are used up; also when the plan doesn't include a parameter | Do not retry. Tell the user; for credits, upgrade or enable overages at https://dashboard.scraperapi.com/billing |
| `404` | The target page does not exist (charged) | Do not retry; check the URL |
| `429` | Too many concurrent requests for the plan | Retry the same call with backoff and fewer parallel calls |
| `500` | ScraperAPI retried for up to 70 seconds and could not return the page (not charged) | Retry the same call with backoff, up to 3 times. If it still fails, tell the user the site could not be fetched and stop |

Two results that are not errors:

| Result | Likely cause | What to do |
|--------|--------------|------------|
| `200` with an empty or skeleton page | Content is built with JavaScript | Fetch again with `render: true` |
| Partial content | Page larger than the 50 MB response limit | Fetch specific subpages instead of the root |

## Tips

- Fetch specific documentation pages rather than root URLs — you get focused content and save credits.
- For large sites, use `google_search` to find the exact page first, then fetch it with `scrape`.
- The `markdown` output format preserves headings, links, and lists — ideal for reading documentation.
