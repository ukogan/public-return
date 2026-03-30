# CA DOJ OpenJustice: Crime Data

## What this is

The California Department of Justice Criminal Justice Statistics Center (CJSC) collects crime and clearance data from every law enforcement agency in California as part of the FBI's Uniform Crime Reporting (UCR) Program. The data covers the eight Part I offenses: criminal homicide, rape, robbery, aggravated assault, burglary, larceny-theft, motor vehicle theft, and arson. Data goes back ~20 years and is published annually via the OpenJustice portal.

Starting in 2021, California began transitioning to CIBRS (California Incident-Based Reporting System), the state version of NIBRS. Data from 2021 onward is a combination of summary and incident-based reporting, converted to summary format for consistency.

## Data URL

Main portal:
```
https://openjustice.doj.ca.gov/data
```

Direct CSV downloads (requires navigating the portal; login may be required for bulk download):
```
https://data-openjustice.doj.ca.gov/
```

Third-party mirror with stable CSV URLs:
```
http://library.metatab.org/openjustice.doj.ca.gov-datasets-1.1.1/data/crimes_clearances.csv
http://library.metatab.org/openjustice.doj.ca.gov-datasets-1.1.1/data/arrests.csv
```

## Authentication

None for the exploration UI. The bulk data portal at `data-openjustice.doj.ca.gov` may require a free account for some downloads. The metatab mirror requires no auth.

## Field Inventory

### crimes_clearances

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `Year` | int | `2023` | 100% |
| `County` | string | `"San Mateo"` | 100% |
| `NCICCode` | string | `"CA0410200"` | 100% |
| `Violent_sum` | int | `234` | 100% |
| `Homicide_sum` | int | `2` | 100% |
| `ForRape_sum` | int | `18` | 100% |
| `Robbery_sum` | int | `45` | 100% |
| `AggAssault_sum` | int | `169` | 100% |
| `Property_sum` | int | `1567` | 100% |
| `Burglary_sum` | int | `289` | 100% |
| `VehicleTheft_sum` | int | `312` | 100% |
| `LarcenyTheft_sum` | int | `966` | 100% |
| `*_clr` columns | int | `45` | 100% |
| `*_clr_exc` columns | int | `3` | 100% |

### arrests

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `Year` | int | `2023` | 100% |
| `County` | string | `"San Mateo"` | 100% |
| `Race` | string | `"Hispanic"` | 100% |
| `Gender` | string | `"Male"` | 100% |
| `Age_Group` | string | `"25-29"` | 100% |
| `Status_Type` | string | `"Felony"` | 100% |
| `Offense_Level` | string | varies | 100% |

## Time Coverage

- **First year**: ~2000 for most agencies; some data back to 1985
- **Last year**: 2023 (as of early 2026)
- **Publication lag**: 6-12 months after calendar year end (2023 data published mid-2024)
- **Refresh schedule**: Annual; the DOJ typically releases new data in June-September
- **CIBRS transition**: 2021 onward uses mixed reporting; comparisons across 2020/2021 boundary require care

## Entity Coverage

- **Agencies**: ~700 law enforcement agencies in California
- **County-level**: Data is aggregated by county; individual agency data may be available in detailed files
- **Who doesn't report**: Very small agencies, some tribal police. University police may report separately.
- **Why gaps**: Agency participation is technically voluntary under UCR. Most report, but gaps exist, especially in transition years (2021-2022).

## Data Quality

- **Self-reported by agencies**: Agencies submit UCR data to DOJ. Not independently verified.
- **Hierarchy rule**: When multiple Part I offenses occur in one event, only the most serious is counted. This undercounts.
- **Definition changes**: Rape definition broadened 2014; felony theft threshold raised from $400 to $950 in 2014 (Prop 47). Both create discontinuities.
- **CIBRS transition artifacts**: 2021+ data mixes summary and incident-based reporting. IBR converts to summary for consistency, but some definitional differences remain.
- **Known issue**: Clearance rates can exceed 100% because clearances in year N may relate to crimes reported in prior years.

