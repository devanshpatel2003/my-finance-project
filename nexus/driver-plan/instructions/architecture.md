# NEXUS Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                           │
│                     Streamlit Dashboard                          │
│  ┌──────────┬──────────┬──────────┬──────────┐                  │
│  │  Events  │  Prices  │ Compete  │   Vol    │                  │
│  │   Tab    │   Tab    │   Tab    │   Tab    │                  │
│  └──────────┴──────────┴──────────┴──────────┘                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ANALYSIS LAYER                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │ car_analysis.py │  │competitor_      │  │ options_data.py │  │
│  │                 │  │ analysis.py     │  │                 │  │
│  │ • Event studies │  │ • Win/loss      │  │ • Vol surface   │  │
│  │ • CAR calc      │  │ • Correlation   │  │ • Skew/term     │  │
│  │ • Significance  │  │ • Rel strength  │  │ • Greeks        │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                │
│  ┌─────────────────────────┐  ┌─────────────────────────────┐   │
│  │ export_control_events.py│  │      price_data.py          │   │
│  │                         │  │                             │   │
│  │ • 11 curated events     │  │ • yfinance wrapper          │   │
│  │ • Severity/type enums   │  │ • Multi-ticker fetch        │   │
│  │ • Reaction data         │  │ • Normalization             │   │
│  └─────────────────────────┘  └─────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     EXTERNAL DATA                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  yfinance   │  │  Manual DB  │  │  (Future)   │              │
│  │  • Prices   │  │  • Events   │  │  • SEC API  │              │
│  │  • Options  │  │  • Metadata │  │  • Polygon  │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

## Module Dependencies

```
app.py
├── data/export_control_events.py   # No dependencies
├── data/price_data.py              # yfinance
├── data/car_analysis.py            # price_data, scipy
├── data/competitor_analysis.py     # price_data
└── data/options_data.py            # yfinance
```

## Data Flow

### 1. Event Database Flow
```
export_control_events.py
    │
    ├── EXPORT_CONTROL_EVENTS (list of dataclass objects)
    │
    └── get_events_dataframe() → pandas DataFrame
            │
            └── Used by: app.py (Tab 1), car_analysis, competitor_analysis
```

### 2. Price Data Flow
```
price_data.py
    │
    ├── fetch_stock_data(ticker) → yfinance API
    │
    ├── get_combined_prices(tickers) → DataFrame (date × tickers)
    │
    └── normalize_prices(df, base_date) → normalized DataFrame
            │
            └── Used by: app.py (Tab 2, 3), car_analysis, competitor_analysis
```

### 3. CAR Analysis Flow
```
car_analysis.py
    │
    ├── Input: prices (DataFrame), events (DataFrame)
    │
    ├── calculate_expected_returns() → Market model (alpha, beta)
    │
    ├── run_event_study() → EventStudyResult
    │       │
    │       ├── Calculate abnormal returns
    │       ├── Sum over event window → CAR
    │       └── T-test for significance
    │
    └── run_multiple_event_studies() → List[EventStudyResult]
            │
            └── Used by: app.py (Tab 2)
```

### 4. Competitor Analysis Flow
```
competitor_analysis.py
    │
    ├── Input: prices, events
    │
    ├── calculate_window_returns() → returns per ticker
    │
    ├── analyze_competitive_shift() → List[CompetitiveShiftResult]
    │
    ├── calculate_rolling_correlation() → correlation Series
    │
    └── calculate_relative_strength() → ratio Series
            │
            └── Used by: app.py (Tab 3)
```

### 5. Options Data Flow
```
options_data.py
    │
    ├── fetch_options_chain(ticker) → (calls_df, puts_df, spot)
    │       │
    │       └── yfinance API
    │
    ├── build_vol_surface(options_df, spot) → vol surface DataFrame
    │
    ├── calculate_skew(vol_surface) → skew metrics dict
    │
    ├── calculate_term_structure(vol_surface) → ATM term structure
    │
    └── get_historical_iv(ticker) → realized vol DataFrame
            │
            └── Used by: app.py (Tab 4)
```

## Caching Strategy

```python
@st.cache_data(ttl=3600)   # 1 hour cache
def load_events():          # Event database (static)
    ...

@st.cache_data(ttl=3600)   # 1 hour cache
def load_prices():          # Historical prices (slow to change)
    ...

@st.cache_data(ttl=300)    # 5 minute cache
def load_options_data():    # Options (changes frequently)
    ...
```

## Error Handling

Each data module handles its own errors:

```python
try:
    data = yf.download(ticker, ...)
except Exception as e:
    print(f"Error fetching {ticker}: {e}")
    return empty_dataframe
```

App.py shows user-friendly messages:

```python
with st.spinner("Loading..."):
    try:
        data = load_data()
        data_loaded = True
    except Exception as e:
        st.error(f"Could not load data: {e}")
        data_loaded = False
```

## Key Design Decisions

1. **Streamlit over Dash:** Faster prototyping, simpler code
2. **yfinance over paid APIs:** Free for MVP, replaceable later
3. **In-memory events:** No database needed for 11 events
4. **Separate modules:** Each analysis type is independent
5. **Plotly over matplotlib:** Interactive charts, consistent styling
