# Xgo Crypto Watch — Demo — v1.2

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
- **Top movers (24h, demo)** — top 3 gainers (DOGE +8.2%, SOL +5.6%,
  BTC +2.4%) and top 3 losers (MORPHO −3.1%, LINK −2.2%, ADA −1.4%),
  computed live from the demo dataset.
- **Watchlist — 8 demo coins (AUD)** — BTC, ETH, SOL, XRP, LINK, ADA,
  DOGE, MORPHO, with price, 24h and 7d change, demo market cap, and a
  small 7-day trend sparkline (original inline SVG, generated in JS).
- **Search / filter / sort** — search by name or symbol (try `morpho`
  or `SOL`), filter by All / Gainers / Losers / My watchlist, sort by
  market cap, price, 24h change, or name. A "Showing N of 8 demo
  coins" count updates live, with an empty state for no matches.
- **Watchlist add/remove** — star any coin to add it to your
  watchlist, star again to remove it. Defaults: BTC, ETH, MORPHO.
  Saved in the browser's local storage (falls back to the defaults if
  storage is unavailable).
- **Simulated live-style ticks** — prices jitter by up to ±0.4% every
  3 seconds and the table, movers, portfolio and sparklines all update.
  A Pause/Resume ticks button stops and restarts the simulation, and a
  "Last simulated tick" time is shown.

## Honest limits

- **Demo data only. No live price feed, no CoinGecko connection, no
  real trading, no real money.** Every price, market cap, change and
  portfolio figure is invented example data generated in your browser.
- The simulated ticks are random jitter, not market movement.
- Nothing here is financial advice. Do not make real investment
  decisions from this demo. For real prices, use a trusted, reputable
  source.

## Files

- `index.html` — the whole app (HTML, CSS, JavaScript)
- `README.md` — this file


## Changelog
- v1.2 (13 Dec 2026): Peak Performance upgrade — coin and portfolio rows are built once and updated in place on ticks (price/change cells + sparkline polyline points only, no full table + 8-sparkline rebuild every 3 s); one cached Intl.NumberFormat replaces a fresh toLocaleString per cell per render; movers re-render only when their order actually changes; search debounced 150 ms (was a full re-render per keystroke); all DOM refs cached at init; tick timer stops while the tab is hidden and resumes on return; cards use content-visibility to skip off-screen paint. All features, demo log (capped 8, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): 2027-spec polish — glassy rounded cards with soft shadows, tighter header with version and SVG icon, tabular numbers, 44px touch targets and focus-visible outlines, responsive layout, reduced-motion support, and a capped (8) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging simulated ticks, pause/resume and watchlist adds/removes. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published.

## Testing

- `node --check` on the extracted script: pass (no syntax errors)
- Re-tested after v1.1 (13 Dec 2026): 21/21 pass, 0 errors — including demo-log start/cap/clear, tick logging, search/filter, pause toggle and watchlist star.
- Re-tested after v1.2 Peak Performance upgrade (13 Dec 2026): 17/17 pass, 0 errors — including in-place tick updates (same 8 rows), debounced search (morpho → 1 row, no-match empty state), gainers 5 / losers 3 filters, star + watchlist persistence, sort, pause toggle and demo-log cap.
- jsdom functional tests: **39/39 pass, 0 errors** — page loads with
  demo-only / no-live-feed / no-real-money labelling and no fetch/XHR,
  8 coin rows render (BTC A$142,850.00, MORPHO A$1.92, DOGE +8.2%,
  8 sparklines), top gainers order DOGE → SOL → BTC and top losers
  starting with Morpho −3.1%, portfolio totals A$825.51 / +A$66.53 /
  +8.8% with 4 holding rows, search narrows to 1 row for `morpho` and
  shows the empty state for no match, Gainers filter 5 rows / Losers
  3 rows / All 8 rows, default watchlist BTC/ETH/MORPHO, star adds and
  removes SOL with the watchlist filter following, sorts put DOGE
  first by 24h change and by cheapest price and BTC first by market
  cap, `tick()` jitters the BTC price within ±0.4% and updates the
  last-tick time, and the Pause/Resume button toggles its label.

Suggested price if listed on Gumroad: US$19, in line with Joel's
affordable catalogue. Suggested GitHub repo (private, after approval):
`Xgo-Crypto-Watch`.

Nothing has been published to GitHub or Gumroad.
