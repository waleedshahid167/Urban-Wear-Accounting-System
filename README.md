# Urban Wear: Integrated Accounting System (Excel), FY 2025-26

A full year of bookkeeping for a clothing business in one linked workbook: registers → sub-ledgers → journal → general ledger → financial statements → control checks.

> **Note:** all transactions, parties, NTNs and amounts are **simulated** for portfolio purposes. This is not real trading history.

📊 [Presentation (PDF)](Urban_Wear_Project_Presentation.pdf) · 📗 [Workbook](Urban_Wear_Books_FY2025-26.xlsx) · 📄 [Documentation](documentation/Project_Documentation.md)

![Dashboard](screenshots/dashboard.png)

## Overview and business problem
Urban Wear (modelled as a sole proprietorship in Rawalpindi/Islamabad) sells unstitched fabric and stitched garments through retail, online and wholesale channels. Separate sales, stock, payroll, tax and bank records can disagree, and profit can be mistaken for cash. This workbook links them and tests them monthly.

## Objectives
- Run a complete accounting cycle for 1 July 2025 to 30 June 2026
- Measure margins and profit by month, channel and product line
- Monitor stock, receivables, payables and cash
- Prepare sales tax and withholding schedules
- Verify accuracy with 24 control checks

## Tools
Microsoft Excel (no macros): SUMIFS, SUMPRODUCT, COUNTIFS, INDEX/MATCH, EOMONTH, EDATE, charts.

## Data
32 worksheets · 6,305 sales lines · 162 purchases · 144 production work orders · 268 expenses · 38 staff (placeholder roster) · 720 journal lines · 24 accounts.

## Method
1. Set up masters and assumptions
2. Record transactions in source registers
3. Derive tax, standard cost and month index by formula
4. Build stock, ageing, cash, bank and tax schedules
5. Post monthly summaries to the journal and ledger
6. Produce income statement, balance sheet, cash flow and dashboard
7. Verify with control checks

## Key features
Formula-driven journal · perpetual inventory at standard cost · bill-of-materials costing · receivable and payable ageing · payroll and sales tax calculations · cash and bank reconciliation · 24 monthly PASS/FAIL checks

## Screenshots
*Rendered from the workbook in LibreOffice; appearance in Excel may differ slightly.*

| Income statement | Controls |
|---|---|
| ![Income statement](screenshots/income_statement.png) | ![Controls](screenshots/controls.png) |

![Balance sheet](screenshots/balance_sheet.png)
![Receivables ageing](screenshots/receivables_ageing.png)

## Key findings (simulated data)
| Measure | Result |
|---|---|
| Net sales (ex-tax) | Rs 89.6m |
| Gross margin | 32.6% |
| Net profit / margin | Rs 8.76m / 9.8% |
| Operating cash flow | Rs 0.75m |
| Closing cash and bank | Rs 16.3m |
| Control checks | 24 of 24 pass |

- Losses from July to September, profit every month from October
- Garments are 59% of net sales, with a 40.9% standard margin against 33.5% for fabric
- Profit is well above operating cash flow, mainly because of stock (Rs 8.05m) and receivables (Rs 5.09m)
- Stitching payroll exceeded labour absorbed into stock by Rs 2.09m

## Recommendations
1. Link purchase limits to recent sales by SKU
2. Enforce credit limits (one customer is over limit) and follow up overdue balances
3. Review stitching capacity and standard labour rates
4. Add a rolling cash forecast
5. Track marketing spend by channel

## How to use
1. Download the workbook and open it in Excel; allow it to recalculate.
2. Read the `README` tab, then `Dashboard` and `Checks`.
3. Change blue input cells only, then confirm `Checks` still shows all PASS.

## Limitations
Simulated data; sample payroll roster; no fixed assets; provincial taxes, minimum tax, customs and the owner's personal tax are not modelled. Tax rates should be confirmed before any real use.

## Skills demonstrated
Bookkeeping · general ledger · AP/AR · bank reconciliation · inventory costing · payroll · tax schedules · financial reporting · Excel

## Contact
**Waleed Shahid**, BBA Finance · [waleedshahid167@gmail.com](mailto:waleedshahid167@gmail.com)
LinkedIn: `[[(https://www.linkedin.com/in/waleed-shahid-6a79ba315)]` · GitHub: `[[(https://github.com/waleedshahid167)]`
