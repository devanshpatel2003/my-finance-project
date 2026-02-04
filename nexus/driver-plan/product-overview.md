# NEXUS: Product Overview

## The Problem

**Nvidia's AI-chip export controls represent a paradigm shift in tech investing** — geopolitical risk has become the dominant factor driving semiconductor valuations. Yet:

1. **Fragmented information** — Export control announcements (BIS), earnings, competitor moves scattered across sources
2. **Delayed reaction** — Investors miss immediate trading implications of regulatory changes
3. **No integrated analysis** — Traditional research doesn't model cascading effects
4. **Options mispricing** — Event-driven volatility creates exploitable opportunities

## Target Users

- Equity analysts covering semiconductors
- Macro strategists modeling US-China decoupling
- Options traders seeking event-driven alpha
- Portfolio managers with AI infrastructure exposure

## Solution: NEXUS Dashboard

An AI-powered research system providing:

### Section 1: Export Control Event Database
- Curated timeline of 11 BIS announcements (2022-2026)
- Severity ratings (Low/Medium/High/Critical)
- Event types (Restriction/Expansion/Relaxation/Earnings)
- Linked stock reactions

### Section 2: Event-Price Reaction Analysis
- Normalized price charts (NVDA/AMD/INTC/SPY)
- Event markers and critical event lines
- CAR (Cumulative Abnormal Returns) calculations
- Statistical significance testing

### Section 3: Competitor Comparison Panel
- Side-by-side performance analysis
- Win/loss tracking across events
- Rolling correlation (NVDA-AMD)
- Relative strength ratio

### Section 4: Volatility Surface
- Live options chain analysis
- 3D implied volatility surface
- Strike × Expiry heatmap
- Skew and term structure metrics
- Historical realized volatility

## Data Model

### ExportControlEvent
```python
@dataclass
class ExportControlEvent:
    date: str                    # YYYY-MM-DD
    title: str                   # Event name
    description: str             # Full description
    severity: Severity           # Low/Medium/High/Critical
    event_type: EventType        # Restriction/Expansion/etc.
    chips_affected: List[str]    # ["A100", "H100", ...]
    countries_targeted: List[str]
    source: str                  # Citation
    nvda_reaction_pct: float     # 5-day stock reaction
    amd_reaction_pct: float
    notes: str                   # Analyst commentary
```

### EventStudyResult (CAR)
```python
@dataclass
class EventStudyResult:
    event_date: str
    event_title: str
    ticker: str
    car: float                   # Cumulative Abnormal Return %
    raw_return: float
    benchmark_return: float
    t_statistic: float
    p_value: float
    is_significant: bool         # p < 0.05
```

### CompetitiveShiftResult
```python
@dataclass
class CompetitiveShiftResult:
    event_date: str
    nvda_return: float
    amd_return: float
    intc_return: float
    nvda_vs_amd: float          # Spread
    winner: str                  # Best performer
```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    STREAMLIT UI                          │
│  Tab 1: Events | Tab 2: Prices | Tab 3: Comp | Tab 4: Vol │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                    DATA MODULES                          │
│  export_control_events.py  - Event database              │
│  price_data.py             - yfinance wrapper            │
│  car_analysis.py           - Event study methodology     │
│  competitor_analysis.py    - Competitive dynamics        │
│  options_data.py           - Volatility surface          │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                    EXTERNAL DATA                         │
│  Yahoo Finance (yfinance)  - Prices, options chains      │
│  Curated Events            - Manual export control DB    │
└─────────────────────────────────────────────────────────┘
```

## Key Metrics (Current)

| Metric | Value |
|--------|-------|
| Total Events | 11 |
| Date Range | 2022-08-31 to 2026-01-20 |
| Avg NVDA CAR | +0.49% |
| Significant Events | 1/11 (May 2023 earnings) |
| NVDA-AMD Correlation | ~0.75 |
| Current NVDA 30d IV | 43.9% |
| Put Skew | +5.1% |

## Future Roadmap

### Phase 2: Research Assistant
- RAG-powered Q&A on SEC filings
- Regulatory document search
- Earnings call analysis

### Phase 3: Trading Signals
- Event-driven strategy backtesting
- Options strategy generator
- Risk alerts

### Phase 4: Production
- Professional data feed (Polygon.io)
- Real-time monitoring
- Cloud deployment
