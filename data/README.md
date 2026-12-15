# Data Documentation

This folder documents the datasets used in the project **Electricity Demand Forecasting in Cambodia Using Time Series Analysis**.

The project focuses on Cambodia's annual electricity demand from 2000 to 2025. Ember provides the main forecasting target. World Bank indicators and NASA POWER temperature data are supporting datasets for historical comparison.

> **Important:** The raw files were uploaded by the group for this project. The exact download dates for the World Bank and Ember files were not supplied, so the team should confirm and record those dates. The date below records when this README was prepared, not necessarily when each dataset was downloaded.

## 1. Data Sources

### 1.1 Ember — Yearly Electricity Data

- **Provider:** Ember
- **Dataset page:** https://ember-energy.org/data/yearly-electricity-data/
- **Download page:** https://ember-energy.org/data/yearly-electricity-data/
- **Methodology:** https://files.ember-energy.org/public-downloads/ember_electricity_data_methodology.pdf
- **Downloaded file:** `release_generation_yearly_global (2)(1).csv`
- **Access date:** To be confirmed by the group.
- **Licence:** Ember states that its electricity data are available under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). Credit Ember and indicate any changes made.
- **Purpose:** Main source for Cambodia's annual electricity-demand target and related electricity-sector measures.

#### Filtering and target definition

The uploaded file is a global yearly dataset. For the project's target series, filter:

- `Area` = `Cambodia`
- `Electricity source` = `Demand`

The numerical values are stored in the column `Generation (TWh)`. For records where `Electricity source` is `Demand`, this column contains the demand values in TWh. In the processed dataset, rename this selected value to a clear name such as `electricity_demand_twh` so it is not confused with electricity generation.

The uploaded file contains 26 Cambodia Demand records from 2000 through 2025, with one record for each year. The observed demand values range from 0.48 TWh in 2000 to 22.39 TWh in 2025.

**Do not substitute `Total generation` for `Demand`.** Generation is a separate supply-side measure. It may be retained as a contextual variable, but it is not the forecasting target selected in the proposal.

Ember's methodology notes that country-level source data can differ by measure and country. The methodology document should be consulted when describing the latest years and the underlying national sources. The Ember yearly data page also explains that the dataset is updated periodically, so record the release/access date for reproducibility.

### 1.2 World Bank — World Development Indicators

- **Provider:** World Bank
- **Dataset:** World Development Indicators (WDI)
- **Dataset page:** https://datacatalog.worldbank.org/search/dataset/0037712/World-Development-Indicators
- **Cambodia data page:** https://data.worldbank.org/country/cambodia
- **API documentation:** https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation
- **Downloaded file:** `API_KHM_DS2_en_csv_v2_84417(1).csv`
- **Access date:** To be confirmed by the group.
- **File metadata:** The CSV identifies the source as World Development Indicators and lists a last-updated date of 2026-11-11.
- **Licence:** The World Bank lists World Development Indicators under CC BY 4.0. Check indicator metadata for any third-party exceptions and provide attribution.
- **Purpose:** Supporting economic and demographic indicators for historical comparison with electricity demand.

The uploaded file is a wide-format Cambodia WDI extract. Each row represents an indicator; years are stored in separate columns. The file includes indicators beyond those selected for this project. The group should extract only the indicators that are relevant and have suitable coverage.

Candidate indicators verified in the uploaded file:

| Indicator | World Bank code | Unit | Coverage in uploaded file |
|---|---|---|---|
| GDP (constant 2015 US$) | `NY.GDP.MKTP.KD` | Constant 2015 US dollars | 2000–2025 |
| Population, total | `SP.POP.TOTL` | Persons | 2000–2025 |
| Urban population | `SP.URB.TOTL` | Persons | 2000–2025 |
| Industry (including construction), value added (% of GDP) | `NV.IND.TOTL.ZS` | Percentage of GDP | 2000–2025 |
| Access to electricity (% of population) | `EG.ELC.ACCS.ZS` | Percentage | 2000–2024 |

The group should preserve the indicator name, code, and unit when creating the integrated dataset. The access-to-electricity series does not have a 2025 value in this file; do not invent or automatically fill one.

### 1.3 NASA POWER — Temperature at 2 Meters (T2M)

