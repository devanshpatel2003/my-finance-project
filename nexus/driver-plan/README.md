# NEXUS: Nvidia Export Controls Research & Trading System

**Export Package** | Generated 2026-02-03

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Run the dashboard
streamlit run app.py

# Open browser to http://localhost:8501
```

## What's Included

```
driver-plan/
├── README.md                    # This file
├── product-overview.md          # Full product specification
│
├── prompts/                     # Ready-to-use prompts
│   ├── extend-nexus.md          # Prompt to add new features
│   └── production-deploy.md     # Prompt for production deployment
│
├── instructions/                # Implementation guides
│   ├── architecture.md          # System architecture
│   └── extending.md             # How to add features
│
├── data/                        # Data modules
│   ├── export_control_events.py # Event database
│   ├── price_data.py            # Price fetching
│   ├── car_analysis.py          # CAR calculations
│   ├── competitor_analysis.py   # Competitive dynamics
│   └── options_data.py          # Volatility surface
│
└── docs/                        # Documentation
    ├── validation.md            # Validation report
    └── api-reference.md         # Module API reference
```

## Core Capabilities

| Section | Description | Key Features |
|---------|-------------|--------------|
| Event Database | BIS export control timeline | 11 events, severity ratings, filters |
| Price Reaction | CAR analysis | Normalized prices, event overlays, abnormal returns |
| Competitor Analysis | NVDA vs AMD vs INTC | Win rates, correlation, relative strength |
| Volatility Surface | Options intelligence | 3D surface, skew, term structure |

## Tech Stack

- **UI:** Streamlit
- **Data:** pandas, numpy, yfinance
- **Visualization:** Plotly
- **Analysis:** scipy (CAR statistics)

## Key Findings

1. **CAR Analysis:** Average CAR across export events = +0.49%
2. **Competitor Dynamics:** AMD outperforms NVDA in 29% of restriction events
3. **Volatility:** Current NVDA 30d ATM IV = 43.9%, Put skew = +5.1%

## Extending NEXUS

See `prompts/extend-nexus.md` for ready-to-use prompts to add:
- RAG-powered research assistant
- Backtesting module
- Trading signal generation
- Professional data feed integration

## License

Educational use. Not financial advice.
