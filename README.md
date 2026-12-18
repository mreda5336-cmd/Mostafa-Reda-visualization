# Global CO2 Emissions Dashboard

A data visualization project built on the **Our World in Data CO2 dataset**: 34 years of emissions data (1990–2023) for 220 countries, cleaned and turned into an interactive dashboard.

![Dashboard](ScreenShots/dashboard.png)

## Dataset

- **Source:** [Our World in Data – CO2 and Greenhouse Gas Emissions](https://github.com/owid/co2-data) (`owid-co2-data.csv`)
- **File in this repo:** `co2_clean_1990_2023.csv`
- **Size:** 7,463 rows × 16 columns
- **Main columns:** `country`, `iso_code`, `year`, `population`, `gdp`, `co2`, `co2_per_capita`, `coal_co2`, `oil_co2`, `gas_co2`, `cement_co2`, `flaring_co2`, `land_use_change_co2`, `share_global_co2`, `co2_per_gdp`, `energy_per_capita`

`co2` is measured in million tonnes (Mt). `co2_per_capita` is in tonnes per person per year.

## Data cleaning

Starting from the raw file (56,269 rows × 79 columns):

1. **Removed aggregate rows.** Kept only rows with an ISO country code, which drops "World", continents and income groups that would otherwise be double-counted.
2. **Limited the period to 1990–2023.** Later years in the source are partial/estimates.
3. **Selected 16 columns** out of 79 — the ones the dashboard needs.
4. **Dropped rows with no emissions value** (`co2` empty).
5. **Rounded decimals** to 3 places and population/GDP to whole numbers.
6. **Sorted by country and year** so the file reads cleanly.

Result: 7,463 rows covering 220 countries from 1990 to 2023.

## Dashboard

The dashboard answers five questions:

- **2023 emissions:** 37.0 Gt CO2, up 67% on 1990 — the highest year in the dataset.
- **World CO2 emissions per year:** the long-run rise, with the 2009 and 2020 dips.
- **Where the CO2 comes from:** coal, oil, gas and cement/flaring stacked over time.
- **Top 10 emitters in 2023:** China, United States, India, Russia, Japan, Iran, Indonesia, Saudi Arabia, Germany, South Korea.
- **CO2 per person:** Egypt against Africa's 15 largest economies and the world average — Egypt sits above the African average and below the world average.
- **Egypt total CO2 per year:** from about 75 Mt in 1990 to about 235 Mt in 2023.

## Tools

- Python (pandas, matplotlib) for the cleaning and the dashboard render
- Power BI Desktop for the interactive version
- Git & GitHub

## Repository structure

```
.
├── co2_clean_1990_2023.csv     # cleaned dataset
├── ScreenShots/
│   ├── dashboard.png           # full dashboard
│   ├── chart1_world_trend.png
│   ├── chart2_top10.png
│   ├── chart3_per_capita.png
│   └── chart4_fuel.png
└── README.md
```

## How to use

1. Clone the repository:
   ```bash
   git clone <repo-url>
   ```
2. Open `co2_clean_1990_2023.csv` in Excel, Power BI or any notebook.
3. In Power BI, use the `year` column for the slicer and `country` / `iso_code` as the geography key.

## Author

Mostafa Reda
