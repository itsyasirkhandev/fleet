---
name: brightdata-mcp
description: Search the web, fetch pages, and scrape structured site data with Bright Data. Use whenever the user asks to scrape, crawl, fetch URLs, or search via Bright Data, or says 'bright data', 'brightdata', or '@Brightdata Mcp'.
---

# Bright Data MCP

Route web search, page fetching, and structured scraping tasks across the 9 enabled Bright Data MCP tools while minimizing credit usage and avoiding calls to disabled browser or dataset tools.

## Enabled Tools (9 Total)

Only use these 9 tools. Browser automation (`scraping_browser_*`), marketplace dataset tools, and `business_search` are disabled in this setup.

- Search: `search_engine`, `search_engine_batch`
- Page fetch: `web_fetch`, `scrape_batch`
- Pre-built scrapers: `search_scrapers`, `get_scraper_details`, `run_scraper`, `get_scraper_progress`, `get_scraper_results`

## Steps

### 1. Pick the Fastest, Cheapest Path First

Check this table before touching pre-built scrapers—search and page fetch cost 1 credit per request and return in seconds.

| Need | Tool |
| --- | --- |
| Single web search | `search_engine` |
| 2–5 web searches in parallel | `search_engine_batch` |
| One public page as Markdown, text, HTML, or `ld_json` | `web_fetch` |
| 2–5 public pages in parallel | `scrape_batch` |
| Structured records on a major site (Amazon, LinkedIn, YouTube, Instagram, TikTok, Zillow, etc.) or static fetch blocked | `search_scrapers` → `get_scraper_details` → `run_scraper` |

### 2. Search Efficiently

- Always pass an explicit 2-letter ISO `country` code (such as `"us"`, `"gb"`, `"pk"`).
- Prefer `engine="google"` over default `"bing"` when accuracy or `"hour"` / `"month"` time filters matter (Bing only supports `day`, `week`, `year`, and `any`, and default Bing without a country can return off-topic, wrong-region results).
- Batch 2–5 queries with `search_engine_batch` instead of making sequential `search_engine` calls.

### 3. Fetch Pages and Handle Truncation

- Keep `format="markdown"` (default) for reading articles and docs. Use `format="ld_json"` for schema.org metadata (price, rating, author), `format="text"` for plain text, or `format="html"` only when markup inspection is needed.
- `web_fetch` cuts responses over 40,000 characters, and `scrape_batch` shares a 40,000-character cap across all URLs. If a result includes a `next` field with `snapshot_id` and `start`, call `web_fetch` again with the same `url`, `snapshot_id`, and `start` offset to read the remainder at no extra cost.
- `web_fetch` and `scrape_batch` do not execute JavaScript. If a page returns an empty shell or blocks static fetch, check `search_scrapers` for a matching site scraper; if none exists, explain to the user that browser rendering is disabled in the current MCP configuration.

### 4. Run Pre-Built Scrapers in Strict Order

Never guess `dataset_id`, method names, or input payload keys. Follow this exact sequence:

1. Call `search_scrapers(query="<site or data type>")` to find the `dataset_id` and `collection_methods`.
2. Call `get_scraper_details(dataset_id=..., method=...)` using the exact method string returned (some method names are intentionally misspelled; copy verbatim).
3. Build the `input` array directly from `sample_input` and `input_fields`, then call `run_scraper`.
4. If `run_scraper` takes over 45 seconds and returns a `snapshot_id` with `status: "running"`, poll `get_scraper_progress(snapshot_id=...)` until status is `"ready"`, then retrieve records with `get_scraper_results(snapshot_id=...)`.

### 5. Protect Credits & Set Expectations

- **Warn before slow or multi-record runs:** Before starting a `discover_by_*` run or large multi-URL scraper job, tell the user up front that it may take longer and bills per returned record.
- **Public data only:** Do not attempt to scrape login-walled, private, or paywalled targets.
- For `discover_by_*` scraper methods, set `limit_per_input` conservatively (5–10) unless the user explicitly asks for a larger count.
- Prefer `collect_by_url` over `discover_by_*` when you already have exact target URLs, since it returns 1 record per input.
- Do not blindly retry failed calls that return account, billing, or permission errors; surface the exact error to the user immediately.

## Gotchas

- **Default Bing without a country code** can return unrelated, wrong-region results; always pass `country` and prefer `engine="google"` when accuracy matters.
- **Verify `site:domain.com` hits** by fetching the page before relying on them, since `site:` searches can produce false positives on similarly named entities.
- `scrape_batch` splits a 40,000-character limit across all URLs in the batch. For long pages where full text matters, call `web_fetch` individually or follow up with `snapshot_id` pagination.
- Passing `time_range="month"` or `"hour"` with `engine="bing"` fails or behaves unexpectedly because Bing only accepts `day`, `week`, `year`, and `any`.
- Skipping `get_scraper_details` before `run_scraper` commonly causes schema validation errors or failed inputs.
- Never assume `scraping_browser_*`, `business_search`, or `query_dataset` are available; they are intentionally excluded from this 9-tool profile.
