# FMCG Financial Intelligence

Financial analysis of three Indian consumer businesses, extending earlier qualitative industry research with data.

| Company | Business | Reporting basis |
|---|---|---|
| Nestle India | Packaged foods and beverages | Standalone |
| Dodla Dairy | Dairy and value-added products | Consolidated |
| Dangee Dums | Bakery and confectionery | Standalone |

They are compared as different business models, not as direct competitors.

## Questions
1. How fast has each business grown since FY22?
2. How have margins moved?
3. What can a short quarterly history say about near-term revenue?

## Key findings

| Company | FY26 revenue (Rs crore) | H1 FY27 revenue growth | EBITDA margin, H1 FY26 to H1 FY27 |
|---|---|---|---|
| Nestle India | 23,155 | 22.6% | 21.7% to 23.9% |
| Dodla Dairy | 4,125 | 18.2% | 8.7% to 5.4% |
| Dangee Dums | 28.9 | 12.8% | 18.5% to 17.1% |

- Dodla's FY26 profit after tax rose slightly although profit before tax fell from Rs 356 crore to Rs 281 crore, because the tax charge was much lower.
- Dangee Dums made a net loss in each year from FY22 to FY26.

<!-- Add after building the dashboard (remove these comment marks):
## Dashboard
![Overview](images/page1.png)
![Company deep dive](images/page2.png)
![Forecast](images/page3.png)
-->

<!-- Add your research observations (remove these comment marks):
## From research to numbers
-->

## Method
- Annual data FY22-FY26 and quarterly data to September 2026.
- EBITDA here is revenue minus operating expenses, excluding other income.
- Four simple forecasting methods are compared on the last four quarters using MAPE.

## Limitations
- Nestle changed its financial year. FY22 and FY23 are calendar years 2021 and 2022. FY24 is rebuilt as 12 months for revenue and profit after tax only.
- Figures come mainly from Screener.in, with two Nestle quarters from Business Today.
- Forecasts use 13-15 quarters per company and are indicative only.

## Files
- `data/` Excel workbook (with source links) and quarterly CSV
- `powerbi/` DAX measures

## Tools
Excel, Power BI
