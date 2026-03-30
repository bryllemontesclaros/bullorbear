# Crypto Market Intelligence — Developer Quick Start

## 🚀 Installation & Setup

### Option A: Drop-In HTML (Simplest)

```bash
# 1. Download
curl -o crypto-intelligence.html https://[your-domain]/crypto-intelligence.html

# 2. Open in browser
open crypto-intelligence.html

# 3. That's it. No build tools, no dependencies.
```

**Works on**:
- Local machine (open directly)
- Simple web server (`python3 -m http.server`)
- Any static host (Vercel, Netlify, GitHub Pages, S3)
- WordPress (embed as iframe)

---

### Option B: React Component Integration

If you're building a larger app, use the React component:

```bash
npm install lucide-react
```

Then import:

```jsx
import CryptoMarketIntelligence from './crypto-intelligence.jsx';

export default function App() {
  return <CryptoMarketIntelligence />;
}
```

---

### Option C: Docker Deployment

```bash
# Build
docker build -t crypto-intelligence .

# Run
docker run -p 3000:3000 crypto-intelligence

# Visit http://localhost:3000
```

---

## 🧪 Testing

### Unit Tests (Analytics Functions)

```javascript
// test.js
const movingAverage = (prices, period) => {
  if (prices.length < period) return null;
  const sum = prices.slice(-period).reduce((a, b) => a + b, 0);
  return sum / period;
};

// Test 1: Basic MA
const prices = [1, 2, 3, 4, 5];
console.assert(movingAverage(prices, 3) === 4, 'MA of [3,4,5] should be 4');

// Test 2: Insufficient data
console.assert(movingAverage(prices, 10) === null, 'Should return null if not enough data');

// Test 3: Real data (BTC prices)
const btcPrices = [65000, 65100, 65200, 65150, 65300]; // Hypothetical
const ma3 = movingAverage(btcPrices, 3);
console.assert(ma3 > 65000, 'MA should be higher than base price in uptrend');

console.log('✅ All tests passed');
```

Run:
```bash
node test.js
```

### Integration Tests (API Calls)

```javascript
// integration-test.js
const testCoinGeckoAPI = async () => {
  try {
    const res = await fetch('https://api.coingecko.com/api/v3/coins/bitcoin/market_chart?vs_currency=usd&days=30');
    const data = await res.json();
    
    console.assert(data.prices.length > 0, 'Should have price data');
    console.assert(data.prices[0].length === 2, 'Each price should be [timestamp, price]');
    console.assert(typeof data.prices[0][1] === 'number', 'Price should be a number');
    
    console.log('✅ CoinGecko API working');
  } catch (err) {
    console.error('❌ CoinGecko API failed:', err);
  }
};

const testBinanceAPI = async () => {
  try {
    const res = await fetch('https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=10');
    const data = await res.json();
    
    console.assert(Array.isArray(data), 'Should return array');
    console.assert(data[0].length >= 5, 'Should have candlestick data');
    console.assert(typeof parseFloat(data[0][4]) === 'number', 'Close price should be a number');
    
    console.log('✅ Binance API working');
  } catch (err) {
    console.error('❌ Binance API failed:', err);
  }
};

testCoinGeckoAPI();
testBinanceAPI();
```

---

## 🎨 Customization

### Change Color Scheme

```javascript
// In the signal card section, change:
const getSignalColor = (signal) => {
  if (signal === 'BULL') return 'from-emerald-500 to-teal-600';    // Green
  if (signal === 'BEAR') return 'from-red-500 to-rose-600';        // Red
  return 'from-amber-500 to-orange-600';                           // Orange
};

// To custom colors:
const getSignalColor = (signal) => {
  if (signal === 'BULL') return 'from-green-600 to-green-800';     // Darker green
  if (signal === 'BEAR') return 'from-purple-600 to-purple-800';   // Purple instead of red
  return 'from-gray-500 to-gray-700';                              // Gray instead of orange
};
```

### Add More Coins

```javascript
const COIN_CONFIG = {
  bitcoin: { id: 'bitcoin', symbol: 'BTC', color: '#F7931A' },
  ethereum: { id: 'ethereum', symbol: 'ETH', color: '#627EEA' },
  solana: { id: 'solana', symbol: 'SOL', color: '#14F195' },
  
  // ADD NEW COINS HERE:
  ripple: { id: 'ripple', symbol: 'XRP', color: '#23292F' },
  cardano: { id: 'cardano', symbol: 'ADA', color: '#0033A0' },
  polkadot: { id: 'polkadot', symbol: 'DOT', color: '#E6007A' },
};
```

