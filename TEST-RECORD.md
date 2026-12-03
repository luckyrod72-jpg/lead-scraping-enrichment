# TEST-RECORD — B7 Lead Scraping & Enrichment

Two manual runs on 2026-12-03 (Eastern): run 1 is the final clean run, and run 2 is the de-dupe proof.

# Run 1: final clean run

- **Date:** 2026-12-03, 15:32:50 Eastern (Make org timezone; Make history: Success, 37 s, 118 operations)
- **Trigger:** Manual "Run once"; the scenario was Inactive before and after the run
- **Input:** Apify Google Maps Scraper (`compass/crawler-google-places`), "coffee shop", Chicago, USA, max 15 places, cost cap $0.50
- **Connections:** Apify (modules 1 and 2, same connection), Google Sheets, Anthropic (one connection). No connections were created or changed.

## Pre-run state

1. Cleared every data row from the test sheet's `Leads` tab.
2. Seeded one row whose `place_id` came from the earlier dev test, labeled `SEED - duplicate place_id test`, with status `seed`. See `sheet-BEFORE-blurred.png`.

## Stage counts

| Stage | Count | Evidence |
|-------|------:|----------|
| Scraped | 15 | Module 2 output: 15 bundles |
| Kept after filter | 15 | Filter "Keep: has id, name and website": 15 passed |
| Duplicates dropped | 0 | Filter "New record only": 15 in, 15 passed |
| Landed (raw) | 15 | Module 4: 15 operations; sheet rows 3–17 |
| Website reachable (route 1) | 14 | Router route 1: 14 |
| Website error (route 2) | 1 | Router route 2: 1 (HTTP 403) |
| Enriched | 8 | Sheet status column |
| No contact found | 6 | Sheet status column |
| Failed | 1 | Sheet status column; note "website returned HTTP 403" |
| Unparseable | 0 | Module 20 (parse error handler): 0 |
| Billing / connection errors | 0 | Run finished without errors |

Reconciliation: 8 + 6 + 1 = 15 landed. 14 reachable = 8 enriched + 6 no_contact_found.

### De-dupe result in run 1

Run 1 dropped no duplicates. The seeded `place_id` came from the dev test and was **not among the 15 places Apify returned**, because Google Maps results for the same search change from run to run. The de-dupe proof was therefore repeated in run 2, below, which Rod approved.

---

# Run 2: de-dupe proof (approved by Rod, 2026-12-03)

- **Date:** 2026-12-03, 15:49:12 Eastern (Make history: Success, 33 s, 95 operations)
- **Trigger:** Manual "Run once"; the scenario was Inactive before and after the run
- **Configuration:** unchanged. Same actor input, $0.50 cap, the same Apify connection on modules 1 and 2, and the same Anthropic connection.

## Pre-run state

1. Cleared the sheet down to one row.
2. Seeded that row with the place_id of the **top-ranked result from run 1** (dataset bundle 1), labeled `SEED - duplicate place_id test (run 2)`, with status `seed`. The place_id column stays visible in the screenshots as evidence. See `sheet-BEFORE-run2-blurred.png`.

## Stage counts

| Stage | Count | Evidence |
|-------|------:|----------|
| Scraped | 15 | Module 2 output: 15 bundles |
| Kept after filter | 13 | Filter "Keep: has id, name and website": 13 passed (2 had no website) |
| **Duplicates dropped** | **1** | De-dupe search (module 3): 13 in. Filter "New record only": 12 passed |
| Landed (raw) | 12 | Module 4: 12 operations; sheet rows 3–14 |
| Website reachable (route 1) | 11 | Router route 1: 11 |
| Website error (route 2) | 1 | Router route 2: 1 (HTTP 403) |
| Enriched | 6 | Sheet status column |
| No contact found | 4 | Sheet status column |
| Failed | 2 | 1 "website returned HTTP 403"; 1 "enrichment output could not be parsed" |
| Unparseable | 1 | Module 20 (parse error handler): 1. The row was marked `failed` with a reason and the run continued. |
| Billing / connection errors | 0 | Run finished without errors |

Reconciliation: 13 kept − 1 duplicate = 12 landed, and 6 + 4 + 2 = 12. The 11 reachable sites = 6 enriched + 4 no_contact_found + 1 unparseable.

## De-dupe proof: shown

- The seeded place_id came back as the top result again. The de-dupe search found it in the sheet, and the "New record only" filter stopped it: 13 records were checked and 12 were added.
- In the sheet after the run, the seed place_id appears **only once**, on the seed row. None of rows 3–14 carries it. See `sheet-AFTER-run2-blurred.png` and the counts on `canvas-run2-dedupe.png`.

## Run 2 observations

- **The parse-error path worked as designed.** One Claude reply could not be parsed as JSON. Module 20 marked that row `failed` with the note "enrichment output could not be parsed" and module 21 let the run continue. Nothing was lost.
- **The obfuscated email recurred.** One enriched row again stored an email with the "@" spelled out as "[at]", exactly as the site wrote it. Normalizing it is listed under production additions in the README.

---

## Observations (both runs)

- Business names, emails and phones in the screenshots are blurred. The place_id column is left visible as de-dupe evidence. No business names appear in this record, the README or the blueprint.

## Artifacts

- `sheet-BEFORE-blurred.png`, `sheet-AFTER-blurred.png`, `canvas.png`: run 1
- `sheet-BEFORE-run2-blurred.png`, `sheet-AFTER-run2-blurred.png`, `canvas-run2-dedupe.png`: run 2, the de-dupe proof
- `B7-lead-scraping-enrichment.blueprint.sanitized.json`: sanitized export. The scenario was not changed between runs, so the export is still current.

## Blueprint integrity

- Sanitized in Make's editor page, then extracted. The SHA-256 of the extracted minified JSON matched the in-page copy (`dde28c42…ab2d37a`), so nothing was lost or altered in transfer.
- Packaged file (pretty-printed) SHA-256: `f01038aa50158244e5d9cd86176a98670659aae5b6af675fb7883a1a26a1f78f`
- Placeholders: `<<APIFY_CONNECTION_ID>>`, `<<GOOGLE_SHEETS_CONNECTION_ID>>`, `<<ANTHROPIC_CONNECTION_ID>>`, `<<CONNECTION_LABEL>>`, `<<SPREADSHEET_ID>>`. The scenario has no webhook, so there was no webhook ID to replace.
