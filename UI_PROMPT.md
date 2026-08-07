# THE PROMPT — Paste this into your coding AI (Cursor, Claude, v0, etc.)

---

Build a premium crypto research web app called DeepCoin. Single HTML file, vanilla JS, no frameworks. This is a production app — clean, commented, production-ready code only.

## WHAT DEEPCOIN DOES
User enters a coin ticker (e.g. BTC, SOL) + email → app calls an API → returns a 5-dimension investment verdict (Strong Buy → Avoid) with market data and scores. Email-gated. 3 free reports/month.

## API
```
POST https://l-5226bfd2.base44.app/functions/analyzeCoin
Body: { "ticker": "SOL", "email": "user@example.com" }
Response: {
  "ticker": "SOL",
  "coin_name": "Solana",
  "verdict": "Hold",  // "Strong Buy" | "Buy" | "Hold" | "Avoid" | "High Risk"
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

## DESIGN LANGUAGE: "Liquid Intelligence"
Aesthetic: sci-fi research terminal. Dark, premium, cinematic. Think Bloomberg Terminal meets Apple Vision Pro. NOT another generic crypto dashboard.

### Colors (CSS custom properties)
```css
--bg: #060a10;
--surface: #0d1520;
--surface-elevated: #111c2e;
--border: rgba(255,255,255,0.06);
--accent: #00d4ff;      /* electric cyan — primary */
--accent2: #7b61ff;    /* purple — secondary */
--green: #00e676;       /* bullish */
--red: #ff4444;         /* bearish */
--yellow: #ffd740;      /* caution */
--text: #e8edf5;
--muted: #4a6280;
```

### Typography
- Headings: "Geist" (load from Google Fonts or fallback to system fonts: -apple-system, 'Inter', sans-serif)
- Numbers/scores/tickers: "JetBrains Mono" (Google Fonts)
- Body: same as headings
- Hero title: clamp(38px, 6vw, 72px), weight 900, letter-spacing -2px
- Section labels: 11px, uppercase, letter-spacing 1.5px, color: var(--muted)

### Background
- Base: `var(--bg)` (#060a10)
- Aurora mesh gradient: subtle animated radial gradients in the background — use 2-3 large blurred radial-gradient blobs in cyan and purple, slowly moving (CSS @keyframes animation, 20-30s loop, barely perceptible movement). Opacity: 0.03-0.06. This creates depth without distraction.
- Film grain overlay: a CSS `::after` on body with an SVG noise texture (feTurbulence), opacity 0.015, mix-blend-mode: overlay. This adds a cinematic texture that separates premium from cheap.

### Liquid Metal Shaders (KEEP THIS — signature element)
Load via CDN:
```html
<script type="module">
  import { LiquidMetal } from 'https://esm.sh/@paper-design/shaders@0.0.76';
