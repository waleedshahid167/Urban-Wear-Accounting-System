# Project Documentation

## Worksheet map
| Group | Tabs | Purpose |
|---|---|---|
| Guide | README, Dashboard | Instructions and KPIs |
| Setup | Assumptions, COA, Items, Customers, Suppliers | Rates and master data |
| Registers | Capital, Purchases, Production, Sales, Settlements, Cash_Transfers, Payroll, Advances, Expenses, Other_Income | Source transactions |
| Schedules | Stock, Payroll_Summary, Tax_Sales, Tax_WHT, AR_Ageing, AP_Ageing, Cash_Book, Bank_Book | Sub-ledgers |
| Accounting | Journal, GL, TB, IS, BS, CF | Double entry and statements |
| Assurance | Checks | 24 monthly controls |

## Accounting policies
- Inventory at standard cost; price and labour variances go to cost of goods sold.
- Revenue recorded ex-sales tax; returns and discounts in a contra-revenue account.
- Sales tax and withholding share account 1210, broken down in the tax tabs.
- Owner drawings reduce equity. Profit is before the owner's personal income tax.
- Year-end closing entry transfers net profit to account 1310.

## Data flow
Registers → sub-ledgers → Journal → GL → TB → IS / BS / CF → Checks and Dashboard

## Sign convention
In the journal, positive amounts are debits and negative amounts are credits.

## Maintenance
Enter new rows inside the ranges the formulas cover, use existing codes, and review `Checks` after each change. Tax rates are on `Assumptions`.

## Not included
A separate payroll source file, prior-year comparatives, budgets and marketing results by channel.
