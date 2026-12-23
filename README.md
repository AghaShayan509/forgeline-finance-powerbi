# ForgeLine Finance | Executive Finance Dashboard

https://github.com/user-attachments/assets/8a4921fa-2912-4859-a251-03ce2dd14647

[**Download the 60-second walkthrough (MP4)**](https://github.com/AghaShayan509/forgeline-finance-powerbi/raw/refs/heads/main/media/ForgeLine-Finance-Portfolio.mp4) · [English captions](media/ForgeLine-Finance.en.srt)

A native Power BI portfolio project showing how an executive finance team can monitor financial performance, explain budget variance, and understand cash movements through a single interactive report.

**Data:** Synthetic, illustrative business data in EUR for fiscal years 2025 and 2026. ForgeLine Finance is a fictional company; no confidential employer data is included.

## Report preview


### 1. Finance overview

![Finance overview](screenshots/01-finance-overview.png)

Revenue, EBITDA, net margin and free cash flow; monthly revenue versus costs; cash position; profitability and budget status by business unit.

### 2. Profit & loss

![Profit and loss](screenshots/02-profit-and-loss.png)

Management income statement, actual-versus-budget variance, gross profit and EBITDA trends, and net income by business unit.

### 3. Budget performance

![Budget performance](screenshots/03-budget-performance.png)

Monthly EBITDA variance, account-level variance drivers, and business-unit scorecards with above/below-plan indicators.

### 4. Cash flow

![Cash flow](screenshots/04-cash-flow.png)

Opening and closing cash, operating cash and free cash flow, cash conversion, and the movement bridge from net income through working capital, capex and financing.

### 5. Data model

![Data model and financial definitions](screenshots/05-data-model.png)

A visual overview of the report's underlying tables, business definitions and data quality checks. The SVG diagram is a documentation visual rather than a live relationship editor.

## Data model (star schema)

![ForgeLine Finance semantic model: tables, keys and six active one-to-many relationships](Documentation/Data-Model-Diagram.svg)

The Ledger and Cash Movements fact tables share Date and Business Unit dimensions; Account and Cash Flow Category are dedicated dimensions. P&L Lines and Finance Measures are disconnected tables used for statement presentation and calculations. All six relationships are active and filter from dimension to fact.

[View the relationship diagram](Documentation/Data-Model-Diagram.svg) · [Read the model documentation](Documentation/Data-Model.md)

## Technical architecture

- Eight tables: Date, Business Unit, Account, P&L Lines, Cash Flow Category, Ledger, Cash Movements, and Finance Measures.
- 1,920 monthly ledger account/scenario rows; 480 monthly cash-movement rows.
- Six model relationships connect the Ledger and Cash Movements fact tables to their shared dimensions.
- 125 DAX measures, including time intelligence, budget variances, financial ratios and SVG design measures.
- Embedded Power Query data; the model does not depend on external files.
- Native Power BI slicers, cards, buttons, tables, line charts, bar charts and waterfall chart. No HTML/CSS or third-party visual is required.

## Interactivity

The four report filters (Year, Quarter, Month and Business Unit) recalculate the visible values. Page navigation leads to the five report sections. For example, selecting 2025 → Q1 → January → Digital Products narrows full-year revenue to a specific monthly unit result. The walkthrough demonstrates those actual Power BI Service interactions.

## Example FY2026 results

| Metric | Value |
|---|---:|
| Revenue | €98.95m |
| Gross profit | €52.92m |
| EBITDA | €31.35m |
| Operating profit (EBIT) | €27.85m |
| Net income | €19.94m |
| Operating cash flow | €20.18m |
| Free cash flow | €9.56m |
| Closing cash | €25.90m |

## Model definitions

Revenue is positive; costs and expenses are negative. EBITDA = revenue + cost of goods sold + operating expenses. Free cash flow = operating cash flow plus signed capital expenditure. Cash balances reflect point-in-time stocks; they are not summed across time.

## Run locally

1. Download the entire repository or project ZIP.
2. Open `ExecutiveFinance.pbip` in the latest Power BI Desktop.
3. Refresh the semantic model, which uses embedded synthetic data.
4. Select one fiscal year (default 2026) and use the report navigation buttons. Use Ctrl+Click in Power BI Desktop edit mode.

The project definition passed Microsoft's PBIR validation without errors. The published report and all five pages were rendered in Power BI Service; the four slicers were tested and reset.

## Design attribution

The editorial layout and native SVG-card technique were inspired by the MIT-licensed [Atelier Nord](https://github.com/omarrim/atelier-nord) project by Omar Arrim / ChartCraft. The finance dataset, charts, measures, palette and report layout are independently authored. The original license is included in `Documentation/ATELIER_NORD_LICENSE.txt`.

## Documentation and reproducibility

- [Data model and table relationships](Documentation/Data-Model.md)
- [KPI definitions and DAX logic](Documentation/KPI-Definitions.md)
- [Financial reporting and reconciliation](Documentation/Financial-Analysis.md)
- [Source ledger](Documentation/Ledger.csv) and [cash movement fact](Documentation/CashMovements.csv)
- [Reconciliation evidence](Documentation/audit.json), [validation report](Documentation/validation.json)

The walkthrough uses screenshots captured from the actual Power BI Service report. Its English voiceover is synthesized; all financial values are fictional.
