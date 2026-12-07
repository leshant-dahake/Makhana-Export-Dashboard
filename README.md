# Makhana (Fox Nut) Export Dashboard | India, FY 2025-26

A Power BI dashboard that analyses India's makhana (fox nut) exports for FY 2025-26 using government data from APEDA (DGFT) and PIB.

## Key numbers

| Metric | Value |
|---|---|
| Export volume | 7,264.5 MT |
| Export value | $21.79 Mn (₹192.93 Cr) |
| Average export value | $3.00 per kg |
| Average price in India, 2025 | ₹1,250 per kg |
| Price growth, 2020 to 2025 | +150% |

## Key insights

- **Bulk makhana dominates volume.** "Other (bulk)" is 87% of export volume, but **popped makhana earns about 4x more per kg** ($12.04 vs $2.79), which shows the value of processing before export.
- **Domestic prices are rising fast.** The average price in India went from ₹500/kg (2020) to ₹1,250/kg (2025).
- **Premium markets.** Germany, Nepal and Australia pay the highest price per kg. USA, Canada and UAE are the largest markets by share.
- **Bulk destinations.** Sudan, Kenya and UAE are the top destinations for bulk makhana. Flour and powder goes mainly to Tanzania.
- **Grade prices.** Larger seed grades (7 Suta, over 21 mm) earn the highest price per kg, and most grades rose between January and May 2026.

## Dashboard

The single report page has:
1. Six KPI cards made with DAX measures
2. Export value by product (bar chart)
3. Share of export volume by product (donut chart)
4. Makhana price in India, 2020-2025 (line chart)
5. Top destinations by volume, coloured by product (stacked bar)
6. Export price by market (column chart)
7. Grade prices, January vs May 2026 (clustered column)

## Files

| File | What it is |
|---|---|
| `Makhana Export Dashboard.pbix` | The Power BI report (open with Power BI Desktop) |
| `data/Makhana Dashboard Data.xlsx` | Clean data tables used by the report |
| `theme/Makhana Light Gray Theme.json` | Custom report theme (light gray background, green and gold colours) |
| `dax/KPI Measures.dax` | DAX measures behind the KPI cards |

## Data model

Seven tables loaded from Excel: `KPI`, `Products`, `Destinations`, `Markets`, `PriceTrend`, `GradePrices`, `Production`.

## Tools and skills

- Power BI Desktop
- Power Query (data loading and cleaning)
- DAX (formatted KPI measures)
- Custom JSON report theme
- Data visualization and dashboard layout

## Data sources

- APEDA Makhana monthly dashboard, May 2026 (DGFT data, April 2025 to March 2026)
- PIB note "India's Makhana Sector: Traditional Crop to Global Superfood", 19 August 2026

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free).
2. Download `Makhana Export Dashboard.pbix` and open it.
3. To refresh from the data file, update the Excel source path under **Transform data → Data source settings**.

## Acknowledgement

Built with help from Claude (AI by Anthropic), which guided the data cleaning, DAX measures and dashboard design.

## Author

**Leshant Dahake**, Data Analyst (Excel, Power BI) with an export-import background, Pune, India
