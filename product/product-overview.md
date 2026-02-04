# NEXUS: Nvidia Export Controls Research & Trading System

## The Problem

**Nvidia's AI-chip export controls represent a paradigm shift in tech investing** — geopolitical risk has become the dominant factor driving semiconductor valuations. Yet:

1. **Fragmented information** — Export control announcements (BIS), earnings, competitor moves, and hyperscaler CapEx are scattered across SEC filings, news, and regulatory sites
2. **Delayed reaction** — Retail and even institutional investors often miss the immediate trading implications of regulatory changes
3. **No integrated analysis** — Traditional equity research doesn't model the cascading effects: export ban → revenue impact → competitor gain → hyperscaler CapEx shift
4. **Options mispricing** — Event-driven volatility around policy announcements creates exploitable mispricings

**Who has this pain:**
- Equity analysts covering semiconductors
- Macro strategists modeling US-China decoupling
- Options traders seeking event-driven alpha
- Portfolio managers with AI infrastructure exposure

## Success Looks Like

1. **Query the system:** "What's the revenue impact if H200 exports to China are fully banned?"
   → Get a structured answer with source attribution, earnings model adjustment, and competitor analysis

2. **Event alert:** When BIS announces new export controls, automatically:
   → Calculate expected stock price impact (CAR analysis)
   → Generate options strategy recommendations
   → Update competitive moat assessment

3. **Backtest strategies:** "Show me P&L if I bought NVDA puts before every export control announcement since 2022"
   → See historical performance with stress tests

4. **Interactive dashboard:** Real-time view of:
   → NVDA/AMD/INTC relative performance
   → Export control timeline with stock price overlay
   → Options volatility surface with event premium highlighted
   → AI CapEx tracker (hyperscaler spend trends)

## Building On (Existing Foundations)

### Data & Research
- **sec-api / EdgarTools** — SEC filings (10-K, 10-Q, 8-K) for NVDA, AMD, hyperscalers
- **yfinance** — Historical price data (MVP); Polygon.io for production
- **NewsAPI / GDELT** — Geopolitical news and regulatory announcements
- **Ken French Data Library** — Factor returns for abnormal return calculations

### Event Analysis
- **event-study-toolkit** — CAR (Cumulative Abnormal Returns) calculations
- **statsmodels** — Fama-French 3-factor model for expected returns
- **scipy** — Statistical significance testing

### Options & Trading
- **vollib / py_vollib_vectorized** — Options pricing (Black-Scholes, Greeks)
- **VectorBT** — Vectorized backtesting for strategy simulation
- **Plotly** — Interactive volatility surfaces and P&L charts

### Knowledge Base
- **LangChain** — RAG orchestration for document Q&A
- **pgvector / Pinecone** — Vector storage for semantic search
- **PostgreSQL** — Structured financial data storage

### Existing Codebase
- **Case2_ChatGPT** — Entropy analysis, creative destruction framework, yfinance patterns
- **validate_thesis.py** — Stock data fetching, return calculations, divergence analysis

## The Unique Part (What We're Building)

### 1. Export Control Event Database
- Structured timeline of all BIS AI-chip export control announcements (2022-present)
- Categorization: scope (chips affected), severity (license types), target (countries)
- Linked to stock price reactions and earnings revisions

### 2. Regulatory Impact Model
- Revenue-at-risk calculator: % of NVDA/AMD revenue exposed to controlled markets
- Competitive shift model: How does AMD/Intel gain when NVDA is restricted?
- CapEx cascade: How do hyperscalers adjust AI infrastructure spend?

### 3. Event-Driven Trading Signals
- Pre-announcement volatility detection (unusual options activity)
- CAR-based expected move calculations
- Options strategy generator: straddles, spreads, protective puts based on event type

### 4. RAG-Powered Research Assistant
- Query SEC filings and regulatory documents naturally
- "What did Jensen Huang say about China revenue in the last earnings call?"
- Source attribution and confidence scoring

### 5. Scenario Stress Testing
- Monte Carlo P&L simulation under different regulatory scenarios
- Portfolio stress tests: "What if all China AI revenue goes to zero?"
- Correlation breakdown analysis during crisis events

## Tech Stack

```
┌─────────────────────────────────────────────────────────┐
│                    PRESENTATION                          │
│  Streamlit Dashboard (MVP) → Dash (Production)          │
│  - Real-time price charts (Plotly)                      │
│  - Event timeline visualization                         │
│  - Options vol surface                                  │
│  - Chat interface for research Q&A                      │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                    ANALYSIS ENGINE                       │
│  Python + NumPy + Pandas + SciPy                        │
│  - Event study (CAR calculations)                       │
│  - Options pricing (vollib)                             │
│  - Backtesting (VectorBT)                               │
│  - Factor models (statsmodels)                          │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                    KNOWLEDGE BASE                        │
│  LangChain + pgvector/Pinecone                          │
│  - SEC filings (embedded)                               │
│  - Export control documents                             │
│  - Earnings transcripts                                 │
│  - News articles                                        │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                    DATA LAYER                            │
│  PostgreSQL + Redis (cache)                             │
│  - Price history (OHLCV)                                │
│  - Event database (export controls)                     │
│  - Earnings calendar                                    │
│  - Competitor metrics                                   │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                    DATA INGESTION                        │
│  - sec-api / EdgarTools (SEC filings)                   │
│  - yfinance / Polygon.io (prices)                       │
│  - NewsAPI / custom scrapers (regulatory news)          │
│  - Manual curation (export control events)              │
└─────────────────────────────────────────────────────────┘
```

## Key Export Control Events (Reference Data)

| Date | Event | Severity | NVDA Impact |
|------|-------|----------|-------------|
| 2022-08-31 | A100/H100 export restrictions announced | High | -7% week |
| 2022-10-07 | Sweeping China chip controls | Critical | -15% month |
| 2023-10-17 | Controls expanded to more chips | High | -5% week |
| 2024-01-XX | H200 restrictions rumored | Medium | Volatility spike |
| 2025-XX-XX | "Presumption of Denial" policy | Critical | TBD |
| 2026-01-XX | Policy shifted to "Case-by-Case" | Medium | Relief rally |

## Open Questions

1. **Data licensing** — Should we use yfinance (free but unreliable) or Polygon.io (paid but institutional)?
2. **LLM choice** — Claude API (better reasoning) vs OpenAI (faster embeddings) vs local (privacy)?
3. **Scope of MVP** — Start with analysis dashboard only, or include trading signal generation?
4. **Regulatory scraping** — Build custom BIS scraper or rely on news API for announcements?
5. **Backtest realism** — Include transaction costs and slippage, or keep MVP simple?

## Success Metrics

- **Research quality:** Can answer complex regulatory questions with source attribution
- **Event detection:** <1 hour latency from BIS announcement to alert
- **Strategy performance:** Backtest shows positive risk-adjusted returns on event trades
- **User experience:** Analyst can go from question to insight in <5 minutes
