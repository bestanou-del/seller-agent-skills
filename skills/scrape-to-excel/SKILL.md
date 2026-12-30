---
name: scrape-to-excel
description: Turn public web pages into a clean Excel workbook. Use when the user asks to scrape, extract, or collect data from a website into Excel/CSV — e.g. "scrape this catalog", "extract all products with prices and image links", "make an Excel list from this site", "اجبد ليا هاد الموقع فـExcel", "extrais ce catalogue dans Excel". Covers product catalogs, price lists, directories, and listing pages with pagination.
---

# Scrape to Excel

Build a scraper that collects **public** data from a website the user names, and saves it as an organized Excel workbook the user can actually use: one row per item, clean columns, working links.

## Guardrails (check before writing any code)

1. **Check the site's rules first.** Read `robots.txt` and the site's terms of use. If they disallow scraping the target pages or the data (for example a disallowed storage path for images), say so plainly, name the exact rule, and offer a reduced scope (metadata and links only) or a permission request instead. Do not proceed with the disallowed part.
2. **Never bypass access controls.** No paywalls, logins, CAPTCHAs, rate limits, or anti-bot protections. If data requires an account or payment, stop and tell the user; only the user may sign in with their own account, and only for data they are entitled to access.
3. **No personal data.** Do not collect people's names, emails, phone numbers, addresses, or private messages. If a page mixes product data with personal data, collect only the product fields.
4. **Be polite to the server.** One request at a time or a small delay (about 1 second), a clear stop on HTTP 403/429, checkpoint/resume so a rerun does not refetch everything, and no hammering retries.
5. **Links vs. copies.** Prefer saving URLs (product links, image links) over downloading and redistributing the site's content. Download images or full descriptions only when the license/terms clearly allow it or the user has permission.

## Inputs to ask (before coding)

Ask only what is missing; do not interrogate:

- **Target URL(s)** and what one "item" is (product, listing, article…).
- **Fields per item**: title, price, category, product URL, all image URLs, description, rating, stock… Mark which are must-have.
- **Scope**: first page only (test), a fixed number of pages, or everything until the end.
- **Output**: file name and location; one sheet or separate sheets (e.g. `Products` + `Images`).
- **User's setup**: operating system, Python available or not, comfort level (step-by-step guidance vs. ready-to-run script).

## Workflow

1. **Inspect before scraping.** Fetch one listing page and one detail page. Identify the repeating card structure, where each field lives (title link, price text, cover image, category), and how pagination works (next link, page numbers, infinite scroll). Report what you found in plain words.
2. **Validate on a sample.** Write a small test script for the first page (or first 5–12 items) that prints every field. Run it or have the user run it, and check the output together. Fix missing fields by capturing each field independently, so one missing field never drops the whole item.
3. **Test detail pages separately.** If fields live on detail pages (e.g. all gallery images), test one item with a known count and verify the script returns exactly that many, deduplicated.
4. **Write the full script** with:
   - Pagination that stops cleanly: no items on a page, a repeated page, or HTTP 404 after page 1.
   - Checkpoint/resume (save progress to a JSON file; skip already-fetched items on rerun).
   - A delay between requests and a hard stop on 403/429 with a clear message.
   - Progress prints the user can follow (`Page 3/37 — 36 products so far`).
   - Deduplication by product URL.
5. **Build the workbook** with `openpyxl` (or CSV if the user prefers):
   - `Products` sheet: one row per item, columns in the order the user asked, header row frozen, filters on, sensible column widths, prices as numbers with currency noted, URLs as clickable hyperlinks.
   - `Images` sheet (when image links are collected): one row per image with product title, product URL, image URL, and position.
   - A short `README` sheet or note: source URL, date collected, item count, fields, and known gaps.
6. **Verify and report.** State exact counts (items saved, image links saved, pages visited), list any items with missing fields, and spot-check 3 random rows against the live site. Never claim "everything" if uniqueness or completeness was not verified — say what was actually checked.
7. **Hand over.** Give the exact file path, how to rerun the script, and what to change for a different site (selectors are site-specific; say so).

## Output format

- The Excel file at the agreed path, plus a short summary message: source, date, counts, missing-field items, and next step (e.g. "open the file and check the Products sheet").
- If guiding a beginner on their own computer: one step at a time, exact on-screen wording copied verbatim, explain what each command is for, and check their output/screenshot before the next step.

## Quality checks

- [ ] Sample run matched the live page field by field.
- [ ] No duplicate items; counts add up (pages × items per page, minus known gaps).
- [ ] Prices are numbers, not text; currency is explicit.
- [ ] Every URL opens the right item; image links are deduplicated per item.
- [ ] Missing fields are reported, not silently blank.
- [ ] Script stops politely on 403/429 and can resume without refetching.

## Never do

- Never scrape behind a login, paywall, or CAPTCHA, and never help evade bot detection.
- Never collect personal data or private messages.
- Never copy full copyrighted descriptions or download a site's image library for redistribution without clear permission.
- Never put collected data, credentials, or `.env` files in a public repository.
