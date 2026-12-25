# Changelog

## v2.5.0 — 2026-12-25
- New: Auto search. Hunter runs up to 56 everyday searches by itself (eight lists, from grocery to electronics, plus your own words) and collects the biggest discounts. Zepto's search cannot sort by discount, so Hunter reads the first pages of each search and ranks them itself. It stops when Zepto refuses, and says why.
- New: scan options: one-tap presets (Grocery steals, Biggest discounts, Wider search), discount, price and sort. They are in the scan dialog and on the first screen, for Top discounts, Auto search and Deep scan.
- A typed search now ignores the price filter as well as the minimum discount, unless you choose one for it in the scan dialog.
- The scan dialog keeps its place when you tap an option.
- Fixed: Self-test showed no message. The search box is wider, so its hint is no longer cut off.

## v2.4.0 — 2026-12-25
- The sidebar is gone, so deals use the full width. Filters sit in one row above the deals. Export, self-test and scan details open in a pop-up from the new Tools button.
- A filter list you have open no longer closes while a scan is running.

## v2.3.0 — 2026-12-24
- Fixed: typing a product in the search box now searches Zepto for it. Press Enter or the new Search button. Before, the box only filtered products a scan had already loaded, so it found nothing on a fresh panel.
- Search results show every discount. The minimum-discount filter comes back when you change it or run a normal scan. If Zepto's search returns nothing, Hunter checks every category for the words instead.
- The scan dialog's product box runs the same search, and an empty result says why (blocked, no location, no match).

## Unreleased
- Panel has its own Zepto look: deep purple gradient header, pink buttons, bold text, glossy cards. Light and dark themes both updated; features unchanged.

## v2.0.0 — 2026-11-08
- Fixed (2026-11-09): scheduled Telegram bot is now wired up — new
  `.github/workflows/telegram-bot.yml` runs `bot-v2/` every 30 minutes
  (08:31–00:01 IST) once the `BOT_ENABLED` variable is `true`; dedupe
  (`bot-v2/data/posted.json`) + price history (`bot-v2/data/prices.json`)
  persist through the Actions cache. Dry-run via workflow_dispatch is now
  honoured by the bot: it prints instead of sending and saves no state
  (previously no `DRY_RUN` handling existed at all). A missing session
  cookie now fails the run loudly instead of silently posting nothing.
- Fixed (2026-11-09): install page no longer calls the drag button
  “PriceDrop Hunter” or tells phones to name the bookmark “PriceDrop” —
  both now read “Zepto Deals”, matching the install button and the README.
- Fixed (2026-11-09): install button now reads “Zepto Deals” instead of the generic “PriceDrop Hunter”, so the dragged bookmark is named after this store instead of colliding with every other tool.
- Fixed (2026-11-09): highest-discount items no longer vanish before any filter sees them — string prices ("₹1,999"), discounts as "95%" / 0.95, max-only listings (MRP + discount, no selling price), free (₹0) items, and RSC items with only `sellingPrice` or only MRP + discount now all parse (regression fixtures `fixtures/sample-high-discount.json` + `sample-high-discount-rsc.html`, 8/8 BFF + 3/3 RSC, 100%-off item sorts first); Sorter mode no longer deletes out-of-stock cards from the page it sorts. Same fix mirrored in `bot-v2/`.

### Zepto-Deals

- Fetch layer rewritten: BFF gateway first (`POST bff-gateway.zepto.com/lms/api/v2/get_page`,
  signed headers, `x-without-bearer: true` fixing the 401), Next.js RSC fallback
  (`rsc: 1`, redirect-following) for category and search pages.
- Live category/sub-category discovery from `/pip/all-categories/9277` and each
  category page's tab bar (cached 7 days); Blockbuster Deals pinned at the top.
- Live search added (BFF search up to 4 pages, RSC fallback; multi-keyword:
  phrase first, then per-word search merged and deduped).
- Sorter mode added: reorders products on the Zepto page by discount or price
  (PC dock + mobile FAB), standalone in `src/sorter.js` / `dist/zepto-sorter.user.js`.
- New Telegram bot `bot-v2/` (Node, no dependencies): watches Atta, Oil, Ghee,
  Dals, Rice plus Blockbuster Deals; dedupe + price-history JSON files with
  "Lowest ever" / "Price drop" tags; scheduled one-shot runs via the GitHub
  Actions workflow (`.github/workflows/telegram-bot.yml`, every 30 minutes).
- Blank-results fix: a page of already-seen items no longer ends a category
  scan early; BFF + RSC parsers share one normaliser that never drops a
  product for a missing image or brand.
- Empty-state diagnostics (logged-out / rate-limited / no location /
  category-empty) and an in-browser self-test button.
- JSON export added alongside CSV; depth up to 20 BFF pages per sub-category,
  3 parallel scan workers, de-dupe across pages.
- Regression test `test-results-tab.js` (BFF 6 + RSC 5 = 11 cards) and bot
  price-history test; `node build.js` rebuilds `dist/` (incl. sorter builds).