- **Provider:** NASA POWER, NASA Langley Research Center
- **Website:** https://power.larc.nasa.gov/
- **Monthly API documentation:** https://power.larc.nasa.gov/docs/services/api/temporal/monthly/
- **Downloaded file:** `POWER_Regional_Monthly_20000101_20251231_010d30N_014d70N_102d30E_107d60E_LST.csv`
- **Access date:** 15 December 2026 (date the file was supplied in this project conversation; replace if the group's actual download date differs).
- **Parameter:** `T2M` — MERRA-2 Temperature at 2 Meters.
- **Unit:** Degrees Celsius (°C).
- **Time coverage:** 2000–2025.
- **Frequency in source file:** Monthly values, with an annual (`ANN`) value also provided for each grid location.
- **Underlying meteorological source:** MERRA-2.
- **Licence/access:** NASA POWER states that its data are available without restrictions on use, access, or download and requests acknowledgement/citation of the POWER project. Follow the NASA POWER citation guidance.
- **Purpose:** Supporting climate context for historical comparisons with annual electricity demand.

#### Structure and geographic limitation

The uploaded file contains:

- 2,106 data rows: 81 grid locations for each of 26 years.
- Coordinates in `LAT` and `LON`.
- Monthly columns `JAN` through `DEC`.
- An annual summary column `ANN`.
- The `T2M` parameter.

The regional request covers an approximate bounding box. It is not a Cambodia administrative boundary. Some grid locations may fall outside Cambodia or cover neighboring areas. Therefore, **do not average all 81 grid locations and describe the result as Cambodia's national average temperature without a geographic filtering step**.

Before producing a Cambodia-wide annual temperature series, the group should:

1. Obtain or define a reliable Cambodia boundary.
2. Identify which NASA POWER grid cells fall within the boundary, or determine an appropriate area-weighting approach for intersecting cells.
3. Calculate a documented spatial average for each month or year.
4. Check for missing values and the NASA missing-data code `-999`.
5. Save the processed annual temperature series separately and record the aggregation method.

The supplied file has no blank values and no `-999` values in its numeric data, but geographic filtering and aggregation are still required.

## 2. Candidate Variables for the Integrated Dataset

The proposed annual dataset may include the following columns:

| Suggested column name | Source | Unit | Role |
|---|---|---|---|
| `year` | Ember / World Bank / NASA POWER | Calendar year | Time index |
| `electricity_demand_twh` | Ember | TWh | Main forecasting target |
| `gdp_constant_2015_usd` | World Bank | Constant 2015 US$ | Supporting indicator |
| `population_total` | World Bank | Persons | Supporting indicator |
| `urban_population` | World Bank | Persons | Supporting indicator |
| `industry_value_added_pct_gdp` | World Bank | % of GDP | Supporting indicator |
| `access_electricity_pct` | World Bank | % of population | Supporting indicator; currently through 2024 |
| `temperature_annual_c` | NASA POWER, after geographic processing | °C | Supporting climate indicator |

These are candidate columns, not a statement that every variable must be used in every model. The final integrated coverage depends on the availability and quality of each series.

## 3. Data Quality Checks

Before analysis, the group should perform and document these checks:

1. **Time index:** Confirm that year values are numeric, sorted, and unique in each annual series.
2. **Coverage:** Record the first and last year and number of non-missing observations for every selected variable.
3. **Missing values:** Identify missing years and missing values. Do not silently drop or fabricate observations.
4. **Duplicates:** Check for duplicate country-year-indicator records.
5. **Units:** Confirm and retain the units for every variable.
6. **Target definition:** Confirm that Ember's `Demand` category is used as the target, not `Total generation`.
7. **Temperature geography:** Verify grid-cell locations against Cambodia's boundary before calculating a national or country-wide average.
8. **Outliers and unusual changes:** Flag values for investigation; do not remove them without a documented reason.
9. **Latest observations:** Check source notes and methodology to determine whether the latest values are reported, estimated, or otherwise provisional.

## 4. Suggested Folder Organization

Keep original source files unchanged and store processed files separately.

```text
data/
├── README.md
├── raw/
│   ├── API_KHM_DS2_en_csv_v2_84417(1).csv
│   ├── release_generation_yearly_global (2)(1).csv
│   └── POWER_Regional_Monthly_20000101_20251231_010d30N_014d70N_102d30E_107d60E_LST.csv
└── processed/
    ├── cambodia_electricity_demand_annual.csv
    ├── world_bank_selected_indicators.csv
    ├── cambodia_temperature_annual.csv
    └── integrated_cambodia_annual_dataset.csv
```

The filenames above describe the recommended organization. The group should create these processed files only after completing and documenting the relevant filtering and quality checks.

## 5. Data Retrieval and Reproducibility

For each source, the group should retain:

- Original downloaded file.
- Source page or API request URL.
- Actual download/access date.
- Dataset release or update date, if provided.
- Licence and required attribution.
- Filtering and transformation steps.
- Any assumptions or decisions made during processing.

The original raw data should not be overwritten during cleaning. Use scripts or notebook cells to reproduce the filtered and integrated datasets.

## 6. Attribution

Suggested source acknowledgements (confirm the source version and access date before final submission):

- Ember. *Yearly Electricity Data*. https://ember-energy.org/data/yearly-electricity-data/ (CC BY 4.0).
- World Bank. *World Development Indicators*. https://datacatalog.worldbank.org/search/dataset/0037712/World-Development-Indicators (CC BY 4.0, subject to indicator-specific terms).
- NASA Langley Research Center. *NASA POWER: Prediction Of Worldwide Energy Resources*, monthly regional T2M data, MERRA-2. https://power.larc.nasa.gov/ (accessed 15 December 2026; confirm actual access date).

When publishing or sharing derived data, include appropriate attribution and state that the group filtered, transformed, or aggregated the original datasets.
