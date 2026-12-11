# ScraperAPI Plugin for Claude Code

## Overview

ScraperAPI's official Claude Code plugin — a growing library of agent skills that cover the full ScraperAPI surface: onboarding, product primitives, SDK best practices, command-line and workflow tooling, and end-to-end data pipelines.

- **Onboarding & product routing** — `scraperapi-agent-onboarding` decides which ScraperAPI product fits the job.
- **Product primitives** — first-class skills for the [Standard API](https://docs.scraperapi.com/), [Async Jobs](https://docs.scraperapi.com/asynchronous-api/overview), [Crawler](https://docs.scraperapi.com/scraperapi-crawler-v2.0/introduction), [DataPipeline](https://docs.scraperapi.com/data-pipeline/what-is-datapipeline), and [MCP](plugin/skills/scraperapi-mcp/SKILL.md) tools.
- **SDK best practices** — language-specific guides for Python, Node.js, Ruby, PHP, and Java.
- **Tools** — official ScraperAPI [CLI](plugin/skills/scraperapi-cli/SKILL.md), [n8n](https://n8n.io/integrations/scraperapi/) community node and [Zapier](https://zapier.com/apps/scraperapi/integrations) integration.
- **Workflows** — opinionated, ready-to-run recipes: extraction scripts, company research, autonomous research, market research, SEO audits, SERP intelligence, and price monitoring.

[Learn more about agent skills](https://agentskills.io/).

Writing ScraperAPI code with an AI agent? Point it at [`llms.txt`](llms.txt), the reference for endpoints, parameters, costs and errors.

---

## Quick Start

### 1. Get an API key

Sign up at the [ScraperAPI dashboard](https://dashboard.scraperapi.com) and copy your key.

### 2. Install the plugin

The plugin ships with ScraperAPI's [hosted MCP server](https://mcp.scraperapi.com/mcp) so all 35 MCP tools become available to the agent. In Claude Code, the plugin asks for your API key when you enable it and stores it securely.

**Claude Code community marketplace:**

```
/plugin marketplace add scraperapi/scraperapi-skills
/plugin install scraperapi@scraperapi-skills
```


**Claude Plugin Hub:**

```bash
export SCRAPERAPI_API_KEY="your-key-here"
npx claudepluginhub scraperapi/scraperapi-skills --plugin scraperapi
```

**OpenClaw (from [ClawHub](https://clawhub.ai)):**

```bash
export SCRAPERAPI_API_KEY="your-key-here"
openclaw plugins install clawhub:@scraperapitech/scraperapi-skills
```


Once installed, the skills load automatically — start an agent session and try one of the [Usage](#usage) prompts below.

---

## Skills

| Skill | Description |
|-------|-------------|
| **[`scraperapi-agent-onboarding`](plugin/skills/scraperapi-agent-onboarding/SKILL.md)** | Entry point for agents and developers new to ScraperAPI. Read first when integrating ScraperAPI into an agent or app, picking the right product, or obtaining an API key. |
| **[`scraperapi-mcp`](plugin/skills/scraperapi-mcp/SKILL.md)** | Teaches Claude how to optimally use the ScraperAPI MCP tools — tool selection, parameter tuning, credit minimization, large-output handling. Includes ready-to-use recipes. |
| **[`scraperapi-async`](plugin/skills/scraperapi-async/SKILL.md)** | Async Jobs API: submit fetch jobs in the background, retrieve results via polling or webhook, including batch jobs up to 50,000 URLs. |
| **[`scraperapi-crawler`](plugin/skills/scraperapi-crawler/SKILL.md)** | Crawler product: crawl an entire site or section by following links automatically when target URLs aren't known up front. |
| **[`scraperapi-datapipeline`](plugin/skills/scraperapi-datapipeline/SKILL.md)** | DataPipeline: managed, scheduled data collection projects that run automatically and deliver results via webhook or dashboard download. |
| **[`scraperapi-python-sdk`](plugin/skills/scraperapi-python-sdk/SKILL.md)** | Best-practices reference for the Python SDK (`scraperapi-sdk`): client setup, request parameters, async batches, structured data, error handling. |
| **[`scraperapi-nodejs-sdk`](plugin/skills/scraperapi-nodejs-sdk/SKILL.md)** | Best-practices reference for the Node.js / TypeScript SDK (`scraperapi-sdk`): CommonJS and ESM, async/await, POST/PUT, account info, error handling. |
| **[`scraperapi-ruby-sdk`](plugin/skills/scraperapi-ruby-sdk/SKILL.md)** | Best-practices reference for the Ruby SDK (`scraperapi` gem): gem setup, all parameters, sessions, status-code error handling. |
| **[`scraperapi-php-sdk`](plugin/skills/scraperapi-php-sdk/SKILL.md)** | Best-practices reference for the PHP SDK (`scraperapi/sdk` Composer package): setup, all parameters, POST requests, error handling. |
| **[`scraperapi-java-sdk`](plugin/skills/scraperapi-java-sdk/SKILL.md)** | Best-practices reference for the Java SDK (`com.scraperapi:sdk`): fluent builder API, request parameters, async jobs, structured data. |
| **[`scraperapi-cli`](plugin/skills/scraperapi-cli/SKILL.md)** | Use the official `sapi` command-line tool from shells, pipelines, cron, and CI. Covers install, auth, every command, JSON / piping behaviour, and common recipes. |
| **[`scraperapi-n8n`](plugin/skills/scraperapi-n8n/SKILL.md)** | Generate n8n workflows that use the official ScraperAPI community node (`n8n-nodes-scraperapi-official`). Produces importable workflow JSON or step-by-step build guides. |
| **[`scraperapi-zapier`](plugin/skills/scraperapi-zapier/SKILL.md)** | Guide users to build Zaps with the official ScraperAPI Zapier integration: add web page data, SERP data, or e-commerce data to a Zapier workflow. |
| **[`scraperapi-scraper-builder`](plugin/skills/scraperapi-scraper-builder/SKILL.md)** | Build a runnable extraction script end-to-end: picks structured endpoint vs raw HTML, JavaScript rendering, country view, sync vs async, then generates a complete Python or Node.js script with bounded retries, pagination, and credit estimation. |
| **[`scraperapi-lead-enrichment`](plugin/skills/scraperapi-lead-enrichment/SKILL.md)** | Research one company from its name, domain or page URL and produce a structured company profile: description, size, funding, tech stack, news and competitors. |
| **[`scraperapi-research-agent`](plugin/skills/scraperapi-research-agent/SKILL.md)** | Autonomous research agent: takes a question, uses ScraperAPI to search and fetch relevant pages, uploads content as file artifacts to the Anthropic Files API, then feeds everything to Claude for a cited markdown report. |
| **[`scraperapi-market-research`](plugin/skills/scraperapi-market-research/SKILL.md)** | Market research from live web data: consumer sentiment, demand and trend signals, price and category structure, and competitive landscape — for product, pricing, positioning, or investment decisions. |
| **[`scraperapi-seo-audit`](plugin/skills/scraperapi-seo-audit/SKILL.md)** | Comprehensive SEO audit using live SERPs and on-page analysis: keyword rankings, titles/meta/headings/schema, content gaps, indexation, and prioritized recommendations. Runs out of the box via the bundled MCP tools. |
| **[`scraperapi-serp-intelligence`](plugin/skills/scraperapi-serp-intelligence/SKILL.md)** | SERP landscape analysis for SEO strategy: AI Overview presence and attribution, SERP feature composition, query intent, competitor visibility, and where rankings translate to traffic. |
| **[`scraperapi-price-monitoring`](plugin/skills/scraperapi-price-monitoring/SKILL.md)** | Track product prices from ASINs, URLs, or product queries (Amazon, Walmart, Google Shopping). Detects increases, decreases, restocks, and out-of-stock transitions against an optional baseline. |


## Usage

Each skill triggers from natural-language prompts in Claude Code. A few starting points:

```markdown
# Onboarding
"I'm building an agent that needs web data — how do I use ScraperAPI?"

# Product primitives
"Submit these 5,000 URLs as a ScraperAPI async batch and call me back at https://my-app/cb"
"Crawl example.com and list every product URL"
"Set up a DataPipeline project that looks up these ASINs every morning"

# CLI
"Use sapi to fetch https://httpbin.org/html as markdown and save it to a file"
"Write a cron line that runs sapi structured amazon product on this ASIN daily"

# SDKs
"Write a Python script that fetches this URL as it appears in Germany and retries on 429"
"Show me the Node.js SDK call to autoparse Amazon product pages"

# Workflows
"Build me a script that extracts title, price, and stock from this e-commerce site"
"Research this company: example.com — what it does, size, funding, and tech stack"
"Research the top Python data validation libraries and give me a cited report"
"Investigate how competitors are pricing their SaaS plans — read their pricing pages and summarise"
```

Each skill's `SKILL.md` documents its full set of trigger phrases and behaviour.

---

## Data and external services

The plugin sends data only to the services below, and only when you ask Claude to use a skill that needs them.

| Service | Used by | What it receives |
|---------|---------|------------------|
| ScraperAPI hosted MCP server (`mcp.scraperapi.com`) | The bundled MCP server, and the skills that call its tools | Your API key (from the plugin's sensitive setting), plus the URLs, search queries and parameters you ask Claude to fetch |
| ScraperAPI APIs (`api.`, `async.`, `crawler.`, `datapipeline.scraperapi.com`) | Code written with the SDK, CLI, async, crawler, DataPipeline and scraper-builder skills. That code runs in your own project. | The same: your API key, and the URLs, queries and parameters |
| Anthropic Files API (via the `anthropic` Python SDK) | The `scraperapi-research-agent` script | Fetched page content, uploaded as documents that Claude cites in the report |
| Webhook URLs you configure | Optional result delivery for async jobs, Crawler and DataPipeline | Job results |
| n8n and Zapier | Workflows built with the `scraperapi-n8n` and `scraperapi-zapier` skills | Whatever your workflow sends, when you run it on that platform |

---

## Project Structure

```
.
├── .claude-plugin/
│   └── marketplace.json         # Claude Code marketplace listing
├── openclaw.plugin.json         # OpenClaw / ClawHub plugin manifest
├── package.json                 # scoped package name for ClawHub publishing
├── plugin/                      # the Claude Code plugin
│   ├── .claude-plugin/plugin.json  # Claude Code plugin manifest
│   ├── .mcp.json                # hosted MCP server config
│   ├── assets/                  # plugin icon
│   └── skills/
│       ├── scraperapi-agent-onboarding/
│       ├── scraperapi-async/
│       ├── scraperapi-cli/
│       ├── scraperapi-crawler/
│       ├── scraperapi-datapipeline/
│       ├── scraperapi-java-sdk/
│       ├── scraperapi-lead-enrichment/
│       ├── scraperapi-market-research/
│       ├── scraperapi-mcp/
│       │   ├── SKILL.md
│       │   ├── references/          # per-tool deep dives
│       │   └── recipes/             # end-to-end workflows
│       ├── scraperapi-n8n/
│       ├── scraperapi-nodejs-sdk/
│       ├── scraperapi-php-sdk/
│       ├── scraperapi-price-monitoring/
│       ├── scraperapi-python-sdk/
│       ├── scraperapi-research-agent/
│       │   ├── SKILL.md
│       │   ├── references/          # research-agent-script.md — the script to save and run
│       │   └── assets/              # report_template.md
│       ├── scraperapi-ruby-sdk/
│       ├── scraperapi-scraper-builder/
│       ├── scraperapi-seo-audit/
│       ├── scraperapi-serp-intelligence/
│       └── scraperapi-zapier/
├── LICENSE
└── README.md
```

Each `plugin/skills/<name>/SKILL.md` is self-contained — frontmatter declares trigger conditions and required environment, the body teaches Claude how to do the job.

---