### Change MA Periods (Advanced)

```javascript
// Current: MA50 and MA200 (institutional standard)
const ma50 = movingAverage(prices, 50);
const ma200 = movingAverage(prices, 200);

// Change to faster/slower:
// Fast traders: MA20 vs MA50
const ma20 = movingAverage(prices, 20);
const ma50 = movingAverage(prices, 50);

// Swing traders: MA100 vs MA200
const ma100 = movingAverage(prices, 100);
const ma200 = movingAverage(prices, 200);
```

### Adjust 30-Day Momentum Thresholds

```javascript
// Current: +20% = bull, -20% = bear
const priceChange = calculatePriceChange(last30Prices);
let momentumSignal = 'NEUTRAL';

if (priceChange > 20) {       // ← Change this
  momentumSignal = 'BULL';
} else if (priceChange < -20) { // ← And this
  momentumSignal = 'BEAR';
}

// To be more aggressive (catch trends earlier):
if (priceChange > 10) {       // ← Lower threshold
  momentumSignal = 'BULL';
} else if (priceChange < -10) {
  momentumSignal = 'BEAR';
}

// Or more conservative (fewer false signals):
if (priceChange > 30) {       // ← Higher threshold
  momentumSignal = 'BULL';
} else if (priceChange < -30) {
  momentumSignal = 'BEAR';
}
```

---

## 📊 Add a Chart

### Option 1: Recharts (Recommended)

```jsx
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } from 'recharts';

// In render:
<ResponsiveContainer width="100%" height={400}>
  <LineChart data={chartData}>
    <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
    <XAxis dataKey="date" stroke="#64748b" />
    <YAxis stroke="#64748b" />
    <Tooltip contentStyle={{ background: '#1e293b', border: '1px solid #475569' }} />
    <Legend />
    <Line type="monotone" dataKey="price" stroke="#06b6d4" strokeWidth={2} />
    <Line type="monotone" dataKey="ma50" stroke="#fbbf24" strokeWidth={1} strokeDasharray="5 5" />
  </LineChart>
</ResponsiveContainer>
```

### Option 2: Chart.js

```jsx
import { Line } from 'react-chartjs-2';
import { Chart as ChartJS, CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend } from 'chart.js';

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend);

const data = {
  labels: chartData.map(d => d.date),
  datasets: [
    {
      label: 'Price',
      data: chartData.map(d => d.price),
      borderColor: '#06b6d4',
      tension: 0.4,
    },
    {
      label: 'MA50',
      data: chartData.map(d => d.ma50),
      borderColor: '#fbbf24',
      borderDasharray: [5, 5],
      tension: 0.4,
    },
  ],
};

<Line data={data} options={{ responsive: true }} />
```

---

## 🔔 Add Email Alerts

### Using SendGrid (Free tier: 100 emails/day)

```javascript
const sendAlert = async (email, signal, confidence) => {
  const response = await fetch('https://api.sendgrid.com/v3/mail/send', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${SENDGRID_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      personalizations: [{ to: [{ email }] }],
      from: { email: 'alerts@cryptointelligence.app' },
      subject: `🚨 Bitcoin signal: ${signal} (${confidence}%)`,
      content: [{
        type: 'text/html',
        value: `
          <h2>Market Signal Update</h2>
          <p>Bitcoin is showing a <strong>${signal}</strong> signal (${confidence}% confidence)</p>
          <p><a href="https://cryptointelligence.app">View full analysis</a></p>
        `,
      }],
    }),
  });
  
  return response.ok;
};
```

### Using Twilio SMS (Text alerts)

```javascript
const sendSMS = async (phoneNumber, signal) => {
  const response = await fetch('https://api.twilio.com/2010-04-01/Accounts/YOUR_SID/Messages.json', {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer YOUR_AUTH_TOKEN',
    },
    body: new URLSearchParams({
      From: '+1234567890',
      To: phoneNumber,
      Body: `🚨 BTC ${signal} signal detected. View: cryptointelligence.app`,
    }),
  });
  
  return response.ok;
};
```

---

## 🚀 Deployment Checklist

### Pre-Launch
- [ ] All 3 coins (BTC, ETH, SOL) test successfully
- [ ] API error handling works (show error message, retry logic)
- [ ] Mobile responsiveness verified (test on iPhone/Android)
- [ ] Add legal disclaimer footer
- [ ] Update "About" page with methodology
- [ ] Set up analytics (Google Analytics / Mixpanel)
- [ ] Test on slow 3G connection (simulate throttling in DevTools)

