# Revolving Credit Facility & Interest Rate Exposure Model

**[Live app](https://revolving-credit-facility---interest-rate-exposure-model-vjwou.streamlit.app)**

Simulates a corporate revolver: automatic draws and repayments, floating-rate interest, unused commitment fees, a swap hedge, and DSCR covenant tests under rate shocks.

![Interest cost under rate shocks](assets/interest_by_rate_shock.svg)

## Results

- **A +100 bps shock raises revolver interest by about 14%** ($8,050 to $9,200) over the forecast period
- **Unused commitment fees are the bigger cost driver** at this level of usage
- **Covenants hold:** DSCR stays above 5.5x in every scenario

## How It Works

1. **Inputs:** revolver terms (base rate, spread, fees, limit, cash target)
2. **Revolver:** a liquidity forecast drives automatic draws and repayments
3. **Costs:** interest on the drawn balance plus fees on the unused portion
4. **Hedge:** a fixed-rate swap covers a chosen share of the balance
5. **Covenants:** DSCR is tested under base, +25, +50 and +100 bps cases, with Excel export per scenario

## Run It

```bash
cd revolver-model
pip install streamlit pandas plotly openpyxl
streamlit run ui/streamlit_app.py
```

```
revolver-model/model/     financial logic and scenarios
revolver-model/ui/        Streamlit app
revolver-model/outputs/   Excel exports
```

Feature list and full design notes: [METHODOLOGY.md](METHODOLOGY.md)
