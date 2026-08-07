# DeepCoin — Coding AI Instructions

You are taking over development of **DeepCoin**, an AI-powered crypto research OS built by Manzi Bonfils (Kigali, Rwanda).

## Your Mission
Level up DeepCoin from a single-page MVP into a production-grade research platform.

## What You're Working With
1. `deepcoin-index.html` — The complete current frontend (786 lines, vanilla JS, WebGL shaders)
2. `deepcoin-handoff.md` — Full technical specification (read this first)
3. Entity schemas and API endpoint details are in the handoff doc

## Immediate Priorities
1. **Review** the current `index.html` — understand the design system, shader setup, and API flow
2. **Fix mobile responsiveness** — add media queries, optimize touch targets, test at 375px width
3. **Add report history** — let users enter email to see their past CoinReports
4. **Improve error handling** — graceful fallbacks when the API fails or times out
5. **Keep the liquid metal shaders** — they're the signature visual. Don't remove them.

## Design Rules
- Dark theme: `--bg: #060a10`, `--accent: #00d4ff`, `--accent2: #7b61ff`
- No external CSS frameworks (currently pure CSS — keep it that way or use Tailwind)
- Liquid metal shaders via `@paper-design/shaders@0.0.76` (CDN, vanilla JS)
- Discord CTA on every view: `discord.gg/CjKWBbX4UE`

## API
```
POST https://l-5226bfd2.base44.app/functions/analyzeCoin
Body: { "ticker": "SOL", "email": "user@example.com" }
Returns: { ticker, coin_name, verdict, scores: {overall, tokenomics, onchain, community, team, smart_money}, report_data: {image, current_price, market_cap, volume_24h, price_change_24h, price_change_30d, ath_change_pct} }
```

## Don't Break
- The liquid metal shader mounting system (`mountLiquidMetal`, `initCTA`, `initToolPills`, `initBack`)
- The email-gated flow (ticker + email required before analysis)
- The 5-step loading animation
- The verdict badge system (Strong Buy / Buy / Hold / Avoid / High Risk)
- Affiliate links (Nansen, TradingView, LunarCrush, Glassnode)

## Tone
Modern, direct, slightly sarcastic. This is a builder's tool, not a finance bro's toy.
