# Home Depot Tools — Detailed Guide

Three MCP tools that return structured data from Home Depot (homedepot.com, US). All return JSON. Each call costs 10 credits.

Parameter names below are the remote (hosted) server's camelCase names. The local server uses snake_case for the same parameters (`search_term`, `item_id`, `sort_by`, `min_price`, `max_price`).

## Tool: `homedepot_search`

Product search results, including each product's item ID.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `searchTerm` | string | One of `searchTerm` / `url` | Keyword to search for (e.g. `"cordless drill"`) |
| `url` | string | One of `searchTerm` / `url` | A Home Depot search (`https://www.homedepot.com/s/...`) or category browse (`https://www.homedepot.com/b/...`) page URL |
| `page` | number | No | Results page number (up to 24 results per page). Only applies with `searchTerm` |
| `sortBy` | enum | No | `"best_seller"`, `"most_popular"`, `"price_low_to_high"`, `"price_high_to_low"`, `"highest_rating"`. Only applies with `searchTerm` |
| `minPrice` | number | No | Minimum price in USD. Only applies with `searchTerm` |
| `maxPrice` | number | No | Maximum price in USD. Only applies with `searchTerm` |

### Best Practices
- With `url`, the `page`, `sortBy` and price filters are ignored: put them in the URL instead.
- Results are localized to a default store. Selecting a specific store or ZIP code is not supported.
- Ranking can change between requests, so deduplicate by item ID when paginating.

---

## Tool: `homedepot_product`

Details for a single product.

### Parameters

Provide one of the three. If several are given, `url` takes priority, then `gtin`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `itemId` | string | Home Depot item ID: the number at the end of a product URL (e.g. `"320326855"`) |
| `gtin` | string | Product barcode (UPC, EAN or GTIN). Must match exactly one product, otherwise the response is "Product not found." |
| `url` | string | A product page URL (`https://www.homedepot.com/p/...`) |

---

## Tool: `homedepot_reviews`

Customer reviews for a product.

### Parameters

Provide one of `itemId`, `gtin` or `url`. If several are given, `url` takes priority, then `gtin`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `itemId` | string | Home Depot item ID. Use it with `page` to read all reviews |
| `gtin` | string | Product barcode. Returns the first 10 reviews only |
| `url` | string | A product page URL (returns the first 10 reviews) or a reviews page URL (`https://www.homedepot.com/p/reviews/x/<itemId>/<page>`, returns that page) |
| `page` | number | Reviews page number (up to 30 reviews per page). Only applies with `itemId` |

### Best Practices
- To page through every review, use `itemId` with `page`.
- Reviews of related products can appear. Each review's `item_id` shows the product it belongs to.

---

## Typical Workflow

1. **Search**: `homedepot_search` with `searchTerm` to find products and their item IDs
2. **Details**: `homedepot_product` with the `itemId`
3. **Reviews**: `homedepot_reviews` with the `itemId` and `page`