### Vercel Deployment
```bash
# 1. Create account
vercel signup

# 2. Deploy
vercel --name crypto-intelligence

# 3. Custom domain
vercel domains add your-domain.com
vercel dns add your-domain.com --type A --value 76.76.19.165

# 4. Environment variables (for future backend)
vercel env add API_KEY
vercel env add STRIPE_KEY
```

### GitHub Pages (Free)
```bash
# 1. Create repo
git init
git add crypto-intelligence.html
git commit -m "Initial commit"
git remote add origin https://github.com/username/crypto-intelligence
git push -u origin main

# 2. Enable Pages in repo settings
# Settings → Pages → Source: main → Save

# 3. Site lives at: username.github.io/crypto-intelligence
```

### Netlify (Free)
```bash
# Drag & drop crypto-intelligence.html into Netlify
# Site auto-deploys on file change
# Custom domain: $0/year
```

### Performance Audit
```bash
# Use Chrome DevTools Lighthouse
# Target: 90+ Performance, 95+ Best Practices

# Or use CLI:
npm install -g lighthouse
lighthouse https://your-domain.com --view
```

### SEO Setup
```html
<!-- Add to <head> -->
<meta name="description" content="Real-time crypto market signals: Bitcoin, Ethereum, Solana. MA crossover + momentum analysis.">
<meta name="keywords" content="crypto signals, bitcoin price, ethereum analysis, trading signals">
<meta property="og:image" content="https://your-domain.com/og-image.png">
<meta name="twitter:card" content="summary_large_image">

<!-- Schema.org markup -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "Crypto Market Intelligence",
  "description": "Real-time market signals for crypto traders",
  "url": "https://your-domain.com"
}
</script>
```

---

## 🐛 Debugging

### Common Issues

**"API returned 429" (Rate limited)**
```javascript
// Solution: Add exponential backoff
const fetchWithRetry = async (url, retries = 3) => {
  for (let i = 0; i < retries; i++) {
    try {
      const res = await fetch(url);
      if (res.status === 429) {
        const delay = Math.pow(2, i) * 1000; // 1s, 2s, 4s
        await new Promise(resolve => setTimeout(resolve, delay));
        continue;
      }
      return res;
    } catch (err) {
      if (i === retries - 1) throw err;
    }
  }
};
```

**"NaN in confidence calculation"**
```javascript
// Debug:
console.log('ma50:', ma50, 'ma200:', ma200, 'weight:', maWeight);
console.log('priceChange:', priceChange, 'weight:', momentumWeight);

// Fix: Add safeguards
const confidence = Math.min(
  Math.max(Math.round((maWeight + momentumWeight) / 2 * 100), 0), // Min 0%
  99 // Max 99%
);
```

**"Chart not rendering"**
```javascript
// Check:
console.log('chartData:', chartData);
console.log('chartData.length:', chartData.length);
console.log('First item:', chartData[0]);

// Ensure data format:
const validChartData = chartData.filter(d => d.price && !isNaN(d.price));
```

---

## 📈 Monitoring in Production

### Key Metrics
```javascript
// Track in Mixpanel / Amplitude
analytics.track('signal_generated', {
  coin: 'bitcoin',
  signal: 'BULL',
  confidence: 85,
  ma50: 65200,
  ma200: 63800,
  priceChange: 12.5,
  apiLatency: 450, // ms
  timestamp: new Date().toISOString(),
});

// User behavior
analytics.track('coin_selected', { coin: 'ethereum' });
analytics.track('refresh_clicked', { coin: 'solana' });
```

### Alert Thresholds
```javascript
// If API latency > 3s, send alert
if (apiLatency > 3000) {
  console.warn('⚠️ API latency high:', apiLatency);
  // Page Slack channel / email admin
}

// If confidence = 0, something is broken
if (confidence === null || isNaN(confidence)) {
  console.error('❌ Confidence calculation failed');
  // Trigger error monitoring (Sentry, Rollbar)
}
```

---

## 🎯 Next Steps

1. **Deploy**: Pick hosting (Vercel recommended), deploy in <10 min
2. **SEO**: Optimize for "bitcoin signals", "crypto analysis", "trading alerts"
3. **Distribution**: Post to:
   - Twitter/X (crypto audience)
   - Reddit r/cryptocurrency, r/Bitcoin
   - Product Hunt
   - Crypto Discord communities
4. **Monetization**: Add ads (Google AdSense for finance), then premium tier
5. **Scale**: Add features (email alerts, portfolio tracking, more coins)

---

**Happy trading! 🚀**
