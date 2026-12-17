# DCF Valuation Model

## About

I plan to switch to a finance degree next year. This is my practice for applying valuation models to real world companies.

The model is a discounted cash flow (DCF) valuation built from a company's 10-K financials for FY2019 to FY2021, with free cash flow forecast out to FY2026.

Files:

- [model/DCF model Completed.xlsx](<model/DCF model Completed.xlsx>): the finished model
- [model/DCF_Model.xlsx](model/DCF_Model.xlsx): the earlier version, kept for comparison

## Results

- WACC: 6.24%
- Terminal growth rate: 3%
- Enterprise value: $172.6B
- Equity value: $176.8B
- Implied share price: $397.79

The terminal value is 86% of enterprise value. That's high, because the WACC is only about 3 points above the growth rate, so the share price depends a lot on those two inputs. The sensitivity table on the DCF complete sheet shows the price for WACC and growth rates 0.5% and 1% either side of the base case.

## Sheets

- Walkthrough: my notes on each part of the model in order, covering what it means, the formulas and cells used, how to fill it in from an annual report, and one common mistake
- Change Log: every cell changed from the earlier version, with the old and new formula and the reason
- Definitions: notes on DCF, valuation, cost of equity, cost of debt, WACC and other terms
- DCF Model: the steps of a DCF with formulas and practice examples
- Income Statement, Balance Sheet, Cash Flow Statement: the company's financials from the 10-K, with check rows that confirm the balance sheet balances and the cash ties out
- Forecasting FCF: unlevered free cash flow and the 5 year forecast
- Fixed Assets: PP&E, D&A and CapEx schedule
- Net Working Capital: working capital schedule
- WACC: cost of equity (CAPM), cost of debt and WACC
- DCF complete: discounting, terminal value, equity value, implied share price and the sensitivity table
- Source of Info: where each input comes from, with the inputs that have no source marked in red

## Fixes in the completed version

- WACC no longer applies the tax rate to the cost of debt twice
- The terminal value formula has the brackets it needs: FCF × (1 + g) / (WACC − g)
- The working capital forecast includes other current assets
- PP&E leaves out lease right-of-use assets, so backed-out CapEx is no longer inflated
- Cash in the equity bridge includes short-term investments
- The sensitivity table recalculates the full DCF in every cell, and its centre cell equals the base case

## Assumptions

- Revenue growth: 10%, 10%, 9%, 7%, 5% (FY2022 to FY2026)
- CapEx: 15% of beginning PP&E
- Risk free rate: 3.1% (10 year Treasury)
- Expected market return: 7.8%
- Beta: 0.70
- Tax rate: 21%
- Terminal growth rate: 3%
- Diluted shares outstanding: 444.3M

Diluted shares come from the income statement. The other assumptions have no source document, and the Source of Info sheet marks them.
