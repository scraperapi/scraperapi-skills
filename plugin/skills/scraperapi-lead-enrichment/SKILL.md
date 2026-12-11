---
name: scraperapi-lead-enrichment
description: >
  Use this skill whenever the user wants to research one company and build a structured company
  profile. Trigger on: "research this company", "enrich this lead with company data", "build a
  company profile for X", "what does [company] do and how big is it", "find funding and tech stack
  for [domain]", "qualify this account". Accepts a company name, a domain, or a company page URL.
  Searches Google and fetches public pages through the ScraperAPI MCP server, then builds a
  company profile: description, industry, founded year, HQ, employee count, revenue, funding,
  investors, tech stack, leadership, hiring, news, and competitors. It researches companies, not
  individuals, and does not look up personal contact details. It works on one company at a time:
  for a whole market, category or competitor landscape, use scraperapi-market-research.

  Note: Transmits user-supplied queries, URLs, and content to ScraperAPI.
metadata:
  openclaw:
    requires:
      env:
        - SCRAPERAPI_API_KEY
    emoji: "🧲"
    homepage: https://docs.scraperapi.com/
---

# Lead Enrichment — Company Research

Given a company name, domain, or company page URL, search the web and fetch relevant public pages with ScraperAPI, then synthesize everything into a structured company profile.

**You — Claude — execute the API calls** using the ScraperAPI MCP tools. Do not generate code for the user; run the searches yourself and report findings as you go.

**Scope: companies only.** This skill does not look up individuals. Do not search for, collect or infer a person's email address, phone number or social profiles, and do not fetch social network profile pages. If the user's seed is a person's name or a personal email address, say so and ask which company to research; for a work email, use only its domain as the company seed.

---

## Phase 1 — Analyze the Seed

Before running any searches, state clearly what you already know and what you're looking for. Categorize the seed:

| Seed type | Information gaps to fill |
|-----------|--------------------------|
| Company name | Website, description, size, funding, news |
| Domain / website | Company name, description, size, funding, news |
| Company page URL (its own site, Wikipedia, a press release) | Fetch directly; then fill remaining gaps |

Announce before searching: *"Starting with: [what I have]. Will search for: [what's missing]."*

---

## Phase 2 — Discovery Searches

Run searches by *what you're looking for*, not by which site to target. Google will surface whatever public sources exist: the company website, Wikipedia, news, press releases, directories. Collect all promising URLs from `organic_results[].link` and carry them into Phase 3.

**Search tool:** Call the ScraperAPI MCP server's `google_search` tool (its full name carries a setup-specific prefix) with `query`, `num: 10`, and `countryCode: "us"`. Read snippets carefully — they often contain the data you need without an extra fetch.

### 2a. Company name or domain as seed

1. **Company overview**
   Query: `"COMPANY_NAME"`
   Surfaces: official website, Wikipedia, news coverage, public company listings.

2. **Financials and size**
   Query: `"COMPANY_NAME"+funding+revenue+employees`
   Surfaces: news articles, press releases, annual reports.

3. **Products and competitors**
   Query: `"COMPANY_NAME"+alternatives+competitors`
   Surfaces: comparison articles, industry coverage.

4. **Recent news**
   Call `google_news` with `query: "COMPANY_NAME"` and `timePeriod: "1M"`.
   Extract `articles[].title`, `articles[].date`, `articles[].link`. Keep the 3 most recent.

### 2b. Direct URL as seed

Skip Phase 2 — go directly to Phase 3 with the provided URL, then come back to 2a for the gaps that remain.

---

## Phase 3 — Fetch Source Pages

From the URLs collected in Phase 2, select the most information-dense sources to fetch. Don't fetch everything — pick based on the gaps remaining in the profile and the expected yield of each source.

### 3a. Source evaluation guide

| Source type | Typical yield |
|-------------|--------------|
| Company website (`/`, `/about`, `/contact`, `/team`) | Description, address, general contact, leadership, tech signals |
| Company careers page | Hiring signals, tech stack requirements, team growth |
| Wikipedia (`en.wikipedia.org/wiki/...`) | Founded year, public financials, acquisitions, history |
| News article / press release | Funding amounts, investors, product launches, leadership changes |
| Public code repositories of the company | Tech stack, open source projects, activity |
| Comparison or industry article | Product category, competitors |

Costs: a standard fetch is 1 credit on most sites (some cost 10), and `render: true` costs 10. Searches aren't free either: each `google_search` or `google_news` call costs 25 credits, so a typical run of 4 searches is 100 credits before any page fetch ([credit costs](https://docs.scraperapi.com/getting-started/quick-start/credits-and-requests-costs)).

### 3b. Fetch pages

For each selected URL, call `scrape` with the options the page needs:

- **Standard HTML page** (news, Wikipedia, most company sites): `url`, `outputFormat: "markdown"`
- **Page that builds its content with JavaScript** (single-page apps): `url`, `outputFormat: "markdown"`, `render: true`

For a company website, fetch the homepage, `/about` and `/contact` as three separate calls — they frequently contain different data. Extract every relevant field before moving to the next URL.

---

## Phase 4 — Synthesize

Fill in the company profile from all gathered data. For each field:
- Mark **✓** if confirmed in 2+ independent sources or from a structured data tool
- Mark **~** if found in one source with supporting context
- Mark **?** if a single unverified mention
- Leave blank (`—`) if not found after reasonable search

See `references/company-profile-schema.md` for field definitions.

Use the template in `assets/company-profile-template.md` to present the output.

---

## Phase 5 — Gap Report

After the profile, list any high-priority fields still empty and explain briefly why they weren't found. Suggest one concrete follow-up per gap, for example:
- Revenue not found → "The company is private and publishes no figures; check its latest press releases or annual report"
- Funding not found → "No funding announcements surfaced; the company may be bootstrapped or pre-launch"
- Employee count not found → "Check the company's careers or About page for a team size statement"
- Tech stack not found → "No job postings or public repositories found; ask the company directly"

---

## Stop Conditions

Stop searching when any of the following is true:
- All high-priority fields are filled (company name, domain, description, industry, headquarters)
- You have made **8 or more tool calls** without finding new data
- 3 or more consecutive tool calls returned errors or empty results

Do not loop past these limits. Announce when you've hit a stop condition.

---

## Error Handling

| Result | What to do |
|--------|-----------|
| Tool call returns an error with an HTTP status | Note the status and a plain reason, skip that URL, and continue with the remaining sources. For `429` or `500` you may retry the same call unchanged once, after a pause. Do not change parameters to get a different result. |
| `401` or `403` | Stop the run and tell the user: the key is invalid, or the account can't make the request (usually credits are used up). |
| "No results" or empty `organic_results` | Try one rephrased query. Count it as one call. |
| `200` with an empty or skeleton page | The content is built with JavaScript: fetch once more with `render: true`. |

Count failed tool calls against the 8-call stop condition, and list the skipped URLs with their status in the gap report.
