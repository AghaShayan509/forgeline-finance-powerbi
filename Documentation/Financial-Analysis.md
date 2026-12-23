# Illustrative financial reporting — FY2026

This case study uses a wholly fictional finance dataset. It demonstrates executive reporting, not an actual employer’s results or financial advice.

| Measure | FY2026, EUR |
|---|---:|
| Revenue | 98,946,256 |
| Gross profit | 52,924,195 |
| EBITDA | 31,349,878 |
| EBIT | 27,851,704 |
| Net income | 19,941,357 |
| Gross margin | 53.49% |
| EBITDA margin | 31.68% |
| Operating cash flow | 20,178,245 |
| Capex (outflow) | −10,621,818 |
| Free cash flow | 9,556,427 |
| Opening cash | 18,094,064 |
| Closing cash | 25,901,402 |

## Executive interpretation

The example converts €98.95m revenue into €31.35m EBITDA and €19.94m net income. EBITDA margin is 31.68%. Operating cash flow is €20.18m; capex consumes €10.62m, leaving €9.56m free cash flow. Closing cash is €25.90m.

## Arithmetic checks

- Gross profit = revenue − €46,022,061 signed COGS = €52,924,195.
- EBITDA = gross profit − €21,574,317 signed OPEX = €31,349,878.
- EBIT = EBITDA − €3,498,174 signed D&A = €27,851,704.
- FCF = €20,178,245 − €10,621,818 = €9,556,427.
- Closing cash − opening cash = €7,807,338; the difference from FCF is €−1,749,089 in net financing and other movement categories as represented by the cash-movement fact.

## Validation

The figures in [audit.json](audit.json) are independently derived from the synthetic rows. The native PBIR definition was checked with Microsoft's Power BI Report Authoring CLI 0.5.0 (zero errors and warnings). Five pages and four slicers were subsequently exercised in Power BI Service; the cropped screenshots and video document the actual report rendering. Full local Desktop rendering of this exact revision remains to be independently reproduced.
