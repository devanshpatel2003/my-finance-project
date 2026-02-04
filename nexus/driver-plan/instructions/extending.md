# Extending NEXUS

## Adding a New Data Module

### 1. Create the Module

```python
# data/my_analysis.py
"""
My Analysis Module
Description of what this does
"""

import pandas as pd
from typing import List, Dict
from dataclasses import dataclass


@dataclass
class MyResult:
    """Result dataclass."""
    metric1: float
    metric2: float


def my_calculation(input_data: pd.DataFrame) -> List[MyResult]:
    """
    Main calculation function.

    Args:
        input_data: Description

    Returns:
        List of MyResult objects
    """
    results = []
    # ... calculation logic
    return results


def results_to_dataframe(results: List[MyResult]) -> pd.DataFrame:
    """Convert results to DataFrame for display."""
    if not results:
        return pd.DataFrame()

    records = [{"metric1": r.metric1, "metric2": r.metric2} for r in results]
    return pd.DataFrame(records)


# Quick test
if __name__ == "__main__":
    # Test the module
    print("Testing my_analysis...")
```

### 2. Add to app.py

```python
# Import
from data.my_analysis import my_calculation, results_to_dataframe

# Add cached loader
@st.cache_data(ttl=3600)
def load_my_results(_input_data):
    return my_calculation(_input_data)

# Add new tab
tab1, tab2, tab3, tab4, tab5 = st.tabs([
    "📋 Events", "📈 Prices", "⚔️ Compete", "🌊 Vol", "🆕 My Tab"
])

with tab5:
    st.subheader("My Analysis")
    results = load_my_results(prices)
    df = results_to_dataframe(results)
    st.dataframe(df)
```

## Adding New Events

Edit `data/export_control_events.py`:

```python
EXPORT_CONTROL_EVENTS.append(
    ExportControlEvent(
        date="2026-06-15",
        title="New Export Control Event",
        description="Description of what happened...",
        severity=Severity.HIGH,
        event_type=EventType.RESTRICTION,
        chips_affected=["B200", "H200"],
        countries_targeted=["China"],
        source="BIS Federal Register",
        nvda_reaction_pct=-5.0,  # Estimate or actual
        amd_reaction_pct=-3.0,
        notes="Analyst notes here"
    )
)
```

## Adding New Tickers

Edit `data/price_data.py`:

```python
def get_combined_prices(
    tickers: List[str] = ["NVDA", "AMD", "INTC", "SPY", "TSM", "ASML"],  # Add here
    ...
):
```

And update competitor analysis if needed.

## Adding Sidebar Controls

```python
# In app.py, within a tab
st.sidebar.markdown("---")
st.sidebar.header("My Settings")

my_param = st.sidebar.slider(
    "Parameter Name",
    min_value=1,
    max_value=100,
    value=50,
    key="my_param"  # Unique key required
)

my_choice = st.sidebar.selectbox(
    "Select Option",
    options=["A", "B", "C"],
    key="my_choice"
)
```

## Adding Plotly Charts

```python
import plotly.graph_objects as go

fig = go.Figure()

# Add trace
fig.add_trace(go.Scatter(
    x=df["date"],
    y=df["value"],
    mode="lines+markers",
    name="My Data",
    line=dict(color="#3498db", width=2),
    hovertemplate="Value: %{y:.2f}<extra></extra>"
))

# Customize layout
fig.update_layout(
    title="My Chart",
    xaxis_title="Date",
    yaxis_title="Value",
    height=400,
    hovermode="x unified"
)

# Reference lines
fig.add_hline(y=0, line_dash="dash", line_color="gray")

# Display
st.plotly_chart(fig, use_container_width=True)
```

## Adding Metrics Row

```python
col1, col2, col3, col4 = st.columns(4)

with col1:
    st.metric(
        label="Metric Name",
        value=f"{value:.2f}%",
        delta=f"{change:+.1f}%",
        delta_color="normal"  # or "inverse"
    )
```

## Testing a Module

```bash
# Run module directly
python data/my_analysis.py

# Run full app
streamlit run app.py
```

## Common Patterns

### Filtering Data
```python
# By date range
filtered = df[(df["date"] >= start) & (df["date"] <= end)]

# By category
filtered = df[df["severity"].isin(["High", "Critical"])]
```

### Loading with Progress
```python
with st.spinner("Loading data..."):
    try:
        data = load_data()
        success = True
    except Exception as e:
        st.error(f"Error: {e}")
        success = False

if success:
    # Display data
```

### Conditional Display
```python
if len(df) > 0:
    st.dataframe(df)
else:
    st.warning("No data available for selected filters.")
```

## Performance Tips

1. **Use caching:** `@st.cache_data` for data, `@st.cache_resource` for models
2. **Limit data:** Don't fetch all history if you only need recent
3. **Lazy loading:** Only load data when tab is accessed
4. **Batch requests:** Fetch multiple tickers in one call

## Debugging

```python
# Add to any module for debugging
import streamlit as st
st.write("Debug:", variable_name)  # Will show in app

# Or use print for terminal
print(f"Debug: {variable_name}")
```
