# NoobChart-demo
Fast, local-first multi-broker trading terminal &amp; charting platform (macOS + Web) with bar replay, drawing sync, and real-time market feeds.



# NoobChart

A fast, local-first multi-broker charting and trading terminal for **macOS (Intel x86_64)** and the **Web**.

## Highlights
- **60 FPS Multi-Timeframe Charts** — Native + custom timeframes (`1m`, `5m`, `15m`, `50m`, `287m`, `4H`, `1D`, `1W`, `1M`, etc.) with Retina-sharp Canvas rendering.
- **Bar Replay** — Step/autoplay historical candles across timeframes with viewport preservation.
- **Multi-Broker Feeds** — FXCM (C++ PriceHistoryAPI + SQLite WAL + SSE streaming), cTrader (Pepperstone, IC Markets, BlackBull), India feeds, and Crypto (Binance, Coinbase, Kraken, Hyperliquid).
- **Drawing Tools & Sync** — Trendlines, Long/Short Position tool, FRVP, templates, alerts, multi-pane layouts, tabs, and pop-out windows with global drawing sync & tombstone deletion protection.
- **Cloud Auth & Backup** — Supabase Google OAuth (PKCE), account-scoped cloud sync, and encrypted Telegram backup Edge Functions.
- **Hybrid Desktop Architecture** — Native Swift `WKWebView` shell paired with a local Node.js bar-cache engine and automatic device-tier tuning (`lite` / `normal` / `ultra`).

## Tech Stack
- **Frontend:** HTML, CSS (Tailwind CSS v4, shadcn/Radix UI), JavaScript / TypeScript, React 19, `@luxalgo/vela`, `pinets`, esbuild
- **Desktop:** Swift (`Cocoa` + `WKWebView`), Node.js v22
- **Market Data Backend:** C++ (`fxcm_ingestor.cpp`), Node.js v22, SQLite (WAL mode), HTTP REST + SSE
- **Cloud & Auth:** Supabase (Auth, PostgreSQL, Edge Functions)
- **Tooling:** Git, ESLint, TypeScript, `node --test`

## Local Development

```bash
# Install dependencies
npm install

# Run automated tests
node --test desktop/tests/*.test.mjs

# Rebuild frontend bundles
npm run build

# Build macOS desktop app
bash desktop/build-mac-app.sh
```

## Notes
- Credentials, API keys, and `.env` files are never committed to this repository.
- Third-party market data may require commercial redistribution licensing for public/paid deployments.
