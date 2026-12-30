
# Exercise 4 — Quality Assessment and Data Cleaning

## 1. Dataset overview

The project uses three Eurostat tables, downloaded with the Python package `eurostat` and published under CC BY 4.0. The analysis focuses on the 27 EU member states from 2010 to 2024. Greece is coded `EL` in all three tables.

| Table | What it contains | Original size | After filtering |
|---|---|---|---|
| `tran_sf_roadus` | Persons killed in road accidents, by country and year (CARE database) | 6,367 rows, 32 columns | 405 rows (27 countries × 15 years) |
| `demo_pjan` | Population on 1 January, by country and year | 17,745 rows, 71 columns | 405 rows (27 × 15) |
| `road_eqs_carhab` | Passenger cars per 1,000 inhabitants, by country and year | 43 rows, 39 columns | 405 rows (27 × 15) |
| Merged table (deaths + population) | Deaths, population and deaths per million for each country and year | — | 405 rows, 5 columns (geo, year, deaths, population, rate) |

It calculates road deaths per million inhabitants using road death and population figures. Car ownership data are also prepared to investigate the relationship between passenger car ownership and road deaths per inhabitant.

## 2. Quality assessment

Several quality checks were performed using Python to assess the reliability and consistency of the datasets:

- **Missing values:** Empty cells were counted when the tables were reshaped, and missing country-year pairs were counted against the full grid of 27 countries × 15 years.
- **Duplicate records:** 0 duplicate (country, year) pairs in each of the three tables.
- **Date coverage:** Every table has 15 years (2010–2024) for all 27 countries: 0 of 405 country-year pairs missing in each table. No year lies outside the expected range.
- **Negative and zero values:** None in any table.
- **Merge:** Merge of the 405 country-year rows, 405 matched in both deaths and population, 0 only in deaths, 0 only in population; 27 of 27 countries matched in 2024.
- **Comparison with published values:** My results were compared with figures Eurostat published for 2024.

### Missing-value findings

| Dataset | Missing observations |
|---|---:|
| `tran_sf_roadus` (roadTraffic_deaths) | 0 |
| `demo_pjan` (population) | 42 |
| `road_eqs_carhab` (cars) | 21 |

The empty cells of the population and car tables lie outside the analysis of years: after restricting 2010–2024, no country-year is missing. The original files cover more years than the analysis (26 yearly columns for deaths, 66 for population and 36 for cars).

### Checks against values published by Eurostat (2024)

| Check | My value | Published | Difference | Result |
|---|---:|---:|---:|---|
| EU deaths 2024 | 19,933 | 19,934 | -1 | Fail in the first run (tolerance 0.5 deaths); explained below |
| EU deaths per million 2024 | 44.29 | 44 | 0.29 | PASS |
| Sweden, deaths per million 2024 | 20.19 | 20 | 0.19 | PASS |
| Romania, deaths per million 2024 | 77.51 | 78 | -0.49 | PASS |
| Bulgaria, deaths per million 2024 | 74.16 | 74 | 0.16 | PASS |
| Greece, deaths per million 2024 | 64.00 | 64 | 0.00 | PASS |
| Poland, change 2019–2024 | -34.82% | -34.8% | -0.02 | PASS |
| Lithuania, change 2019–2024 | -33.33% | -33.3% | -0.03 | PASS |
| Slovenia, change 2019–2024 | -33.33% | -33.3% | -0.03 | PASS |

One quality check failed by 1 death (0.005%). The first version of my check allowed a difference of only 0.5 deaths, so the notebook marked it FAIL.

I checked the cause: my sum of the 27 countries for 2024 (19,933) matches the EU-27 total in the downloaded Eurostat table `tran_sf_roadus`, while Eurostat's news item of 27 April 2026 reported 19,934. This is probably due to a later data revision.

I changed the allowed difference to 0.1% for counts. The difference does not noticeably affect the results.

## 3. Cleaning and preparation

The cleaning log below lists each step. The original files (version 1) are never edited; every later table is created in memory from them, and the results are saved in `data/clean/`.

### Cleaning log

