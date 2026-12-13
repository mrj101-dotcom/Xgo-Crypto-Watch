# Xgo Crypto Watch — Demo — v100.0

An original demo crypto watchlist dashboard, single-file HTML, in the
same dark style as the Xgo Exchange demo and the Xgo Threat Intel
Dashboard. Original design and copy — no branding, logos, assets, or
text copied from any exchange or price site.

Open `index.html` in a browser. Single file, no accounts, no keys, no
network calls, works offline.

## What it does

- **Demo portfolio** — total value, cost basis, profit/loss ($ and %),
  and a per-holding breakdown. Demo holdings only: BTC 0.00110608,
  MORPHO 28.0775, ETH 0.05, SOL 1.5, with invented buy prices.
  At the shipped demo prices the portfolio is worth **A$825.51**
  against a **A$758.99** cost basis: **+A$66.53 (+8.8%)**.
- **Portfolio allocation (demo)** — a bar per holding showing its
  share of total demo value (SOL ~43%, ETH ~31%, BTC ~19%,
  MORPHO ~7%), updating live with the simulated ticks.
- **Market overview (demo)** — total demo market cap (A$3.90T),
  BTC dominance (~72.1%) and the best 24h performer (DOGE +8.2%),
  computed live from the demo dataset.
- **Top movers (24h, demo)** — top 3 gainers (DOGE +8.2%, SOL +5.6%,
  BTC +2.4%) and top 3 losers (MORPHO −3.1%, LINK −2.2%, ADA −1.4%),
  computed live from the demo dataset.
- **Watchlist — 8 demo coins (AUD)** — BTC, ETH, SOL, XRP, LINK, ADA,
  DOGE, MORPHO, with price, 24h and 7d change, demo market cap,
  demo 24h volume (BTC A$3.8B, MORPHO A$2.4M), and a small 7-day
  trend sparkline (original inline SVG, generated in JS).
- **Coin detail panel** — tap (or click) any coin row to open its
  detail: price, 24h/7d change, market cap, 24h volume, 24h range
  taken from the demo spark data, and a large 7-day sparkline, plus
  its own watchlist toggle. Close with the Close button or Esc.
- **Demo price alerts** — set an above/below price target for any
  coin from its detail panel. Alerts are checked against the
  simulated ticks, fire once, are logged in the demo log, and can be
  removed from the detail panel or the alerts list. Saved in the
  browser's local storage; nothing is sent anywhere.
- **Demo scenarios** — Bull run, Crash and Flat day buttons apply an
  invented shift to the demo prices so the portfolio, movers,
  allocation and alerts can be seen reacting; Reset demo prices
  restores the shipped demo values exactly.
- **Search / filter / sort** — search by name or symbol (try `morpho`
  or `SOL`), filter by All / Gainers / Losers / My watchlist, sort by
  market cap, price, 24h change, 7d change, or name. A "Showing N of
  8 demo coins" count updates live, with an empty state for no matches.
- **Watchlist add/remove** — star any coin to add it to your
  watchlist, star again to remove it (also from the detail panel).
  Defaults: BTC, ETH, MORPHO. Saved in the browser's local storage
  (falls back to the defaults if storage is unavailable).
- **CSV export (demo data)** — export the watchlist or the portfolio
  as a CSV download, for the demo figures only.
- **Light / dark theme** — a theme toggle in the header switches the
  whole page between the dark default and a light theme; the choice
  is saved in local storage.
- **Simulated live-style ticks** — prices jitter by up to ±0.4% every
  3 seconds and the table, movers, portfolio, allocation, market
  overview and sparklines all update. A Pause/Resume ticks button
  stops and restarts the simulation, and a "Last simulated tick"
  time is shown.
- **Keyboard shortcuts** — `/` focuses search, `P` pauses or resumes
  simulated ticks, `Esc` closes the coin detail panel.

## Honest limits

- **Demo data only. No live price feed, no CoinGecko connection, no
  real trading, no real money.** Every price, market cap, volume,
  change and portfolio figure is invented example data generated in
  your browser.
- The simulated ticks are random jitter, not market movement, and the
  scenarios and alerts act on invented prices only.
- Nothing here is financial advice. Do not make real investment
  decisions from this demo. For real prices, use a trusted, reputable
  source.

## Files

- `index.html` — the whole app (HTML, CSS, JavaScript)
- `README.md` — this file


## Changelog

### Milestone — v2.0 Coin detail (13 Dec 2026)
- Tap/click any coin row to open a detail panel: price, 24h/7d
  change, market cap, 24h volume, 24h range from the demo spark data,
  a large 7-day sparkline, and a watchlist toggle in the panel.
  Closes with the Close button or Esc.

### Milestone — v3.0 Demo scenarios (13 Dec 2026)
- Bull run / Crash / Flat day buttons apply an invented shift to the
  demo prices (logged in the demo log), and Reset demo prices restores
  the shipped values exactly, so the portfolio, movers, allocation
  and alerts can be seen reacting.

