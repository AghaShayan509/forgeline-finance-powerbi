# KPI definitions

All values are EUR unless noted. Expenses, capex and financing outflows use a signed convention: positive inflows/revenue, negative expenses/outflows.

| KPI | Model measure / calculation |
|---|---|
| Revenue | Actual ledger restricted to Sales group |
| Gross profit | Revenue + signed COGS |
| EBITDA | Revenue + COGS + OPEX |
| EBIT | EBITDA + signed depreciation and amortization |
| Net income | EBIT + signed interest + signed tax |
| Gross margin | Gross profit / Revenue |
| EBITDA margin | EBITDA / Revenue |
| Net margin | Net income / Revenue |
| Actual vs budget | Actual − Budget |
| Variance % | (Actual − Budget) / ABS(Budget) |
| Margin variance pp | 100 × (Actual margin − Budget margin) |
| YoY growth | (Current − Prior year) / ABS(Prior year) |
| Operating cash flow | Cash movements in categories 1, 2 and 3 |
| Free cash flow | Operating cash flow + signed capex |
| Cash conversion | Operating cash flow / EBITDA |
| Opening cash | Initial cash plus all movements before selected period start |
| Closing cash | Initial cash plus all movements through selected period end |

Representative DAX expressions, matching the model:

```dax
Selected FY = SELECTEDVALUE('Date'[Year], 2026)
Revenue = CALCULATE([Actual], 'Account'[Group] = "Sales")
Gross Profit = [Revenue] + [COGS]
EBITDA = [Revenue] + [COGS] + [OPEX]
EBIT = [Revenue] + [COGS] + [OPEX] + [D&A]
Net Income = [Revenue] + [COGS] + [OPEX] + [D&A] + [Interest] + [Tax]
EBITDA Margin = DIVIDE([EBITDA], [Revenue])
Revenue Variance % = DIVIDE([Revenue vs Budget], ABS([Revenue Budget]))
Signed Variance = [Actual] - [Budget]
Free Cash Flow = [Operating Cash Flow] + [Capex]
Cash Conversion = DIVIDE([Operating Cash Flow], [EBITDA])
```

The full measure catalog is in `ExecutiveFinance.SemanticModel/model.bim`. The P&L uses a disconnected statement-line table and context-sensitive measures; SVG status icons and KPI cards are derived from DAX measures. Unlike flows, cash balances are point-in-time stocks and should not be summed across dates.
