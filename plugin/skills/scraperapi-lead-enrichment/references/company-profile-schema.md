# Company Profile Schema

Field definitions and source hints for company research. Use when extracting data and deciding confidence levels.

This profile is about a company. It does not hold personal contact details: no personal email addresses, phone numbers or social profiles of individuals.

## Company Fields

| Field | Source hints | Notes |
|-------|-------------|-------|
| **Company name** | Company website, Wikipedia, press releases | Legal or trading name |
| **Domain** | Official website URL | Strip `www.`; e.g., `example.com` |
| **Description** | Company homepage or About page | One or two sentences, in the company's own terms |
| **Industry / vertical** | Company About page, Wikipedia, news coverage | Most specific label available |
| **Founded year** | Company About page, Wikipedia, press releases | 4-digit year |
| **Headquarters** | Company website, Wikipedia, About page | City + country |
| **Employee count** | Company About or careers page, Wikipedia, news coverage | Range preferred (e.g., "51–200"); note source |
| **Revenue** | Press releases, annual reports, news coverage | Range or exact; note if estimated |
| **Total funding** | Press releases, news articles | USD amount (e.g., "$12.4M") |
| **Latest funding round** | Press releases, news articles | Type (Seed, Series A, …) + amount + date |
| **Key investors** | Press releases, news articles | Up to 5; lead investors first |
| **Technology stack** | Company job postings, public code repositories, engineering blog | Key languages, frameworks, cloud platforms |
| **Leadership** | Company About/Team page, press releases | Name and title only, as the company publishes them. No personal contact details |
| **Hiring signals** | Company careers page | "Actively hiring in [dept]" or "no recent postings found" |
| **Recent news** | `google_news` results, press release pages | Up to 3 headlines with dates; prefer funding, product, or leadership news |
| **Competitors** | News coverage, comparison articles, industry reports | Up to 5; note source |
| **General contact** | Company contact page | The contact page URL and any general company address or switchboard number published there (e.g. `info@`, `sales@`). Not an individual's details |

## Confidence Levels

Append to any field value when presenting:

- **✓** Confirmed — found in 2+ independent sources, or returned by a structured data tool
- **~** Likely — single source with strong contextual support (e.g., the company About page)
- **?** Unverified — a single mention with no supporting context

Example: `Founded: 2014 ✓`

When all high-priority fields (company name, domain, description, industry, headquarters) are confirmed or likely, the research is considered complete.
