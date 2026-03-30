# Normalization Reference: Inflation, Population, Enrollment, and Indexing

## Purpose

This is the master reference for normalizing California government data across time and jurisdictions. Every dollar comparison across years needs inflation adjustment. Every spending comparison across jurisdictions needs per-capita or per-pupil normalization. Every trend needs an index. This file tells you which normalization to apply, where to get the denominator data, and how to compute it.

## Inflation Adjustment (CPI-U)

### Data Source

**BLS CPI-U for San Francisco-Oakland-San Jose metro area**
- BLS Series ID: `CUURA422SA0` (all items, not seasonally adjusted)
- FRED Series ID: `CUUSA422SA0`
- Geography: San Francisco-Oakland-Hayward, CA (CBSA 41860)
- Frequency: Monthly, with annual averages
- Available from: 1914 to present
- Publication lag: ~2 weeks after reference month
- Refresh: Monthly, mid-month release

### How to Access

**BLS API (free, 500 requests/day without key, 2000 with key):**
```
GET https://api.bls.gov/publicAPI/v2/timeseries/data/CUURA422SA0?startyear=2013&endyear=2024
```

Register for a key at: `https://data.bls.gov/registrationEngine/`

**FRED API (free, 120,000 requests/day with key):**
```
GET https://api.stlouisfed.org/fred/series/observations?series_id=CUUSA422SA0&api_key={key}&file_type=json
```

Register at: `https://fred.stlouisfed.org/docs/api/api_key.html`

### Fiscal Year Alignment

California state/local fiscal year runs July 1 through June 30. To get a fiscal year CPI:

```
FY 2022-23 CPI = average of monthly CPI values from July 2022 through June 2023
```

For approximate work, use the calendar year CPI for the later year (e.g., CY 2023 CPI for FY 2022-23). The error is small (<1%) for annual comparisons.

### How to Convert

```python
real_amount = nominal_amount * (target_year_cpi / source_year_cpi)
```

Example: Convert FY 2012-13 spending to FY 2022-23 dollars:
```python
# If CPI for FY 2012-13 = 245.3 and FY 2022-23 = 332.1
real_2023_dollars = spending_2013 * (332.1 / 245.3)  # multiply by 1.354
```

### Which CPI to Use When

| Comparison Type | CPI Series | Why |
|----------------|------------|-----|
| CA city/county spending across years | SF metro CPI-U (CUURA422SA0) | Reflects Bay Area cost environment |
| CA school district spending across years | SF metro CPI-U | Same metro labor market |
| Cross-state comparison | National CPI-U (CUUR0000SA0) | Common deflator |
| Cross-metro comparison within CA | Statewide CA CPI or national | Avoids penalizing cheaper areas |
| Compensation analysis | SF metro CPI-U | What employees face locally |

### CPI Limitations

- CPI uses "rental equivalence" for housing costs, which understates actual homeowner costs in appreciating markets
- CPI-U covers urban consumers (~93% of population); CPI-W covers wage earners/clerical (~29%)
- Metro-area CPI is published bimonthly, not monthly -- BLS interpolates. Annual averages are reliable; monthly values less so
- The SF metro CPI covers a large area; cost differences between SF and Gilroy are significant but not captured

### Approximate Annual CPI-U Values (SF Metro, Calendar Year)

For quick reference. Always verify against BLS for precise work.

| Year | CPI-U (approx) | Year | CPI-U (approx) |
|------|----------------|------|----------------|
| 2013 | 245 | 2019 | 289 |
| 2014 | 251 | 2020 | 292 |
| 2015 | 256 | 2021 | 303 |
| 2016 | 262 | 2022 | 323 |
| 2017 | 271 | 2023 | 334 |
| 2018 | 281 | 2024 | 342 |

---

## Population (DOF E-1 / E-4 Estimates)

### Data Source

