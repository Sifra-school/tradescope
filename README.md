# TradeScope 0.9.0

Browser-based charting workspace for manual technical analysis. No broker execution, automated trading, Buy/Sell signals or copy trading.

## Included
- Binance spot USDT market catalog (loaded dynamically from `exchangeInfo`).
- Binance REST klines, 24-hour ticker snapshot and kline WebSocket updates.
- Candlesticks and base-asset traded volume histogram.
- Timeframes, 1/2/4 chart layouts, selected indicators, horizontal levels, trend lines, Fibonacci retracement, Undo/Redo drawing history (toolbar and Ctrl/Cmd+Z, Ctrl/Cmd+Y), price alerts and CSV export.
- Browser-local workspace persistence, installable PWA shell and an in-app Binance REST/WebSocket diagnostic check.

## Data truth and scope
- Only Binance spot symbols are supported by the current data adapter. The catalog is not all crypto assets, all exchanges, or derivatives.
- US equities: Alpaca free plan (IEX only). Tel Aviv Stock Exchange (TASE) is not connected yet: EODHD does not allow browser (CORS) requests, a small proxy is required.
- The app must show LIVE only after the Binance WebSocket handshake succeeds. REST history/snapshots alone are not a live stream.
- Binance public endpoints may be unavailable or rate-limited in some regions/networks. A WebSocket reconnect is attempted with capped exponential backoff.
- Volume is the volume field returned by Binance spot klines, denominated in the candle's base asset (not quote-currency turnover).
- VWAP currently resets by UTC day but is calculated only over candles loaded into the chart; if the loaded history begins mid-session, the first partial day's VWAP is incomplete.
- Indicator calculations are charting aids; validate formulas and settings before relying on them for research.
- Drawings, alerts and preferences are local to this browser/device. No cloud synchronization exists.

## Known limitations (not yet implemented)
- Robust independent live streams for secondary charts.
- US equities and TASE data adapters, symbol master/search, licensing/entitlements and delayed/live labels.
- Server-side persistence, account sync, data-provider abstraction and automated browser test suite.

## Changes in 0.9.0
- Long / Short position tools: entry, stop and target zones with % and risk/reward; handles move entry, stop, target and the right edge. Manual drawing aid only, no orders and no signals.
- Fixed Range Volume Profile: volume by price over a chosen time range (30 bins, up/down split, POC, 70% value area). Volume of each candle is spread evenly across its high-low range (approximation from candles, not tick data).
- Long history: scrolling left loads older candles (Binance `endTime`, Alpaca `end`) in pages of 1000.
- Ctrl/⌘ + drag on an object copies it; Ctrl+C / Ctrl+V copy and paste (also to another ticker).

## Changes in 0.8.0 (TradingView-style drawing)
- New drawing engine on a canvas layer above the chart: the shape is visible and follows the cursor from the first point (press-drag-release, or click-move-click).
- Tools (left toolbar): trend line, ray, extended line, horizontal line, horizontal ray, vertical line, rectangle, Fibonacci retracement, ruler (price/% /bars, temporary).
- Magnet (snap to candle O/H/L/C), "keep tool" lock, per-object colour, width and dash, price labels on the axis, handles to reshape, drag to move, Delete/Esc.
- Points can be placed in the empty area to the right of the last candle (future).
- Touch: drawing and dragging work on phones (page does not scroll while drawing).
- Undo/Redo (Ctrl+Z / Ctrl+Y) for add, move, restyle, delete, clear.

## Changes in 0.7.0 (US stocks via Alpaca)
- "Акции" tab: US stocks (NASDAQ/NYSE) through Alpaca Market Data, free Basic plan, `feed=iex`.
- History: Alpaca bars (split-adjusted), up to 1000 bars per timeframe. Live: Alpaca IEX WebSocket trades update the last candle.
- Data truth: IEX is a single exchange — real trades in real time, but only part of total US volume. Status shows "Alpaca IEX · LIVE", never full-market LIVE. Volume is IEX volume.
- Free plan allows one WebSocket connection per account: a second tab/device shows an explicit message.
- Ticker search from Alpaca assets list (NASDAQ, NYSE, ARCA, AMEX, BATS).
- Keys are entered in "Источники данных" and stored only in this browser's localStorage; they are never in the repository.
- Daily/weekly/monthly live updates only modify the last loaded candle.

## Changes in 0.6.1
- Fixed: clicking a pair in the side list did nothing (no handler).
- Favorites: ☆ next to the ticker adds/removes it; the side list is your favorites, saved in this browser.
- Mobile: the indicators/drawing toolbar is one horizontally scrollable row.

## Changes in 0.6.0 (drawing tools)
- Fixed: trend lines and Fibonacci could never be completed in 0.5.x (second click was unreachable) and trend data used `price` instead of `value`.
- Click a drawing to select it (highlighted blue); drag to move; drag a trend/Fibonacci endpoint to reshape.
- Delete selected object with the toolbar button or Delete/Backspace; Esc cancels drawing mode / selection.
- Undo/Redo covers add, move and delete. Markup is saved per ticker in this browser and restored on reload.
- Drawings are rendered separately from indicators, so live ticks no longer redraw them.

## Changes in 0.5.4
- Fixed: the chart never loaded data in 0.5.3 (main chart header lost its `chartTitle`/`chartHint` ids after layout rebuild, causing a TypeError before candles were drawn).
- Fixed: CSV export joined rows with a literal `\n` instead of a newline.
- Fixed: secondary charts (2/4 layouts) now show volume.
- Fixed: indicators/oscillators are no longer rebuilt on every WebSocket tick (throttled to once per 2 s, immediately on a new candle).
- Fixed: "Object is disposed" errors from stale resize observers after layout changes.
- Added `sw.js` (network-first app shell cache; market data is never cached), PNG icons for Android install.
- Lightweight Charts 4.2.2 is now bundled in `lib/` (Apache 2.0, see `lib/LICENSE-lightweight-charts.txt`) instead of a CDN.

## Run / publish
Serve this directory over HTTPS or localhost. Published with GitHub Pages from the `main` branch root. Previous versions are kept as git tags (`v0.5.3`, `v0.5.4`, ...).
