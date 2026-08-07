# DeepCoin — Technical Handoff for Coding AI

> **Purpose:** This document gives a coding AI (Claude, Cursor, GPT, etc.) everything needed to understand, improve, and scale DeepCoin without guessing.

---

## 1. What Is DeepCoin

DeepCoin is an AI-powered crypto research OS. A user enters a coin ticker + email, and the system returns a 5-dimension investment verdict (Strong Buy → Avoid) with market data, scores, and tool recommendations.

**Live URL:** deepcoin.base44.app  
**Builder:** Manzi Bonfils (Kigali, Rwanda)  
**Positioning:** Research OS, NOT financial advice  

---

## 2. Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | Single-page HTML (`index.html`, ~786 lines, vanilla JS, no framework) |
| Styling | CSS custom properties + `@paper-design/shaders` WebGL (liquid metal effect) |
| Backend | Base44 backend function `analyzeCoin` (deployed, TypeScript) |
| Database | Base44 entities: `CoinReport`, `WaitlistUser` |
| API Endpoint | `https://l-5226bfd2.base44.app/functions/analyzeCoin` |
| Hosting | Base44 platform (deepcoin.base44.app) |

---

## 3. Frontend Architecture (`index.html`)

### Sections (single page, toggle via display:none)
1. **Home** — Hero + email-gated search card (ticker + email inputs)
2. **Loading** — 5-step animated progress (on-chain → tokenomics → community → smart money → verdict)
3. **Report** — Full results view with scores, market data, affiliate tool links, share + Discord CTAs

### Key Design System
```css
--bg: #060a10;        /* near-black */
--surface: #0d1520;   /* dark blue-gray */
--accent: #00d4ff;    /* electric cyan */
--accent2: #7b61ff;   /* purple */
--green: #00e676;     /* bullish */
--red: #ff4444;       /* bearish */
--yellow: #ffd740;    /* neutral/caution */
--text: #e8edf5;
--muted: #4a6280;
```

### Liquid Metal Shaders
- Library: `@paper-design/shaders@0.0.76` (loaded via `esm.sh` CDN)
- Class: `LiquidMetal` mounted on `<canvas>` elements
- Applied to: CTA button (`#lm-cta-canvas`), back button (`#lm-back-canvas`), and tool link pills
- Config: speed, repetition, distortion, shiftRed, shiftBlue, angle, colorTint, colorBack

### Core JS Functions
- `runAnalysis()` — Validates inputs, calls API, triggers loading animation, renders report
- `renderReport(data)` — Populates scores, market data, verdict badge, inits shaders on report elements
- `mountLiquidMetal(canvasId, config)` — Mounts WebGL shader on a canvas element
- `initCTA()` — Mounts shader on the main CTA button
- `initToolPills()` — Creates liquid metal pill buttons for affiliate tool links
- `shareReport()` — Web Share API (if available) or clipboard copy

### API Call
```javascript
const res = await fetch(API, {
  method: 'POST',
  headers: {'Content-Type':'application/json'},
  body: JSON.stringify({ ticker, email })
});
const data = await res.json();
```

### Response Structure (from `analyzeCoin`)
```json
{
  "ticker": "SOL",
  "coin_name": "Solana",
  "verdict": "Hold",
  "scores": {
    "overall": 58,
    "tokenomics": 65,
    "onchain": 52,
    "community": 70,
    "team": 60,
    "smart_money": 43
  },
  "report_data": {
    "image": "https://...",
    "current_price": 75.04,
    "market_cap": 35000000000,
    "volume_24h": 2000000000,
    "price_change_24h": 2.3,
    "price_change_30d": 11.8,
    "ath_change_pct": -45.2
  }
}
```

---

## 4. Backend Function (`analyzeCoin`)

Deployed at: `https://l-5226bfd2.base44.app/functions/analyzeCoin`

### Input
```json
{ "ticker": "SOL", "email": "user@example.com" }
```

### What It Does
1. Looks up coin data (likely via CoinGecko or similar API)
2. Scores across 5 dimensions:
   - **Tokenomics** — supply, distribution, inflation rate
   - **On-Chain Health** — active addresses, transaction volume, network security
   - **Community** — social sentiment, holder count, engagement
   - **Team & Dev** — GitHub activity, team transparency, track record
   - **Smart Money** — whale movements, institutional flow, Nansen-style signals
3. Computes overall score (0–100) and verdict:
   - 70+ → Strong Buy
   - 60–69 → Buy
   - 50–59 → Hold
   - 30–49 → Avoid
   - <30 → High Risk