| Step | What changed | Rows or cells affected |
|---|---|---|
| 1 | Downloaded the three tables and saved them unchanged in `data/raw/`. | 3 files |
| 2 | Kept one value in each extra column. Deaths: unit = NR (number), sex = T (total), age = TOTAL, persons category = TOTAL. Population: unit = NR, sex = T, age = TOTAL. Cars: no extra column to choose from. Without this step each country would have many rows for the same year, for example one for each sex and age group. | One row per country in each table |
| 3 | Kept the 27 EU member states only. Removed the EU aggregate (EU27_2020), non-EU countries, and others in the same tables. | Deaths table: 35 geographic codes in the original; population: 59; cars: 43 |
| 4 | Reshaped each table from one column per year to one row per country and year; turned years into integers and values into numbers; dropped empty cells. | Empty cells dropped: 0 (deaths), 42 (population), 21 (cars) |
| 5 | Kept the analysis years 2010–2024 and sorted by country and year. | 702 to 405 (deaths); 1,740 to 405 (population); 951 to 405 (cars) |
| 6 | Validated years, duplicates, negative and zero values and gaps (section 2). | No problem found |
| 7 | Merged deaths and population on country and year. | 405 matched, 0 unmatched |
| 8 | Calculated deaths per million = deaths / population × 1,000,000. | 405 values |

### Before and after

| Feature | Before (original tables) | After (analysis tables) |
|---|---|---|
| Rows | 6,367 / 17,745 / 43 | 405 / 405 / 405 (27 countries × 15 years) |
| Columns | 32 / 71 / 39 | 3 each (geo, year, value); merged table 5 |
| Geographic units | Includes EU aggregates and non-EU countries | 27 EU member states |
| Missing country-years | Not counted | 0 / 0 / 0 |
| Duplicates | Not counted | 0 |
| EU deaths 2024 | Not available | 19,933 (Eurostat latest published: 19,934) |

*Values in the order: deaths / population / cars.*

## 4. Cleaning decisions and limitations

- **No imputation:** Missing values were not replaced by zero or by estimates. In the analysis period there were none; the empty cells in the original files lie in other years and were dropped with the years I do not use.

- **Totals only:** I used total deaths (all ages, both sexes, all road users). The splits are not analyzed, which also avoids mixing categories.

- **Aggregates are excluded:** The EU aggregate row and countries outside the EU-27 were removed so that nothing is counted twice, and every country is compared with the same group.

- **Own rates:** The deaths table also offers a rate per million (unit P_MHAB). I used the number of deaths (NR) and calculated the rate myself from population on 1 January of the same year, so that the method is mine and can be checked against Eurostat's published rates.

- **2020 kept:** The pandemic year is not removed, because removing it would hide a real change; it is marked on the charts.

- **No correction of the one-death difference:** I used the value in the downloaded table.

### Limits of the data

- A road death is a person who dies within 30 days of the accident. Eurostat notes that the definition of injury varies between countries, which affects comparisons.

- Small countries have few deaths (in 2024: Malta 12, Luxembourg 18, Cyprus 41), so their rates change a lot from year to year.

- The 2024 values may be revised later. I checked 2024 totals and rates and the 2019–2024 changes of some countries against published values; I did not check every single value from 2010 to 2023.

- The data count deaths, not kilometers driven, so rates mix safety with how much people drive.

- The cars table is a single measure of motorization; I did not check how each country counts cars.

## 5. Difficulties encountered

- The deaths table has several extra columns (sex, age, unit, persons category). Several rows exist for each country and year, so I had to choose one value in each column before the data could be reshaped.

- The tables cover different years (26, 66, and 36 yearly columns). I restricted all of them to 2010–2024 so that they can be merged and compared.

- Each table also contains non-EU countries and aggregates. A list of the 27 country codes was needed; Greece is EL, not GR.

- My first check allowed too small a difference for counts, which flagged a difference of one death as a failure. I corrected the tolerance and explained the difference.

- The sources word the baseline of the 2030 target differently (2019 or 2020). This does not affect the cleaning, but it affects the analysis, so I calculate the path with 2019 as the main baseline and with 2020 as a check.

## 6. Output files

| File | Content |
|---|---|
| `code/data/raw/tran_sf_roadus.csv`, `demo_pjan.csv`, `road_eqs_carhab.csv` | The three original downloads, unchanged |
| `code/data/clean/clean_data_2010_2024.csv` | Merged table: country, year, deaths, population, deaths per million (405 rows) |
| `code/data/clean/missing_country_years.csv` | Missing country-years (empty, because there are none) |
| `code/data/clean/checks_against_eurostat.csv` | The comparison with Eurostat's published values |
| `code/charts/chart1-data.csv` to `chart4-data.csv` | The data behind each chart |
| `code/charts/chart1_eu_path.png`, `chart2_gap_by_country.png`, `chart3_heatmap.png`, `chart4_cars_vs_deaths.png` (and `.html`) | The charts |
| `log.txt` | Everything printed during the run |

## 7. Reproducibility

The download, filtering, quality checks, merge, and calculations were done in one Python file, run from top to bottom. The original files and the processed outputs are kept in separate folders so that the preparation steps can be reviewed and reproduced.
