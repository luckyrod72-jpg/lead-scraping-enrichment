# B7 — Lead Scraping & Enrichment (Make)

## What it does

Pulls local-business listings from Google Maps via an Apify actor, drops any business already in the sheet (matched on `place_id`), lands each new business as a raw row in Google Sheets, fetches the business's own website, has Claude extract publicly listed contact details (email, phone, contact page) plus a normalized category and a one-line summary, and writes those fields back to the same row. Rows whose website fails are marked `failed` with a reason, so nothing disappears silently.

Test configuration: search "coffee shop", location "Chicago, USA", up to 15 places per run, Apify cost cap $0.50 per run.

## How it works, module by module

| # | Module | What it does |
|---|--------|--------------|
| 1 | Apify: Run an Actor | Runs the Google Maps Scraper actor (`compass/crawler-google-places`) synchronously. Input: search string, location, `maxCrawledPlacesPerSearch: 15`, no reviews/images/contact scraping. `maxTotalChargeUsd: 0.5` caps the spend per run. |
| 2 | Apify: Get Dataset Items | Reads the run's default dataset (clean JSON, limit 25). Must use the same Apify connection as module 1, since the run's results belong to that account. |
| — | Filter "Keep: has id, name and website" | Passes only records that have a `placeId`, a `title` and a `website`. |
| 3 | Google Sheets: Search Rows | De-dupe lookup: searches column A (`place_id`) for the record's `placeId`, limit 1. |
| — | Filter "New record only" | Continues only when the search returned 0 rows, so known businesses are dropped. |
| 4 | Google Sheets: Add a Row | Lands the raw row: place_id, name, category, address, listed phone, website, maps URL, `scraped_at`, `status = raw`. |
| 5 | HTTP: Make a request | GET on the business website (20 s timeout, follows redirects). Error handler: module 13 marks the row `failed` / "website unreachable", then module 14 (Ignore) lets the run continue. |
| 6 | Router | Route 1: HTTP status < 400. Route 2: HTTP status >= 400. |
| 7 | Text parser: HTML to text | Converts the page HTML to plain text. |
| 8 | JSON: Create JSON | Builds the prompt payload: name, listed category, website, and up to 12,000 characters of site text. |
| 9 | Anthropic Claude: Make an API call | `POST /v1/messages`, model `claude-sonnet-5-5`, max 400 tokens. The system prompt allows only details written in the site text (never guessed) and returns JSON with `email`, `phone`, `contact_page`, `category`, `summary`. |
| 10 | JSON: Parse JSON | Parses Claude's reply (strips stray code fences). Error handler: module 20 marks the row `failed` / "enrichment output could not be parsed", then module 21 (Ignore). |
| 11 | Google Sheets: Update a Row | Writes the enriched fields back to the row from module 4. Sets status `enriched` if an email or phone was found, otherwise `no_contact_found`. |
| 12 | Google Sheets: Update a Row (route 2) | Marks the row `failed` with note "website returned HTTP <code>". |

### Sheet layout (tab `Leads`)

`place_id | name | category | address | listed_phone | website | maps_url | scraped_at | status | email | site_phone | contact_page | category_normalized | summary | enriched_at | note`

Status values: `raw` → `enriched` / `no_contact_found` / `failed`.

## What it takes to run it

Import `B7-lead-scraping-enrichment.blueprint.sanitized.json` into Make, then replace the placeholders:

| Placeholder | Replace with |
|-------------|--------------|
| `<<APIFY_CONNECTION_ID>>` | Your Apify connection (modules 1 **and** 2: the same one) |
| `<<GOOGLE_SHEETS_CONNECTION_ID>>` | Your Google Sheets connection (modules 3, 4, 11, 12, 13, 20) |
| `<<ANTHROPIC_CONNECTION_ID>>` | Your Anthropic connection (module 9) |
| `<<CONNECTION_LABEL>>` | Set automatically when you pick the connection |
| `<<SPREADSHEET_ID>>` | Your Google Sheet with a `Leads` tab and the header row above |

You need:
- An Apify account with credit (each run is capped at $0.50 in module 1).
- A Google Sheet with the header row above, in a `Leads` tab.
- An Anthropic API connection in Make.

Change the search string, location and `maxCrawledPlacesPerSearch` in module 1's input JSON to target a different market. Keep `maxCrawledPlacesPerSearch` at or under module 2's limit (25), or raise that limit too.

## Final runs (2026-12-03)

| Stage | Run 1: clean run | Run 2: de-dupe proof |
|-------|-----------------:|---------------------:|
| Scraped (Apify dataset items) | 15 | 15 |
| Kept after filter (has id, name, website) | 15 | 13 |
| Duplicates dropped (place_id already in sheet) | 0 | **1** |
| Landed as raw rows | 15 | 12 |
| Enriched | 8 | 6 |
| No contact found | 6 | 4 |
| Failed (marked with reason) | 1 (HTTP 403) | 2 (1 HTTP 403, 1 unparseable) |
| Unparseable Claude output | 0 | 1 |

In both runs, every landed row ended in a terminal status, and neither run had billing or connection errors.

In run 2, the sheet was seeded with one already-used place_id. The scrape returned it again, and the de-dupe step dropped it, so it was not written twice. Run 1's seed came from the dev test and wasn't in that run's results, so nothing was dropped. See `TEST-RECORD.md` for the conditions and evidence.

The earlier dev test (same day) kept 12 records: 8 enriched, 2 no_contact_found and 2 failed (HTTP 404/403).

## Timezone note

Make's organization timezone is **Eastern**. Run times in Make history and the `scraped_at` / `enriched_at` stamps written by `formatDate(now; ...)` read in Eastern time. This is expected, not a bug.

## What a production version adds

- **Asynchronous Apify runs.** Start the actor without waiting and trigger the rest of the scenario from Apify's run-succeeded webhook. This avoids the synchronous 300 s timeout on larger searches.
- **Pagination.** Loop module 2 over offset/limit so runs above 25 places are not cut off.
- **Data-store de-dupe.** Key a Make data store on `place_id` instead of searching the sheet row by row. This is faster and does not slow down as the sheet grows.
- **Contact normalization.** Convert obfuscated emails (an "@" spelled out as "[at]") to standard form, normalize phones to E.164, and validate emails (syntax and MX) before marking a row `enriched`.
- **Polite fetching.** Check robots.txt, add per-domain rate limiting, and retry once on 5xx or timeout before marking a row `failed`.
- **Outreach compliance.** Before any scraped contact is used for outreach, scrub phones against the DNC list and keep CAN-SPAM basics (identification, opt-out) in every email sequence.
- **Hand-off and alerts.** Push enriched rows to the CRM, and alert on run errors and on Apify spend.
- **Scheduling.** Activate the schedule only after the steps above, with an Apify spend cap per day as well as per run.

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
