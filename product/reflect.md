# NEXUS — Project Reflections

## Project Summary

**Product:** NEXUS - Nvidia Export Controls Research & Trading System
**Sections:** 4 (Event Database, Price Reaction, Competitor Analysis, Volatility Surface)
**Tech Stack:** Python + Streamlit + Plotly + yfinance + scipy
**Total Code:** ~1,910 lines across 6 Python files
**Build Time:** Single session

## What Worked Well

### 1. Show Don't Tell Methodology
Building each section and running it immediately created fast feedback loops. Seeing the dashboard update after each change kept momentum high.

### 2. Right Tech Stack for Quant Work
Python + Streamlit was the correct choice over TypeScript/React. For data analysis and visualization, the Python ecosystem is unmatched:
- pandas for data manipulation
- Plotly for interactive charts
- scipy for statistical tests
- yfinance for free market data

### 3. Modular Architecture
Separating concerns into distinct data modules (`car_analysis.py`, `competitor_analysis.py`, etc.) made:
- Each section independently testable
- Code reusable across tabs
- Debugging straightforward

### 4. Curated Event Database
Hand-curating the 11 export control events with metadata (severity, chips affected, sources) created a foundation that every analysis built upon.

### 5. DRIVER Workflow
The DEFINE → REPRESENT → IMPLEMENT → VALIDATE → EVOLVE flow provided structure without bureaucracy. Research (分头研究) before building prevented reinventing wheels.

## Challenges & Learnings

### Challenge 1: CAR Analysis Edge Cases
Initial implementation had bugs with event window indexing when events fell on weekends or outside the price data range.

**Lesson:** Always handle edge cases for date alignment in financial data. Use `get_indexer(method='nearest')` for robust date matching.

### Challenge 2: Options Data Availability
Live options chains require market hours and active trading. The volatility surface tab fails gracefully but shows less data outside trading hours.

**Lesson:** For options analysis, either cache data during market hours or use a paid data source with historical options.

### Challenge 3: Future Event Estimates
Events in 2025-2026 have estimated (not actual) stock reactions since they haven't occurred yet.

**Lesson:** Clearly label estimated vs actual data. Consider removing future events or marking them differently.

### Challenge 4: Statistical Significance
Only 1 of 11 events showed statistically significant CAR (May 2023 earnings). This is actually correct — most individual events don't have enough power.

**Lesson:** Need to aggregate events by type for meaningful significance testing, not analyze individually.

## Tech Stack Retrospective

### What Worked

| Tool | Why It Worked |
|------|---------------|
| **Streamlit** | Instant feedback, built-in caching, tabs work well |
| **Plotly** | 3D surfaces, hover interactions, consistent styling |
| **pandas** | Financial data manipulation is effortless |
| **scipy.stats** | T-tests, regressions, all statistical tests available |
| **dataclasses** | Clean data structures, type hints help |

### What Didn't Work Well

| Tool | Issue |
|------|-------|
| **yfinance** | Rate limits, occasional failures, no guaranteed uptime |
| **Streamlit multipage** | Considered but single-page with tabs was simpler |

### Next Time, Use Instead

| Used | Should Have Used | Why |
|------|------------------|-----|
| yfinance (MVP) | Polygon.io (production) | Reliable, institutional-grade |
| In-memory events | SQLite/PostgreSQL | Better for >50 events |
| Manual curation | sec-api | Automated SEC filing ingestion |

## Time Analysis

**Time Well Spent:**
- Researching libraries upfront (分头研究) — avoided reinventing CAR calculations
- Building modular data layers — made adding sections fast
- Using Streamlit caching — prevented repeated API calls

**Time Wasted On:**
- Initial CAR bug — should have tested edge cases first
- Overthinking options analysis — yfinance provides IV directly, no need for vollib

**Would Have Saved Time:**
- Starting with a simpler 2-section MVP before adding complexity
- Testing data modules in isolation before integrating into Streamlit

## Libraries & Tools to Remember

### Always Use for Quant Work
- **Streamlit** — For dashboards and prototypes
- **Plotly** — For interactive financial charts
- **pandas** — Data manipulation standard
- **scipy.stats** — Statistical testing
- **dataclasses** — Clean data structures

### Consider Using
- **Polygon.io** — When yfinance isn't reliable enough
- **VectorBT** — For backtesting (didn't use but would for Phase 2)
- **LangChain** — For RAG research assistant (Phase 2)

### Avoid
- **TypeScript for quant** — Python ecosystem is vastly superior
- **Complex React apps** — Streamlit is simpler for data tools
- **Building from scratch** — Check if a library exists first

## Reusable Patterns

### Pattern 1: Event Study Framework
```python
@dataclass
class EventStudyResult:
    car: float
    t_statistic: float
    is_significant: bool

def run_event_study(prices, event_date, ticker, window):
    # Market model estimation
    # Abnormal return calculation
    # Significance testing
    return EventStudyResult(...)
```
**Applies to:** Any event-driven analysis (earnings, M&A, regulatory)

### Pattern 2: Streamlit Tab + Cached Data
```python
@st.cache_data(ttl=3600)
def load_data():
    return expensive_operation()

tab1, tab2 = st.tabs(["Tab 1", "Tab 2"])
with tab1:
    data = load_data()
    st.plotly_chart(fig)
```
**Applies to:** Any multi-view dashboard

### Pattern 3: Normalized Price Comparison
```python
def normalize_prices(prices, base_date):
    base = prices.loc[base_date]
    return (prices / base) * 100
```
**Applies to:** Any relative performance analysis

### Pattern 4: Competitive Dynamics
```python
@dataclass
class CompetitiveResult:
    ticker1_return: float
    ticker2_return: float
    spread: float
    winner: str
```
**Applies to:** Peer group analysis, pair trading

## Notes for Future Projects

1. **Start with data** — The event database was the foundation everything built on
2. **Show don't tell** — Build and run before explaining
3. **Modular > Monolithic** — Separate modules are easier to test and extend
4. **Free data for MVP, paid for production** — yfinance → Polygon.io migration path
5. **Python for quant, always** — The ecosystem advantage is too large to ignore
6. **DRIVER workflow works** — Research → Plan → Build → Validate → Export

## Metrics

- **Lines of Code:** 1,910
- **Data Modules:** 5
- **Dashboard Tabs:** 4
- **Export Control Events:** 11
- **Dependencies:** 6 (streamlit, pandas, plotly, numpy, yfinance, scipy)

---

*Captured using DRIVER | 2026-02-03*
