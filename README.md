# Natural Gas Price Forecasting and Storage Contract Pricing

**Business questions:** What is natural gas worth on any given date, past or future? And is a given gas storage contract profitable?

Completed as part of the **JPMorgan Chase & Co. Quantitative Research virtual experience on Forage** (a job simulation).

## Key results
- **Trend:** prices rose by about **$0.47/MMBtu per year** over Oct 2020 – Sep 2024.
- **Seasonality:** clear winter highs and summer lows. January runs about **$0.66 above trend** and June about **$0.60 below**, which favours buying in summer and selling in winter.
- **Forecast:** the model extends prices 12 months beyond the data (for example, an estimated $12.95 for 31 Jan 2025).
- **Contract pricing:** a sample contract (inject 20,000 MMBtu in May 2024, withdraw in December 2024) is valued at about **$19,946 profit** after storage and transport costs.

## Data
`Nat_Gas.csv`: 48 month-end natural gas prices from 31 Oct 2020 to 30 Sep 2024 (range $9.84 – $12.80).

## Approach
1. **Explore:** plot the price series and the average price by calendar month to confirm the seasonal cycle.
2. **Model the price:** price = linear trend + monthly seasonal adjustment, where each month's adjustment is the average residual from the trend.
3. **Estimate any date:** cubic-spline interpolation for dates inside the data; trend plus seasonality for dates up to a year ahead.
4. **Price a storage contract:** take injection and withdrawal dates, volumes, storage capacity and costs (storage, injection/withdrawal and transport fees), and return the contract's net value.

## Files
| File | What it does |
|---|---|
| `Natural_gas_finder.ipynb` | Price analysis, seasonal pattern, trend + seasonality model, 12-month extrapolation and an interactive price lookup |
| `price_prection_model.ipynb` | Storage contract pricing prototype built on the price model |
| `Nat_Gas.csv` | Monthly price data |

## How to run
1. `pip install pandas numpy scipy scikit-learn matplotlib`
2. Open either notebook in Jupyter and run all cells. `Nat_Gas.csv` must be in the same folder.

## Tools
Python (pandas, NumPy, SciPy, scikit-learn, Matplotlib), Jupyter
