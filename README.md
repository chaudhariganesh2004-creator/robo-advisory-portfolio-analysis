# Robo-advisory and portfolio rebalancing

Compare three investor risk profiles across five Indian stocks and two ETFs using volatility, Sharpe ratios and rebalancing trades.

[View notebook](robo-advisory.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/chaudhariganesh2004-creator/robo-advisory-portfolio-analysis/blob/main/robo-advisory.ipynb)

## Comparing allocations

The notebook downloads five years of adjusted prices from Yahoo Finance. It compares aggressive, moderate and conservative allocations and estimates the trades required to restore target weights after prices change.

![Volatility and estimated annual returns for three portfolios](assets/results.png)

Estimated annual returns in the saved run differed by less than 0.10 percentage points. Annualised volatility ranged from 6.21% to 13.79%. The chart uses a narrow vertical scale. The five-year window moves with the run date.

## Exports

Use a fresh Google Colab session. The setup cell upgrades packages and may trigger dependency warnings. The last cell uses `google.colab.files` to download eight CSV tables and three charts in a ZIP file.

## Get started

Open the notebook in Colab with internet access and run the cells in order. The export step requires Colab. The project writes files under `/content/Robo_Advisor_Project`.

---

MBA FinTech · GTU FT 11 · Educational exercise
