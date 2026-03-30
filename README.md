# Crypto Market Intelligence System

Real-time crypto market signals powered by CoinGecko & Kraken APIs.

## Features
- ✅ Live BTC, ETH, SOL signals
- ✅ MA50/MA200 crossover analysis
- ✅ 30-day momentum detection
- ✅ Confidence scoring (0-99%)
- ✅ Mobile-first responsive design
- ✅ No API keys required
- ✅ No dependencies

## Quick Start

### Local
1. Download `crypto-intelligence.html`
2. Open in browser (works offline with demo data)

### Deploy to GitHub Pages
1. Clone this repo
2. Push to GitHub
3. Enable Pages in Settings → Pages → Source: main
4. Site lives at: `username.github.io/crypto-intelligence`

### Deploy to Vercel (Recommended)
1. Import this repo in Vercel
2. Deploy (1 click)
3. Real APIs work instantly

### Deploy to Netlify
1. Drag & drop `crypto-intelligence.html`
2. Auto-deployed

## Data Sources
- **30-day data**: CoinGecko (free, no key)
- **200-day data**: Kraken (free, no key)
- **Fallback**: Realistic demo data (when APIs blocked)

## Files
- `crypto-intelligence.html` - Complete app (single file)
- `DEPLOYMENT_GUIDE.md` - Business playbook & monetization
- `DEVELOPER_GUIDE.md` - Dev setup & customization

## Signals Explained
- **BULL**: MA50 > MA200 + positive momentum
- **BEAR**: MA50 < MA200 + negative momentum
- **SIDEWAYS**: Mixed signals or unclear trend

## Monetization
- **Free**: Ad-supported (3 ad spaces reserved)
- **Premium** ($9/mo): No ads, email alerts, more coins
- **Institutional** ($99/mo): API access, real-time WebSocket

## Technical Stack
- Vanilla JavaScript (no build tools)
- Tailwind CSS (inline)
- Pure responsive HTML/CSS
- ~10KB gzipped

---

**Ready to ship. Deploy and scale.** 🚀
