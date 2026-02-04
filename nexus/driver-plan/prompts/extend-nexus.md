# Prompt: Extend NEXUS

Copy this prompt to add new features to NEXUS.

---

## Context

I have a working Streamlit dashboard called NEXUS that analyzes Nvidia export controls. The current system has:

1. **Event Database** - 11 BIS export control events with severity ratings
2. **Price Reaction** - CAR analysis showing stock reactions to events
3. **Competitor Analysis** - NVDA vs AMD vs INTC competitive dynamics
4. **Volatility Surface** - Options IV analysis with skew/term structure

Tech stack: Python, Streamlit, Plotly, pandas, yfinance, scipy

## Your Task

I want to add: [DESCRIBE YOUR FEATURE]

## Questions to Answer First

Before implementing, please clarify:

1. **Data Source:** What data does this feature need?
   - [ ] Existing event database
   - [ ] Price data (yfinance)
   - [ ] Options data
   - [ ] New external data (specify: _____)

2. **UI Location:** Where should this appear?
   - [ ] New tab
   - [ ] Add to existing tab (which one?)
   - [ ] Sidebar widget
   - [ ] Modal/popup

3. **Interaction:** How will users interact?
   - [ ] View only (no inputs)
   - [ ] Filters/dropdowns
   - [ ] Text input
   - [ ] Date selection
   - [ ] File upload

4. **Dependencies:** What new libraries are needed?
   - [ ] None (use existing)
   - [ ] New Python packages (list them)
   - [ ] External API (which one?)

## Implementation Guidelines

1. Create new module in `data/` for business logic
2. Keep UI code in `app.py` (add new tab or extend existing)
3. Use `@st.cache_data` for expensive operations
4. Follow existing patterns for Plotly charts
5. Add to `requirements.txt` if new dependencies

## Code Structure Reference

```
nexus/
├── app.py                      # Main Streamlit app (add tab here)
├── data/
│   ├── export_control_events.py  # Event database
│   ├── price_data.py             # yfinance wrapper
│   ├── car_analysis.py           # Event study calculations
│   ├── competitor_analysis.py    # Competitive metrics
│   └── options_data.py           # Vol surface calculations
└── requirements.txt
```

## Example Features to Add

### A. RAG Research Assistant
- Use LangChain + OpenAI embeddings
- Ingest SEC filings for NVDA/AMD
- Add chat interface in new tab
- Query: "What did Jensen say about China?"

### B. Backtesting Module
- Use VectorBT for vectorized backtesting
- Strategy: Buy puts before restriction events
- Show P&L curve, Sharpe ratio, drawdowns

### C. Trading Signals
- Detect unusual options activity
- Alert when put skew exceeds threshold
- Calculate expected move from IV

### D. Professional Data Feed
- Replace yfinance with Polygon.io
- Add real-time price updates
- WebSocket for live data

---

Please implement [FEATURE] following these guidelines.
