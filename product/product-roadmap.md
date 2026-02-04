# Roadmap

Building on: yfinance (prices), existing Case2 codebase (fetch patterns), Plotly (visualization), Streamlit (dashboard)

## Sections

### 1. Export Control Event Database
Curated timeline of BIS AI-chip export control announcements (2022-2026) with severity ratings, chips affected, and linked NVDA/AMD/INTC price data.

### 2. Event-Price Reaction Chart
Interactive Streamlit visualization showing export control events overlaid on normalized stock prices, with CAR (cumulative abnormal returns) calculated for each event window.

### 3. Competitor Comparison Panel
Side-by-side NVDA vs AMD vs INTC performance analysis around events, showing competitive shift dynamics — who gains when NVDA is restricted?

### 4. Volatility Surface View
Options implied volatility visualization (strike × expiry heatmap) highlighting event premium in puts around announcement dates.

---

## Build Order Rationale

```
[1. Event Database] → Foundation: structured events
         ↓
[2. Event-Price Chart] → Core value: visualize reactions
         ↓
[3. Competitor Panel] → Context: competitive dynamics
         ↓
[4. Vol Surface] → Alpha: options intelligence
```

Each section produces a visible, demonstrable result. We can ship after Section 2 if needed.