**California Department of Finance (DOF) Demographic Research Unit**
- E-1 report: Population estimates for cities, counties, and state (January 1 reference date)
- E-4 report: Population estimates with intercensal detail
- URL: `https://dof.ca.gov/forecasting/demographics/estimates/`
- Format: Excel (.xlsx) files
- Frequency: Annual
- Publication: Usually May for January 1 estimates of that year
- Available from: 1990s to present (E-4 has 2010-2020 intercensals)

### Current Files

E-1 (2024-2025 estimates):
```
https://dof.ca.gov/forecasting/demographics/estimates/e-1-population-estimates-for-cities-counties-and-the-state/
```

E-4 (2021-2025 with 2020 Census benchmark):
```
https://dof.ca.gov/forecasting/demographics/estimates/e-4-population-estimates-for-cities-counties-and-the-state-2021-2025-with-2020-census-benchmark/
```

Ranked cities (single year, all cities):
```
https://dof.ca.gov/media/docs/forecasting/Demographics/estimates-e1/RankCities_2025.xlsx
```

### Why DOF, Not Census ACS

- DOF updates annually; ACS 5-year estimates represent a 5-year rolling average (always lagged)
- DOF is the official population source for California state government (used for revenue allocation, RHNA, etc.)
- DOF aligns to January 1; ACS estimates represent July 1
- For per-capita calculations on CA fiscal data, DOF is the canonical denominator
- DOF and Census intercensals can differ by 1-3% for fast-growing cities

### Key San Mateo County City Populations (DOF E-1, January 2025 approx)

| City | Population |
|------|-----------|
| Daly City | 106,000 |
| San Mateo | 105,000 |
| Redwood City | 84,000 |
| South San Francisco | 69,000 |
| San Bruno | 45,000 |
| Menlo Park | 35,000 |
| San Carlos | 30,000 |
| Belmont | 28,000 |
| Foster City | 34,000 |
| Half Moon Bay | 13,000 |
| San Mateo County (total) | 765,000 |

### How to Use for Per-Capita

```python
per_capita_spending = total_expenditures / dof_population

# For fiscal year alignment: FY 2022-23 spending uses Jan 2023 population
# (midpoint of the fiscal year is ~Jan 1)
```

---

## School Enrollment and ADA

### Data Source

**CDE DataQuest / SACS**
- Enrollment: Total students enrolled at a census date
- ADA (Average Daily Attendance): Average number of students attending on any given day
- ADA is ~93-96% of enrollment (accounts for absences)
- URL: `https://www.cde.ca.gov/ds/ad/filesenr.asp` (enrollment files)
- URL: `https://dq.cde.ca.gov/dataquest/` (interactive queries)
- Format: Downloadable text files (tab or comma delimited)
- Frequency: Annual (enrollment as of Census Day in October; ADA is year-long average)

### ADA vs Enrollment: Which to Use

| Context | Use | Why |
|---------|-----|-----|
| Per-pupil spending (SACS) | ADA | SACS financial reporting is based on ADA |
| LCFF funding calculation | ADA (or enrollment, whichever is greater) | State formula uses the higher of current or prior year ADA/enrollment |
| Comparing district sizes | Enrollment | More intuitive; what people think of as "district size" |
| Test score denominators | Students Tested | CAASPP reports its own denominator |

### Key San Mateo County District Enrollment (approx 2024-25)

| District | CDS Code | Type | Enrollment | ADA (est) |
|----------|----------|------|-----------|-----------|
| Redwood City Elementary | 41-69005 | K-8 | ~8,000 | ~7,500 |
| Sequoia Union High | 41-69062 | 9-12 | ~9,500 | ~9,000 |
| San Mateo-Foster City | 41-68999 | K-8 | ~9,000 | ~8,500 |
| San Carlos Elementary | 41-69021 | K-8 | ~3,200 | ~3,000 |
| Jefferson Elementary (Daly City) | 41-68619 | K-6 | ~7,500 | ~7,000 |
| Belmont-Redwood Shores | 41-68452 | K-8 | ~3,500 | ~3,300 |
| Ravenswood City Elementary | 41-69039 | K-8 | ~2,800 | ~2,500 |