## Format Changes Over Time

- Pre-2014: Older rape definition ("forcible rape")
- 2014: Prop 47 changed felony threshold; rape definition broadened
- 2021: CIBRS transition begins; mixed reporting format
- The metatab mirror CSV format has been stable; the official portal's format changes periodically

## What the Data CANNOT Tell You

- Why crime rates changed (policing strategies, demographics, economic conditions, legislation)
- Unreported crime (the "dark figure" -- particularly for sexual assault, domestic violence, property crime)
- Crime at the neighborhood level (data is agency-level, not sub-city)
- Quality of policing or community safety perceptions
- Relationship between spending and outcomes (need SCO data for spending side)
- Individual incident details in the summary data (CIBRS incident data is more granular but access is restricted)

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| SCO ByTheNumbers | `County` + agency name -> `entity_name` | Most city PDs map 1:1 to cities; sheriff maps to county |
| DOF population | `County` -> county population; agency -> city population | Per-capita crime rates need population from DOF |
| Census demographics | `County` -> Census county FIPS | County-level join; city-level requires more work |
| Transparent CA | Agency name -> agency slug | For comparing police spending to crime rates |
| CAASPP test scores | No direct join | Can correlate at county level only |

## Refresh Schedule

- New data typically drops June-September for the prior calendar year
- Check: visit `https://openjustice.doj.ca.gov/data` and look for latest year in the data explorer
- The metatab mirror may lag the official portal by weeks to months

## Available datasets

| Dataset | Description |
|---------|-------------|
| `crimes_clearances` | Reported crimes and clearances by year, county, and agency |
| `arrests` | Arrest counts by year, race, agency, demographics |
| `arrest_dispositions` | Arrests with disposition outcomes |
| `complaints` | Civilian complaints against peace officers by agency |
| `homicide` | Detailed homicide data |
| `ripa_stop` | RIPA stop data from law enforcement encounters |
| `lea_cjp` | Law enforcement and criminal justice personnel |
| `leoka` | Law enforcement officers killed or assaulted |

## How to use

### Download and analyze crimes by county

```python
import pandas as pd

url = "http://library.metatab.org/openjustice.doj.ca.gov-datasets-1.1.1/data/crimes_clearances.csv"
df = pd.read_csv(url)

smc = df[df["County"] == "San Mateo"]
recent = smc[smc["Year"] >= 2018]
trend = recent.groupby("Year")["Violent_sum"].sum()
print(trend)
```

### Calculate clearance rate

```python
def clearance_rate(df, crime_col):
    clr_col = crime_col.replace("_sum", "_clr")
    crimes = df[crime_col].sum()
    cleared = df[clr_col].sum()
    if crimes == 0:
        return 0
    return round(cleared / crimes * 100, 1)

county_data = df[(df["County"] == "San Mateo") & (df["Year"] == 2023)]
rate = clearance_rate(county_data, "Homicide_sum")
print(f"Homicide clearance rate: {rate}%")
```

## Gotchas

- **Rape definition changed in 2014**: Pre-2014 and post-2014 rape numbers are not directly comparable.
- **Felony theft threshold changed in 2014**: CA raised larceny threshold from $400 to $950 (Prop 47).
- **CIBRS transition (2021+)**: Mixed summary and incident-based reporting.
- **Hierarchy rule**: Only most serious Part I offense counted per event. Arson is the exception.
- **Homicide/rape = victims; robbery/burglary/theft = incidents**: Unit of count differs.
- **Not all agencies report every year**: Check for gaps.
- **County names must match exactly**: Use `"San Mateo"` not `"San Mateo County"`.
- **Clearance rates can exceed 100%**: Clearances can relate to prior-year crimes.
- **Arson data is supplemental**: Separate from main violent/property totals.
- **The metatab mirror may lag**: Check official portal for latest year.
