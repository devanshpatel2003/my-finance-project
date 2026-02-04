# NEXUS API Reference

## Module: export_control_events

### Enums

```python
class Severity(Enum):
    LOW = "Low"
    MEDIUM = "Medium"
    HIGH = "High"
    CRITICAL = "Critical"

class EventType(Enum):
    RESTRICTION = "New Restriction"
    EXPANSION = "Control Expansion"
    RELAXATION = "Policy Relaxation"
    RUMOR = "Market Rumor"
    EARNINGS = "Earnings Impact"
    GUIDANCE = "Company Guidance"
```

### Classes

```python
@dataclass
class ExportControlEvent:
    date: str                         # "YYYY-MM-DD"
    title: str
    description: str
    severity: Severity
    event_type: EventType
    chips_affected: List[str]
    countries_targeted: List[str]
    source: str
    nvda_reaction_pct: Optional[float]
    amd_reaction_pct: Optional[float]
    notes: Optional[str]
```

### Functions

```python
def get_events_dataframe() -> pd.DataFrame
    """Returns all events as DataFrame with columns:
    date, title, description, severity, event_type,
    chips_affected, countries_targeted, source,
    nvda_reaction_pct, amd_reaction_pct, notes"""

def get_events_by_severity(severity: Severity) -> List[ExportControlEvent]
    """Filter events by severity level."""

def get_events_by_type(event_type: EventType) -> List[ExportControlEvent]
    """Filter events by event type."""

def get_event_summary() -> Dict
    """Returns summary statistics."""
```

---

## Module: price_data

### Functions

```python
def fetch_stock_data(
    tickers: List[str],
    start_date: str,
    end_date: str
) -> Dict[str, pd.DataFrame]
    """Fetch OHLCV data from yfinance.

    Args:
        tickers: List of ticker symbols
        start_date: "YYYY-MM-DD"
        end_date: "YYYY-MM-DD"

    Returns:
        Dict mapping ticker to DataFrame
    """

def get_combined_prices(
    tickers: List[str] = ["NVDA", "AMD", "INTC", "SPY"],
    start_date: str = "2022-01-01",
    end_date: str = None
) -> pd.DataFrame
    """Get combined close prices.

    Returns:
        DataFrame with date index, ticker columns
    """

def normalize_prices(
    prices: pd.DataFrame,
    base_date: str = None
) -> pd.DataFrame
    """Normalize to 100 at base date.

    Args:
        prices: Price DataFrame
        base_date: "YYYY-MM-DD" or None for first date
    """

def calculate_returns(
    prices: pd.DataFrame,
    period: int = 1
) -> pd.DataFrame
    """Calculate N-day returns as percentages."""
```

---

## Module: car_analysis

### Classes

```python
@dataclass
class EventStudyResult:
    event_date: str
    event_title: str
    ticker: str
    car: float                    # Cumulative Abnormal Return %
    raw_return: float
    benchmark_return: float
    t_statistic: float
    p_value: float
    is_significant: bool          # p < 0.05
    window_start: str
    window_end: str
    estimation_window_days: int
```

### Functions

```python
def run_event_study(
    prices: pd.DataFrame,
    event_date: str,
    event_title: str,
    ticker: str = "NVDA",
    benchmark: str = "SPY",
    event_window_start: int = -1,
    event_window_end: int = 5,
    estimation_window: int = 120
) -> EventStudyResult
    """Run event study for single event.

    Args:
        prices: Price DataFrame
        event_date: Event date
        event_title: Event name
        ticker: Stock to analyze
        benchmark: Market benchmark
        event_window_start: Days before event
        event_window_end: Days after event
        estimation_window: Days for beta estimation
    """

def run_multiple_event_studies(
    prices: pd.DataFrame,
    events: pd.DataFrame,
    ticker: str = "NVDA",
    benchmark: str = "SPY",
    event_window: Tuple[int, int] = (-1, 5)
) -> List[EventStudyResult]
    """Run event studies for all events."""

def results_to_dataframe(
    results: List[EventStudyResult]
) -> pd.DataFrame
    """Convert results to display DataFrame."""
```

---

## Module: competitor_analysis

### Classes

```python
@dataclass
class CompetitiveShiftResult:
    event_date: str
    event_title: str
    event_severity: str
    nvda_return: float
    amd_return: float
    intc_return: float
    spy_return: float
    nvda_vs_amd: float            # NVDA - AMD
    nvda_vs_intc: float
    amd_vs_intc: float
    nvda_alpha: float             # vs SPY
    amd_alpha: float
    intc_alpha: float
    winner: str                   # Best performer
```

### Functions

```python
def analyze_competitive_shift(
    prices: pd.DataFrame,
    events: pd.DataFrame,
    window_start: int = -1,
    window_end: int = 5
) -> List[CompetitiveShiftResult]
    """Analyze competitive dynamics around events."""

def get_competitive_summary(
    results: List[CompetitiveShiftResult]
) -> Dict
    """Get summary statistics including win counts."""

def calculate_rolling_correlation(
    prices: pd.DataFrame,
    ticker1: str = "NVDA",
    ticker2: str = "AMD",
    window: int = 30
) -> pd.Series
    """Calculate rolling correlation between tickers."""

def calculate_relative_strength(
    prices: pd.DataFrame,
    ticker: str = "NVDA",
    benchmark: str = "AMD"
) -> pd.Series
    """Calculate price ratio (relative strength)."""
```

---

## Module: options_data

### Functions

```python
def fetch_options_chain(
    ticker: str = "NVDA"
) -> Tuple[pd.DataFrame, pd.DataFrame, float]
    """Fetch live options chain.

    Returns:
        Tuple of (calls_df, puts_df, spot_price)
    """

def build_vol_surface(
    options_df: pd.DataFrame,
    spot_price: float,
    option_type: str = 'put'
) -> pd.DataFrame
    """Build IV surface DataFrame.

    Returns:
        DataFrame with: strike, expiration, days_to_expiry,
        moneyness, implied_vol, bid, ask, volume, open_interest
    """

def calculate_skew(
    vol_surface: pd.DataFrame,
    days_to_expiry: int = 30
) -> Dict
    """Calculate volatility skew.

    Returns:
        Dict with: skew, atm_vol, otm_put_vol, days_to_expiry
    """

def calculate_term_structure(
    vol_surface: pd.DataFrame
) -> pd.DataFrame
    """Calculate ATM volatility term structure.

    Returns:
        DataFrame with: days_to_expiry, implied_vol, volume, open_interest
    """

def get_historical_iv(
    ticker: str = "NVDA",
    period: str = "1y"
) -> pd.DataFrame
    """Get historical realized volatility.

    Returns:
        DataFrame with: date, close, rv_20, rv_60
    """
```

---

## Streamlit App (app.py)

### Cached Loaders

```python
@st.cache_data(ttl=3600)
def load_events() -> pd.DataFrame

@st.cache_data(ttl=3600)
def load_prices() -> pd.DataFrame

@st.cache_data(ttl=3600)
def load_car_results(_prices, _events, ticker, window) -> List[EventStudyResult]

@st.cache_data(ttl=3600)
def load_competitor_results(_prices, _events, window) -> List[CompetitiveShiftResult]

@st.cache_data(ttl=300)
def load_options_data(ticker) -> Tuple[pd.DataFrame, pd.DataFrame, float]

@st.cache_data(ttl=3600)
def load_historical_vol(ticker) -> pd.DataFrame
```

### Tab Structure

- **Tab 1:** Event Database
- **Tab 2:** Price Reaction + CAR
- **Tab 3:** Competitor Analysis
- **Tab 4:** Volatility Surface