</script>
```
Mount on `<canvas>` elements inside button/pill wrappers. Config pattern:
```javascript
function mountLiquidMetal(canvasId, config = {}) {
  const canvas = document.getElementById(canvasId);
  const parent = canvas.parentElement;
  const rect = parent.getBoundingClientRect();
  const defaults = {
    colorBack: '#1a2840', colorTint: '#00d4ff',
    speed: 0.4, repetition: 3, distortion: 0.12,
    softness: 0, shiftRed: 0.25, shiftBlue: -0.25,
    angle: 45, shape: 'none', scale: 1, fit: 'cover',
  };
  const shader = new LiquidMetal(canvas, { ...defaults, ...config });
  canvas.width = rect.width || 480;
  canvas.height = rect.height || 60;
  shader.start();
  return shader;
}
```
Apply liquid metal to: the main CTA button, the "back" button, and any pill-shaped tool links. Also experiment with applying it as a fill on the animated score rings (see below).

## PAGE STRUCTURE (single page, 3 views toggled via display)

### View 1: Home / Hero
- Sticky nav: "DeepCoin" logo (gradient text) left, "BETA" pill right
- Hero: centered, tag pill ("⚡ AI-Powered Research OS"), big headline "Your personal crypto analyst.", subtitle
- Search card: glassmorphic panel (rgba(13,21,32,0.9) + backdrop-filter blur(20px) + 1px border)
  - Ticker input (uppercase, monospace)
  - Email input
  - Liquid metal CTA button "Analyze Coin"
  - Error message area (hidden by default)
  - Hint: "Free · No credit card · 3 reports/month"
- Magnetic hover effect on CTA: button shifts 2-3px toward cursor on mousemove (JS: translate based on mouse position relative to button center)
- Cursor-following glow: a faint radial gradient that follows the mouse in the hero section (JS: update CSS custom property --mouse-x, --mouse-y on mousemove)

### View 2: Loading
- Centered, 5 steps that activate sequentially (380ms each):
  1. 📡 Fetching on-chain signals
  2. 🧠 Scoring tokenomics
  3. 👥 Reading community health
  4. 💰 Tracking smart money
  5. 📊 Generating verdict
- Each step: grey → cyan (active) → green (done)
- Spinner: 52px, cyan border, rotating

### View 3: Report (the payoff — make this stunning)
**Entry animation:** Report section flips in with 3D perspective — `transform: perspective(1000px) rotateY(15deg)` animating to `rotateY(0)` over 600ms with ease-out. Cards stagger in with 80ms delay each.

**Layout: Bento grid (not vertical stack!)**
Use CSS grid with asymmetric tile sizes:
- Large tile (top): Coin header — image, name, ticker, verdict badge
- Large tile (right of header): Overall score — big number (64px, JetBrains Mono, weight 800), animated count-up from 0 to final value over 1.2s
- 5 score tiles (bento row): Each dimension gets a tile with:
  - Label (uppercase, 11px)
  - Score number (28px, JetBrains Mono, colored by value: ≥70 green, ≥50 yellow, <50 red)
  - **Animated radial ring** instead of a bar — SVG circle with stroke-dasharray animation, fills clockwise over 800ms. Ring stroke color matches score color. Optional: liquid metal shader as ring fill (experimental — if it works, it's a signature moment).
  - Tiles stagger in: each delayed by 80ms

**Market data row:** 6 small tiles in a horizontal scroll / grid:
- Price, Market Cap, 24h Volume, 24h Change, 30d Change, From ATH
- 24h/30d change: green if positive, red if negative
- Numbers in JetBrains Mono

**"Go Deeper" section:** Affiliate tool links as liquid metal pills:
- Nansen — Smart Money: https://app.nansen.ai/?ref=48ZD1pdfPXQ
- TradingView — Charts: https://www.tradingview.com/?aff_id=167258
- LunarCrush — Sentiment: https://lunarcrush.com
- Glassnode — On-Chain: https://glassnode.com

**CTA row:**
- "Share This Report" button (cyan border, cyan text)
- "Join DeepCoin Discord" link → https://discord.gg/CjKWBbX4UE (purple border, purple text)

**Back button:** Liquid metal, "← Analyze Another Coin"

## MICRO-INTERACTIONS
- **Magnetic CTA:** On mousemove within 100px of button, translate button 3px toward cursor. Reset on mouseleave. Use requestAnimationFrame.
- **Number count-up:** When report loads, animate overall score from 0 → final value over 1200ms with easeOutQuart. Animate individual dimension scores similarly with stagger.
- **Score ring animation:** SVG circle, stroke-dasharray = circumference, stroke-dashoffset animates from circumference → (circumference * (1 - score/100)) over 800ms with ease-out.
- **Card stagger:** Each bento tile: starts at opacity 0 + translateY(20px), animates to opacity 1 + translateY(0) with 80ms delay between each.
- **Hover on score tiles:** subtle scale(1.02) + border glow (border-color shifts to accent at 30% opacity)
- **Report flip-in:** perspective(1000px) rotateY(15deg) → rotateY(0deg), 600ms ease-out

## MOBILE (critical)
- Bento grid collapses to single column on <640px
- Touch targets minimum 44px
- Hero font reduces to clamp(32px, 8vw, 48px)
- Search card padding reduces to 24px
- Score tiles stack vertically
- Market data: 2-column grid
- Liquid metal shaders: reduce shader complexity on mobile (lower repetition, higher speed) for performance

## FOOTER
"Built by Manzi Bonfils · Kigali 🇷🇼 · GitHub link · Discord link"
Links:
- GitHub: https://github.com/manzibonfils09-creator
- Research: https://github.com/manzibonfils09-creator/crypto-research-package
- Discord: https://discord.gg/CjKWBbX4UE

## DO NOT
- Do NOT use React, Vue, or any framework
- Do NOT use Tailwind or external CSS — pure CSS in <style> tag
- Do NOT remove the liquid metal shaders
- Do NOT use generic crypto UI patterns (candlestick charts, order books, etc.)
- Do NOT add any "powered by" badges or watermarks
- Do NOT use emojis as section icons in the nav or headers (they're fine in loading steps)

## TONE
This is a builder's research tool. Modern, direct, slightly futuristic. NOT a finance bro app. NOT a gambling interface. Think less "trade now" and more "here's what the data says."