4. Stores report in `CoinReport` entity
5. Tracks user in `WaitlistUser` entity (free plan = 3 reports/month)
6. Returns JSON response

### ⚠️ Note: The source code for `analyzeCoin` is NOT available in the current workspace. It was deployed via the Base44 platform. The coding AI will need to either:
- Re-implement the scoring logic based on the response structure above
- Or Manzi should export the function source from Base44

---

## 5. Entity Schemas

### CoinReport
```json
{
  "ticker": "string",
  "coin_name": "string",
  "email": "string",
  "tokenomics_score": "number",
  "onchain_score": "number",
  "community_score": "number",
  "team_score": "number",
  "smart_money_score": "number",
  "overall_score": "number",
  "verdict": "Strong Buy | Buy | Hold | Avoid | High Risk",
  "report_data": "object (market data, image, price info)",
  "status": "pending | complete | error"
}
```
Auto-fields: `id`, `created_date`, `updated_date`, `created_by`

### WaitlistUser
```json
{
  "email": "string",
  "reports_used": "number",
  "plan": "free | pro"
}
```
Auto-fields: `id`, `created_date`, `updated_date`, `created_by`

---

## 6. Affiliate / Tool Links (embedded in report view)

| Tool | URL | Affiliate ID |
|------|-----|-------------|
| Nansen (Smart Money) | https://app.nansen.ai/?ref=48ZD1pdfPXQ | 48ZD1pdfPXQ |
| TradingView (Charts) | https://www.tradingview.com/?aff_id=167258 | 167258 |
| LunarCrush (Sentiment) | https://lunarcrush.com | (none yet) |
| Glassnode (On-Chain) | https://glassnode.com | (none yet) |

---

## 7. Community / Distribution Links

- **Discord:** discord.gg/CjKWBbX4UE (primary funnel for all traffic)
- **GitHub:** github.com/manzibonfils09-creator/crypto-research-package
- **Twitter/X:** Daily posts via Telegram automation

---

## 8. Current Issues & Open Questions

1. **Backend function source** — Not available in workspace. Needs to be exported from Base44 or re-implemented.
2. **Discord bot token** — Currently returning 403 Forbidden. Needs refresh.
3. **Affiliate accounts** — Binance + Bybit affiliate links not yet set up (planned for report embeds).
4. **Rate limiting** — Free plan = 3 reports/month. No payment flow for Pro yet.
5. **Mobile responsiveness** — Needs testing and optimization for small screens.
6. **SEO** — Single HTML file, no meta tags beyond title, no structured data.
7. **Report persistence** — Users can't access past reports without re-entering their email.

---

## 9. Suggested Roadmap for Coding AI

### Phase 1: Stabilize
- Export / re-implement `analyzeCoin` backend function source
- Fix mobile responsiveness (media queries, touch targets)
- Add proper error handling for API failures
- Add loading skeleton states

### Phase 2: Scale
- Add report history page (user enters email → sees past reports)
- Implement Pro tier with Stripe / payment integration
- Add Binance + Bybit affiliate links in report output
- SEO: add meta tags, Open Graph, structured data (JSON-LD)
- Add Google Analytics or Plausible tracking

### Phase 3: Deepen
- Real-time price chart (TradingView widget embed)
- Coin comparison feature (side-by-side 2 coins)
- Portfolio tracker (user saves coins to watch)
- Email report delivery (send full report to user's email)
- API key system (let other apps use DeepCoin's scoring engine)
- Multi-language support (start with French for Francophone Africa)

---

## 10. File Inventory

| File | Location | Size |
|------|----------|------|
| Frontend HTML | `/app/deepcoin/index.html` | ~29KB (786 lines) |
| Backend function | Deployed on Base44 (source not in workspace) | — |
| Entity: CoinReport | Base44 (this app) | — |
| Entity: WaitlistUser | Base44 (this app) | — |
| Second-brain notes | `/app/second-brain/wiki/building/deepcoin.md` | — |

---

## 11. Quick Context for the Coding AI

- This is Manzi's flagship product. He's an AI systems designer in Kigali, Rwanda.
- The brand is "Crypto Research OS" — builder-focused, not financial advice.
- Tone is modern, direct, slightly sarcastic. No poetry, no fluff.
- The liquid metal shader is a signature visual element — keep it.
- Discord is the central community funnel — every page should have a Discord CTA.
- DeepCoin is designed to scale to 1M users via organic GitHub/LinkedIn discovery.
- All code should be clean, commented, and production-ready.