---

## Cost-of-Living Adjustment (Cross-Region)

### When Comparing Across Metros

The SF metro CPI is much higher than the statewide or national CPI. When comparing Bay Area jurisdictions to non-Bay Area jurisdictions:

**BLS Regional Price Parities (RPPs)**
- Annual, by metro area
- FRED series: e.g., `RPPALL41860` for SF-Oakland-Berkeley MSA
- Shows relative price level vs. national average (national = 100)
- SF metro RPP is ~130 (30% above national average)
- Available from 2008 to ~2 years prior

**How to adjust:**
```python
# Convert City A (SF metro) spending to "national equivalent" dollars
# RPP_SF = 130, RPP_Sacramento = 105
adjusted = city_a_spending * (100 / rpp_sf)

# Or compare two cities in equivalent terms:
# city_a_adjusted = city_a_spending / rpp_a
# city_b_adjusted = city_b_spending / rpp_b
```

### Limitations

- RPPs are metro-level, not city-level (SF and Gilroy get the same RPP)
- RPPs are heavily driven by housing costs, which may not reflect government cost differences
- Government labor costs correlate with metro RPPs but not perfectly

---

## Fiscal Year Alignment

| System | Fiscal Year | Months |
|--------|------------|--------|
| CA state government | July 1 - June 30 | FY 2022-23 = Jul 2022 - Jun 2023 |
| CA cities and counties | July 1 - June 30 | Same as state |
| CA school districts | July 1 - June 30 | Same as state |
| Federal government | October 1 - September 30 | FY 2023 = Oct 2022 - Sep 2023 |
| Calendar year | January 1 - December 31 | CY 2023 = Jan - Dec 2023 |
| CDE school year | ~August - June | 2023-24 = Aug 2023 - Jun 2024 |
| CAASPP test year | Spring of school year | Test Year 2024 = spring 2024 (school year 2023-24) |
| Census ACS | July 1 reference date | 2020-2024 ACS = rolling avg centered ~2022 |
| DOF E-1 | January 1 reference date | 2025 E-1 = population as of Jan 1, 2025 |
| CalPERS valuation | June 30 reference date | June 30, 2023 valuation sets FY 2025-26 rates |
| DOJ crime data | Calendar year | 2023 = Jan - Dec 2023 |
| Census Building Permits | Calendar year | 2024 = Jan - Dec 2024 |
| Transparent California | Calendar year | 2024 = CY 2024 compensation |

### Alignment Rules

1. **When joining spending data across sources**: Align to the fiscal year of the primary spending dataset. FY 2022-23 SCO data joins with FY 2022-23 SACS data.
2. **When joining spending to outcomes**: CAASPP Test Year 2024 (spring 2024) corresponds to FY 2023-24 spending (the year the students were in school).
3. **When joining to calendar-year data**: Map CY 2023 crime data to FY 2022-23 spending (majority overlap). Map CY 2024 compensation to FY 2023-24 spending.
4. **When joining to population**: Use January 1 estimate for the year that falls within the fiscal year. FY 2022-23 uses DOF Jan 2023 population.
5. **When joining CalPERS**: June 30, 2022 valuation informs FY 2024-25 contribution rates (2-year lag). Match to the fiscal year the rates apply to, not the valuation date.

---

## Index Calculation

### Base Year Selection

**Recommended base year: 2015** (FY 2014-15)

Rationale:
- Post-ACA implementation (2014)
- Pre-pandemic (2020)
- Post-PEPRA pension reform (2013)
- Post-LCFF implementation (2013-14)
- 10 years of post-base data available
- Far enough back to show meaningful trends

