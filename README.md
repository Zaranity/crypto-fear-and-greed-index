# Crypto Fear & Greed Index Widget

A lightweight, real-time Crypto Fear & Greed Index widget built with pure HTML, CSS, and JavaScript. No frameworks, no dependencies — just a single file.

![Dark Theme](https://img.shields.io/badge/theme-dark-1c1c1e?style=flat-square)
![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat-square)
![Responsive](https://img.shields.io/badge/responsive-yes-blue?style=flat-square)

## Preview

A dark-themed card widget featuring:
- **Semicircular gradient gauge** — sharp-edged arc from red (Extreme Fear) → green (Extreme Greed)
- **Animated pointer** — triangle needle tracking the current value inside the arc
- **Live value & label** — centered inside the gauge
- **History row** — Now / Yesterday / Last Week / Last Month
- **Status bar** — API update timestamp + live countdown to next update

## Features

- Real-time data from [alternative.me Fear & Greed API](https://alternative.me/crypto/fear-and-greed-index/)
- Live countdown timer showing time until next index update
- Fully responsive — scales smoothly across all screen sizes
- BinanceNova font, dark `#1c1c1e` card design
- Auto-refreshes every 60 seconds

## Data Source

| Field | Value |
|-------|-------|
| API | `https://api.alternative.me/fng/?limit=31&format=json` |
| Authentication | None (free, no API key required) |
| Update frequency | Once per day (~00:00 UTC) |
| History | Up to 31 days |

> **Note:** This widget uses the [alternative.me](https://alternative.me/crypto/fear-and-greed-index/) index which is calculated from volatility, market momentum, social media, dominance, and Google Trends. It may differ from other providers (e.g. Binance) which use proprietary methodologies.

## Usage

Just open `index.html` in any browser — no build step, no server required.

```bash
git clone git@github.com:Zaranity/crypto-fear-and-greed-index.git
cd crypto-fear-and-greed-index
open index.html
```

Or host it on any static file host (GitHub Pages, Netlify, Vercel, etc.).

## Index Classification

| Range | Classification |
|-------|---------------|
| 0 – 24 | Extreme Fear |
| 25 – 44 | Fear |
| 45 – 54 | Neutral |
| 55 – 74 | Greed |
| 75 – 100 | Extreme Greed |

## Tech Stack

- HTML5 / CSS3 / Vanilla JavaScript
- SVG for the gauge arc and needle
- `fetch` API for data fetching
- No build tools, no frameworks
