# Lead Scraping & Enrichment

A Make automation that builds a clean prospect list: it pulls local-business listings from Google Maps, drops any business already on the list, and fills in the contact details each business publishes on its own website.

## The problem it solves

Building a prospect list by hand is hours of copy-paste. Bought lists are stale, padded, and shared with every competitor. And a list that isn't de-duplicated wastes outreach on businesses already contacted — or contacts the same business twice.

## What it does

- A Maps search (market, category, and a hard spend cap per run) pulls the listings.
- Each record is checked against the sheet by its unique place ID. Businesses already listed are dropped — re-running the same search never creates a duplicate.
- For every genuinely new business, the system visits its website and the AI extracts only the contact details actually published there — email, phone, contact page — plus a normalized category and a one-line summary. Nothing is guessed or filled in from outside sources.
- Every row ends in an honest state: enriched, no contact found, or failed — with the reason written on the row. Nothing disappears silently.

This is a deliberately generic demonstration build, tested on coffee shops in Chicago with a $0.50 spend cap per run.

## Evidence it works

Two final runs (December 3, 2026), documented in `TEST-RECORD.md` with the canvas and before/after sheet screenshots in this repo:

- **Run 1:** 15 businesses scraped → 8 enriched with contact details, 6 with no contact published, 1 failed (site refused the fetch, marked with its reason).
- **Run 2:** the sheet was seeded with one already-listed business on purpose. The scrape found it again — and the de-dupe step dropped it instead of writing it twice. Of the 12 new rows: 6 enriched, 4 no contact found, 2 failed with reasons.
- In both runs, every landed row ended in a final status, with no billing or connection errors.

## Stack

Make · Apify (Google Maps Scraper) · Google Sheets · Anthropic Claude

## What a client version looks like

Your market and your categories, with enriched rows handed off to your CRM instead of a sheet, spend caps and error alerts watched, and — before any scraped contact is used — the list scrubbed against do-not-call rules and basic email-compliance practice. The pattern scales; the public version stays generic on purpose.

---

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