Alternative base years:
- **2019** (FY 2018-19): Pre-pandemic, useful for "recovery" analysis
- **2013** (FY 2012-13): Pre-PEPRA and pre-LCFF, useful for reform impact analysis

### Formula

```python
index_value = (current_value / base_year_value) * 100
```

Base year always = 100. Values above 100 indicate growth; below 100 indicate decline.

### Compound Metrics: Order of Operations

When creating inflation-adjusted indexed trends:

1. **Adjust for inflation FIRST** (convert all years to constant dollars)
2. **Normalize per capita/per pupil SECOND** (divide by population or ADA)
3. **Index to base year THIRD** (divide by base year value, multiply by 100)

```python
# Wrong order: index first, then adjust -- produces nonsensical results
# Correct order:
real_spending = nominal_spending * (target_cpi / year_cpi)  # Step 1
real_per_capita = real_spending / population                  # Step 2
index = (real_per_capita / base_year_real_per_capita) * 100   # Step 3
```

---

## Default Normalizations by Question Type

| Question Type | Default Normalization | Override When |
|--------------|----------------------|---------------|
| City spending comparison | Inflation-adjusted per capita | User asks for raw dollars or total budget |
| City spending trend | Inflation-adjusted per capita, indexed to base year | User asks for nominal dollars |
| School spending comparison | Inflation-adjusted per ADA | User asks about total budget size |
| School spending trend | Inflation-adjusted per ADA, indexed to base year | User asks for nominal |
| Test score comparison | Raw percentage (no normalization) | Compare subgroups, not aggregates, across different-SED districts |
| Crime rate comparison | Per 100,000 population | User asks for raw counts |
| Compensation comparison | Inflation-adjusted total comp | Cross-metro: also adjust for RPP |
| Pension burden | As % of total expenditures or % of payroll | Show both; the dollar amount alone is misleading |
| Property tax | Raw rate and dollar amount | Assessed value context is critical |
| Building permits | Units per 1,000 population | Or total units if comparing same-size cities |
| Campaign finance | Inflation-adjusted total contributions | Per-voter if comparing districts of different sizes |
| Legislative analysis | Raw counts (bills, votes) | No normalization needed |

---

## Share-of-Total Calculation

Shows what fraction of a budget goes to a specific category.

```python
share = category_spending / total_spending * 100
```

Useful for:
- "What percentage goes to public safety?"
- "How much of the school budget is administration?"
- Comparing budget priorities across jurisdictions (normalizes for size)

Gotchas:
- Define "total" consistently (general fund only? all funds? include enterprise?)
- Exclude interfund transfers to avoid double-counting
- Capital outlays create lumpy shares -- consider multi-year averages

---

## Real Per-Capita Growth Rate

The "truest" measure of whether government is getting more expensive in a meaningful sense.

```python
real_per_capita_growth = (
    (real_per_capita_current / real_per_capita_base) ** (1 / years) - 1
) * 100
```

If real per-capita growth > 0: government is consuming a growing share of the economy's output.
If real per-capita growth ~ 0: government is keeping pace with inflation and population.
If real per-capita growth < 0: government is shrinking relative to the economy.

Typical values for CA cities (2015-2024): 1-3% real per-capita growth, driven primarily by pension cost increases and public safety compensation.

---

## Structural Adjustment Notes

### Enterprise Fund Exclusion

Cities operating water/sewer/electric utilities have much larger total budgets. For fair comparison:
- **Exclude enterprise funds** when comparing governmental spending
- OR **include them** but note which cities operate utilities
- SCO ByTheNumbers categories containing "Enterprise Fund" are enterprise

### Contract Services

Cities contracting police (sheriff) or fire (CalFire, fire district) show lower spending in those categories but pay contract costs elsewhere. Always check governance structure before comparing public safety spending.

### LCFF Equalization

High-property-tax school districts get less state aid. Per-pupil spending is more equalized than property tax revenue suggests. Compare total per-pupil spending, not just local revenue.
