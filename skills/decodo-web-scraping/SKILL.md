---
name: decodo-web-scraping
description: Scrape web pages (Markdown or HTML), take page screenshots, run web searches, map website URLs, or crawl sites with the Decodo CLI. Trigger this when the user says 'decodo', 'decodo scrape', 'decodo search', or asks to scrape, map, crawl, or screenshot a URL or run a SERP search with Decodo.
---

# Decodo Web Search, Fetch, and Screenshots

Use the Decodo CLI (`decodo` or `npx -y @decodo/cli`) to run web searches, fetch web pages as Markdown or HTML, capture rendered screenshots, map a website's URLs, and crawl scoped sections of a site without managing proxies, headless browsers, or anti-bot logic.

## When to Use

Use this skill for:

- Fetching web pages as Markdown or HTML when they are JS-heavy, geo-restricted, rate-limited, or behind anti-bot/CAPTCHA walls.
- Retrying after a plain fetch returns 403, 429, an empty body, or a CAPTCHA challenge.
- Capturing a rendered PNG screenshot of a webpage.
- Running web searches and extracting structured SERP results (Google or Bing).
- Mapping a website's page URLs or crawling a scoped section of a site.

Skip Decodo when a normal web search or unblocked public page fetch already works cleanly.

## Setup and Authentication

Each new chat starts with a fresh, unauthenticated sandbox, and the API key is never stored in this skill.

1. First check whether the CLI is already authenticated in the current chat:

```bash
"$HOME/.npm-global/bin/decodo" whoami 2>/dev/null || npx -y @decodo/cli whoami
```

2. If `whoami` exits with `0`, proceed directly to the requested command.
3. If `whoami` exits with `3` (or auth is missing) and the user has not provided their key in this chat yet, **ask the user to provide their Decodo API key** (from `https://dashboard.decodo.com/web-data/playground`) so you can authenticate for this chat session. Do not retry in a loop.
4. Once the user provides the key, install or use the CLI and authenticate non-interactively (never run bare `decodo setup`, which opens an interactive prompt):

```bash
mkdir -p "$HOME/.npm-global" && npm config set prefix "$HOME/.npm-global" && npm install -g @decodo/cli
"$HOME/.npm-global/bin/decodo" setup --token '<api-key>'
# Or pass per-command with zero install:
DECODO_AUTH_TOKEN='<api-key>' npx -y @decodo/cli <command>
```

Never print, echo, commit, or hard-code the API key in source files or responses. Never read `~/.config/decodo/config.json` to inspect the key.

## Web Search Commands

Use `decodo search` for fast parsed JSON results (returns `search_results` or `organic`, plus `top_stories` and `people_also_ask`):

```bash
decodo search "best web scraping api" | jq -r '(.search_results // .organic)[].link'
decodo search "query" --geo DE --locale de-DE --page 2
```

`decodo search` only supports `--geo`, `--locale`, and `--page` (no `--engine`, `--limit`, or `--parse`). When you need a specific search engine or its full structured SERP, use the dedicated search targets:

```bash
decodo google-search "query" --parse | jq -r '.results.results.organic[].title'
decodo bing-search "query" --parse
```

## Web Fetch, Scraping, and Screenshots

Use `decodo scrape` for clean Markdown by default:

```bash
decodo scrape https://example.com
decodo scrape https://example.com --country US
```

Use `decodo universal` when you need JavaScript rendering (`--headless html`), raw or JS-rendered HTML (`--no-markdown`), or geo-targeting (`--geo`):

```bash
decodo universal https://example.com --markdown --headless html
decodo universal https://example.com --no-markdown
decodo universal https://example.com --no-markdown --headless html
decodo universal https://example.de --markdown --headless html --geo "Germany"
decodo universal https://ip.decodo.com/json --no-markdown | jq -r '.proxy.ip'
```

For rendered page screenshots, use `decodo screenshot` (PNGs always write to a file, never stdout; `-o` sets the path, otherwise it defaults to `<host>.png`):

```bash
decodo screenshot https://example.com -o shot.png
```

### Handling Empty or Blocked Fetches

JavaScript rendering is off by default, and a blocked or unrendered page can still exit with code `0`. Always check the content, not just the exit code.

Follow this retry order and stop as soon as you get the real page:

1. Plain `decodo scrape <url>` (or start directly with `--headless html` on app-like JS sites).
2. Retry once with `decodo universal <url> --markdown --headless html` (or `--no-markdown --headless html` for HTML) if output is empty, under ~200 visible characters, raw HTML when Markdown was expected, a block/CAPTCHA/cookie wall, exit `4` ("no content"), or exit `7` ("not able to scrape the target").
3. Add `--geo "<country>"` only for country domains (e.g., `.de`, `.pl`, `.co.uk`) or when `--headless html` alone still fails.
4. Retry the same call once more after a few seconds; if it still fails, report the page as unreadable.

## Mapping and Crawling Sites

Map first to discover a website's URLs cheaply without fetching page bodies:

```bash
decodo map https://docs.example.com --limit 200 -o urls.txt
decodo map https://example.com --select-paths "^/docs/" --exclude-paths "^/docs/legacy/" --limit 100
```

Always scope crawls with `--limit` and path regex filters (`--select-paths`, `--exclude-paths`, or `--max-depth`), and always write crawl output to a file with `-o` (`--content-format markdown` or `html`):

```bash
decodo crawl https://docs.example.com --select-paths "^/docs/" --limit 20 --content-format markdown --wait -o pages.ndjson
```

For larger crawls, run async and collect later:

```bash
id=$(decodo crawl https://docs.example.com --select-paths "^/docs/" --limit 50)
decodo crawl status "$id"
decodo crawl results "$id" --wait --progress -o pages.ndjson
decodo crawl cancel "$id"
```

Never dump `pages.ndjson` into context with `cat` or `head -n`. Slice it with `jq`:

```bash
wc -l pages.ndjson
jq -r '[.status, .url] | @tsv' pages.ndjson | head -50
jq -r 'select(.url | test("/pricing")) | .content' pages.ndjson | head -c 4000
```

## Output Filtering and Exit Codes

Pipe JSON responses directly to `jq` (inspect shape with `jq 'keys'` first) so context stays small. stdout is clean data; logs and errors go to stderr.

| Exit code | Meaning | Action |
| --- | --- | --- |
| 0 | Success | Verify content is not empty, raw HTML, or a block page |
| 1 | Generic error | Read stderr |
| 2 | Usage error | Check `decodo <command> --help` |
| 3 | Auth error | Key missing/invalid or free plan inactive; stop and ask user to check `https://dashboard.decodo.com` |
| 4 | Validation or empty page | Fix bad flag, or retry with `--headless html` if stderr says no content |
| 5 | Rate limited | Back off and retry |
| 6 | Timeout | Retry with backoff |
| 7 | Network/server error or JS needed | Retry with `--headless html` if stderr says unable to scrape target; otherwise retry with backoff |
