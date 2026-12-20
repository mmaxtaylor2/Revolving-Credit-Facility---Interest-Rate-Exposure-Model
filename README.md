# Revolving Credit Facility & Interest Rate Exposure

**Skills:** Python (pandas, Plotly, openpyxl) · Streamlit · revolver mechanics · interest rate swaps · DSCR testing

**Keywords:** Revolving credit facility · Interest rate risk · Hedging · Debt service coverage · Treasury management

**[Live app](https://revolving-credit-facility---interest-rate-exposure-model-vjwou.streamlit.app)**

I built a corporate revolver that draws and repays automatically from a cash forecast, then charges floating-rate interest, fees on the unused amount and a swap on part of the balance. I ran it under four rate cases to see what actually drives the cost.

![Interest cost under rate shocks](assets/interest_by_rate_shock.svg)

**What I found**
- **A +100 bps shock raises revolver interest by about 14%,** from $8,050 to $9,200 over the forecast
- **Fees on the unused commitment cost far more than interest** at this level of borrowing ($174K vs. about $8K)
- **DSCR never drops below 5.5x,** even in the +100 bps case, so the lender tests hold

**Run it:**
```bash
cd revolver-model
pip install streamlit pandas plotly openpyxl
streamlit run ui/streamlit_app.py
```

**Notes:** the four cases are base, +25, +50 and +100 bps, each exported to Excel in `revolver-model/outputs/`. Design notes: [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["Facility terms<br/>rate, spread, fees"]
    S1["Cash forecast"]
    S2["Auto draws<br/>and repayments"]
    S3["Interest, fees<br/>and swap"]
    S4["DSCR tests<br/>4 rate cases"]
    S0 --> S1 --> S2 --> S3 --> S4
```
