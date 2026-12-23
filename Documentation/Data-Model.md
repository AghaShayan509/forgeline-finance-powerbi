# Data model

A finance-oriented star schema without fact-to-fact relationships. The ledger records monthly account balances by business unit, scenario (Actual or Budget) and calendar date. Cash Movements records monthly cash amounts by business unit and cash-flow category. Date and Business Unit are conformed dimensions shared by both facts.

## Relationship diagram

```mermaid
erDiagram
    DATE ||--o{ LEDGER : "Date"
    BUSINESS_UNIT ||--o{ LEDGER : "Unit Key"
    ACCOUNT ||--o{ LEDGER : "Account Key"
    DATE ||--o{ CASH_MOVEMENTS : "Date"
    BUSINESS_UNIT ||--o{ CASH_MOVEMENTS : "Unit Key"
    CASH_FLOW_CATEGORY ||--o{ CASH_MOVEMENTS : "Cash Key"
```

All six relationships are active and single-direction (dimension to fact). P&L Lines is intentionally disconnected: its metric field controls measure selection for the income statement layout. Finance Measures is a dedicated measure container (125 measures), not a physical relationship.

| Table | Grain | Fields |
|---|---|---|
| Date | One row per calendar day | Date, Year, Month, Month Number, Quarter, Year Month |
| Business Unit | One row per unit | Unit Key, Business Unit, Region, Initial Cash |
| Account | One row per account | Account Key, Account, Group, Account Order |
| P&L Lines | One row per reporting line | Order, Statement Line, Metric |
| Cash Flow Category | One row per cash-flow category | Cash Key, Cash Flow Line, Sort |
| Ledger | Month × unit × account × scenario | Date, Unit Key, Account Key, Scenario, Amount |
| Cash Movements | Month × unit × cash-flow category | Date, Unit Key, Cash Key, Cash Amount |
| Finance Measures | DAX measure container | Measure Anchor |

The ledger has 1,920 rows and cash movements has 480 rows. The model embeds the synthetic data through Power Query; no external credentials or data gateway is required.

The selected fiscal year defaults to 2026 unless a single year is selected. Year, quarter, month, and business unit slicers use dimension filters.

![Native data-model report page](../screenshots/05-data-model.png)
