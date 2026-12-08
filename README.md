# TradeScope 0.5.3 (connection diagnostics)

Browser-based charting workspace for manual technical analysis. No broker execution, automated trading, Buy/Sell signals or copy trading.

## Included
- Binance spot USDT market catalog (loaded dynamically from `exchangeInfo`).
- Binance REST klines, 24-hour ticker snapshot and kline WebSocket updates.
- Candlesticks and base-asset traded volume histogram.
- Timeframes, 1/2/4 chart layouts, selected indicators, horizontal levels, trend lines, Fibonacci retracement, Undo/Redo drawing history (toolbar and Ctrl/Cmd+Z, Ctrl/Cmd+Y), price alerts and CSV export.
- Browser-local workspace persistence, installable PWA shell and an in-app Binance REST/WebSocket diagnostic check.

## Data truth and scope
- Only Binance spot symbols are supported by the current data adapter. The catalog is not all crypto assets, all exchanges, or derivatives.
- The application does not currently connect US equities (NASDAQ/NYSE) or Tel Aviv Stock Exchange (TASE).
- The app must show LIVE only after the Binance WebSocket handshake succeeds. REST history/snapshots alone are not a live stream.
- Binance public endpoints may be unavailable or rate-limited in some regions/networks. A WebSocket reconnect is attempted with capped exponential backoff.
- Volume is the volume field returned by Binance spot klines, denominated in the candle's base asset (not quote-currency turnover).
- VWAP currently resets by UTC day but is calculated only over candles loaded into the chart; if the loaded history begins mid-session, the first partial day's VWAP is incomplete.
- Indicator calculations are charting aids; validate formulas and settings before relying on them for research.
- Drawings, alerts and preferences are local to this browser/device. No cloud synchronization exists.

## Known limitations (not yet implemented)
- Drawing selection, drag-to-move and deletion of an individual drawing (only whole-symbol clear is available).
- Robust independent live streams for secondary charts.
- US equities and TASE data adapters, symbol master/search, licensing/entitlements and delayed/live labels.
- Server-side persistence, account sync, data-provider abstraction and automated browser test suite.

## Run / publish
Serve this directory over HTTPS or localhost. For GitHub Pages, put `index.html`, `manifest.webmanifest`, `sw.js` and `icon.svg` directly in the published root. The Lightweight Charts library is loaded from a CDN, so the chart requires internet access even if the shell is cached for offline launch.