### Milestone — v5.0 Demo price alerts (13 Dec 2026)
- Above/below price targets per coin, set from the detail panel,
  checked against simulated ticks, firing once and logged in the demo
  log, removable from the panel or the alerts list, and saved in
  local storage.

### Milestone — v10.0 Portfolio allocation & market overview (13 Dec 2026)
- Allocation bars under the portfolio table (share of total demo
  value per holding, live with ticks) and a Market overview row:
  total demo market cap, BTC dominance and best 24h performer.

### Milestone — v25.0 CSV export & reset (13 Dec 2026)
- Export watchlist CSV and Export portfolio CSV buttons (demo data
  only, downloaded as a file); the reset from v3.0 is grouped here as
  the demo-data control set.

### Milestone — v50.0 Theme & phone layout (13 Dec 2026)
- Light/dark theme toggle in the header, saved in local storage, with
  the whole palette driven by CSS variables. Phone layout: both
  tables sit in horizontal-scroll wrappers so a 375px phone scrolls
  instead of squashing, movers collapse to one column under 640px,
  and a small-phone breakpoint tightens the heading, brand and
  allocation rows.

### Milestone — v100.0 Accessibility & polish (13 Dec 2026)
- 24h volume column on the watchlist (with its own one-decimal
  formatter, e.g. MORPHO A$2.4M); sort by 7d change; keyboard
  shortcuts (`/` search, `P` pause/resume, `Esc` close detail);
  `aria-live="polite"` on the coin count; footer documents the
  shortcuts; version bumped to v100.0 in the header and footer.
  All features, demo log (capped 8, "Demo log · simulated entries
  only") and honest limits unchanged; no price change; nothing
  published.

### Earlier
- v1.2 (13 Dec 2026): Peak Performance upgrade — coin and portfolio rows are built once and updated in place on ticks (price/change cells + sparkline polyline points only, no full table + 8-sparkline rebuild every 3 s); one cached Intl.NumberFormat replaces a fresh toLocaleString per cell per render; movers re-render only when their order actually changes; search debounced 150 ms (was a full re-render per keystroke); all DOM refs cached at init; tick timer stops while the tab is hidden and resumes on return; cards use content-visibility to skip off-screen paint. All features, demo log (capped 8, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): 2027-spec polish — glassy rounded cards with soft shadows, tighter header with version and SVG icon, tabular numbers, 44px touch targets and focus-visible outlines, responsive layout, reduced-motion support, and a capped (8) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging simulated ticks, pause/resume and watchlist adds/removes. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published.

## Testing

- `node --check` on the extracted script: pass (no syntax errors)
- Re-tested after v1.1 (13 Dec 2026): 21/21 pass, 0 errors — including demo-log start/cap/clear, tick logging, search/filter, pause toggle and watchlist star.
- Re-tested after v1.2 Peak Performance upgrade (13 Dec 2026): 17/17 pass, 0 errors — including in-place tick updates (same 8 rows), debounced search (morpho → 1 row, no-match empty state), gainers 5 / losers 3 filters, star + watchlist persistence, sort, pause toggle and demo-log cap.
- jsdom functional tests: **99/99 pass, 0 errors** (13 Dec 2026, v100.0) — page loads with v100.0 in header and footer and demo-only / no-live-feed / no-real-money labelling and no fetch/XHR or external scripts, 8 coin rows render (BTC A$142,850.00, MORPHO A$1.92, DOGE +8.2%, 8 sparklines, volume BTC A$3.8B / MORPHO A$2.4M), top gainers order DOGE → SOL → BTC and top losers starting with Morpho −3.1%, portfolio totals A$825.51 / +A$66.53 / +8.8% with 4 holding rows and cost basis A$758.99, allocation bars for 4 holdings summing to ~100% (SOL largest), market overview A$3.90T total cap / 72.1% BTC dominance / Dogecoin best at +8.2%, search narrows to 1 row for `morpho` and shows the empty state for no match, Gainers filter 5 rows / Losers 3 rows / All 8 rows, default watchlist BTC/ETH/MORPHO, star adds and removes SOL with the watchlist filter following and localStorage persistence, sorts put DOGE first by 24h and 7d change and by cheapest price, Bitcoin first by name and by market cap, `tick()` jitters the BTC price within ±0.4% and updates the last-tick time, Pause/Resume button toggles its label and paused state, demo log starts and caps at 8 and clears, detail panel opens for BTC (volume, 24h range, big sparkline, alert form) and by row click for ETH and closes with Esc, alerts set/remove/save/fire-on-tick with the fired alert logged, Bull run raises and Crash lowers BTC with Reset restoring A$142,850.00 exactly, watchlist CSV (header + 8 rows) and portfolio CSV (header + 4 rows, MORPHO row included), light theme applies and persists in localStorage and returns to dark, `/` focuses search and `P` toggles pause, and both tables sit in horizontal-scroll wrappers with the 375px-friendly breakpoints in place.

Suggested price if listed on Gumroad: US$19, in line with Joel's
affordable catalogue. Suggested GitHub repo (private, after approval):
`Xgo-Crypto-Watch`.

Nothing has been published to GitHub, Google Drive or Gumroad.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
