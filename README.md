# ICT Trade Analyzer

> Upload your TradingView chart screenshot → AI reads your setup → Get exact position size in seconds.

Built for **ICT/SMC traders** who waste time manually calculating lot sizes and targets on every trade.

---

## Screenshots

![Account Setup](screenshots/sc-1.png)
![Main App](screenshots/sc-2.png)
![Analysis Results](screenshots/sc-3.png)
![Trade Details](screenshots/sc-4.png)
![Trade Plan](screenshots/sc-5.png)

---

## What It Does

**Screenshot Tab** — AI-powered analysis:
1. Take a screenshot of your TradingView chart
2. Upload it (or Ctrl+V paste, or drag & drop)
3. AI reads: entry price, stop loss, HTF bias, zone type, signal direction
4. Instantly calculates: lot size, T1/T2/T3 targets, trade management steps

**Calculator Tab** — Manual entry:
- Enter entry + stop loss manually
- Get full position sizing for any setup

---

## Features

- **AI Chart Reading** — Claude Vision API reads ICT indicators (Order Blocks, FVG, ChoCH, BOS)
- **Your Account, Your Risk** — Set your capital, daily loss limit, max drawdown, risk % once. Every calculation uses YOUR numbers.
- **Continuation vs Reversal** — Different risk % for with-trend vs counter-trend setups
- **Full Trade Plan** — Entry → Breakeven → T1 (partial close) → T2/T3 (trail)
- **Multi-pair** — XAU/USD Gold, XAG/USD Silver, BTC/USD
- **Mobile-first** — Works on phone, paste chart screenshot directly
- **Pay-per-use** — Rs.9/analysis via UPI/card. No subscription.

---

## Sample Output

```
🔴 SELL XAU/USD

Lot Size     : 0.03 lots
Entry        : 2345.67
Stop Loss    : 2351.20  (5.53 pts)
Risk         : $75 (1.5%)

Breakeven    : 2340.14  → move SL here
T1 (1:2)     : 2337.37  → close 50% | +$112
T2 (1:3)     : 2334.61  → trail rest | +$150
T3 (1:5)     : 2329.08  → final exit | +$250

Daily Limit  : $250 remaining
HTF Bias     : BEARISH
Zone         : Order Block
Confidence   : High
```

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Backend | Python, Flask |
| AI Vision | Claude Sonnet (Anthropic) |
| Payments | Razorpay (UPI / Card) |
| Frontend | Vanilla JS, Mobile-first CSS |
| Deployment | Railway |

---

## Built By

**Vanraj K** — Algo Trading Developer + Active ICT/SMC Trader (XAU/USD)

- Portfolio: [vktrades.vercel.app](https://vktrades.vercel.app)
- Upwork: [upwork.com/freelancers/~0196b2df271021def9](https://www.upwork.com/freelancers/~0196b2df271021def9)
- GitHub: [github.com/vickysw](https://github.com/vickysw)
- Email: vanrajkalsariya1992@gmail.com
