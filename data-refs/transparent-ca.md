# Transparent California: Public Employee Compensation

## What this is

Transparent California is the state's largest public-sector compensation database, containing pay and pension data for ~2.7 million employees across 2,518 agencies, plus 1.4 million pension records from 54 pension plans. Data is obtained via California Public Records Act requests. Total records: ~42 million.

## URLs

### Transparent California
```
https://transparentcalifornia.com
```

Browse by year + agency: `https://transparentcalifornia.com/salaries/2024/redwood-city/`

### State Controller's GCC (Government Compensation in California)
```
https://publicpay.ca.gov
```

Official state source. CSV bulk downloads at: `https://publicpay.ca.gov/reports/rawexport.aspx`

## Authentication

None for either site. Both are fully public.

## Field Inventory

### Transparent California

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| Employee Name | string | `"John Smith"` | 100% |
| Job Title | string | `"Police Officer"` | 100% |
| Base Pay | decimal | `125000.00` | ~98% |
| Overtime Pay | decimal | `45000.00` | ~95% ($0 for many) |
| Other Pay | decimal | `12000.00` | ~95% |
| Total Pay | decimal | `182000.00` | 100% |
| Benefits | decimal | `65000.00` | ~90% |
| Total Pay & Benefits | decimal | `247000.00` | ~90% |
| Pension Debt | decimal | `35000.00` | ~60% (TC's own calc) |
| Status | string | `"FT"` or `"PT"` | ~85% |

### GCC (publicpay.ca.gov)

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| Entity Name | string | `"Redwood City"` | 100% |
| Department/Subdivision | string | `"Police"` | ~80% |
| Position Title | string | `"Police Officer"` | 100% |
| Total Wages | decimal | `182000.00` | 100% |
| Regular Pay | decimal | `125000.00` | 100% |
| Overtime Pay | decimal | `45000.00` | 100% |
| Lump Sum Pay | decimal | `0.00` | 100% |
| Other Pay | decimal | `12000.00` | 100% |
| Defined Benefit Plan Contribution | decimal | `42000.00` | ~95% |
| Health/Dental/Vision | decimal | `23000.00` | ~95% |

## Time Coverage

- **Transparent California**: 2009 to 2024 (varies by agency; most have 2011+)
- **GCC**: 2009 to 2024
- **Publication lag**: Calendar year data available ~6-12 months after year end (2024 data available mid-2025)
- **Refresh schedule**: Rolling; agencies file at different times. GCC updates weekday mornings.

## Entity Coverage

- **Transparent California**: ~2,518 agencies (cities, counties, state, schools, special districts, UC/CSU)
- **GCC**: ~5,000+ employers (broader coverage, official source)
- **Who doesn't report**: Some very small special districts; timing varies
- **San Mateo County area**: All major cities and districts covered on both platforms

## Data Quality

- **Source**: PRA requests (TC) or statutory reporting (GCC). Both are official payroll data.
- **Accuracy**: High for pay fields; benefits fields may vary in what's included
- **"Other Pay" catch-all**: Includes housing allowances, car allowances, special assignment pay, certification pay, retroactive pay -- very heterogeneous
- **Part-time workers**: Present but may appear misleadingly low-paid without PT context
- **Lump Sum Pay**: Excess vacation/sick leave cashouts inflate single-year totals
- **Calendar year vs fiscal year**: Both TC and GCC report calendar year; budget data is fiscal year

## Format Changes Over Time

- GCC data dictionary has been stable since ~2013
- Transparent California's web format changes occasionally (no stable API)
- "Pension Debt" column on TC is their own calculation, not an official figure
- Some agencies changed reporting granularity over time (more or fewer department breakdowns)

## What the Data CANNOT Tell You

- Staffing levels by department (compensation data, not headcount -- must count unique names)
- Vacancy rates (only filled positions appear)
- Whether compensation is "fair" (no private-sector comparison in the data)
- Why someone earned high overtime (could be staffing shortage, emergency, or structural)
- Contract vs permanent employees (contractors not included)
- Employee performance or productivity

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| SCO ByTheNumbers | Agency name -> `entity_name` | TC slug is kebab-case of city name |
| CalPERS pension | Agency name -> CalPERS agency | To compute pension per employee |
| CDE SACS | District name matching | TC uses "Redwood City Elementary School District" |
| Census demographics | Via city name | For compensation vs community income analysis |
| DOJ crime data | Via city name | For police spending vs crime analysis |

## Refresh Schedule

- GCC: Updated weekday mornings (rolling)
- Transparent California: Updated as PRA responses come in; typically complete for prior year by mid-year
- Check TC: visit the agency page and look for the latest year available
- Check GCC: visit `https://publicpay.ca.gov/reports/rawexport.aspx` for latest download dates

## Agency slugs for San Mateo County area

| Agency | Transparent CA Slug |
|--------|-------------------|
| Redwood City | `redwood-city` |
| San Mateo County | `san-mateo-county` |
| City of San Mateo | `san-mateo` |
| Menlo Park | `menlo-park` |
| San Carlos | `san-carlos` |
| Sequoia Union HSD | `sequoia-union-high-school-district` |
| Redwood City Elementary | `redwood-city-elementary-school-district` |

## How to access data

### Transparent California (web + CSV)

No public API. Access via:
1. Website search at transparentcalifornia.com
2. CSV download from individual agency/year pages
3. Web scraping (fragile)

### GCC bulk download

```python
import httpx
import zipfile
import csv
import io

async def download_gcc_data(employer_type: str = "cities", year: int = 2024):
    """Download from publicpay.ca.gov raw export page."""
    url = f"https://publicpay.ca.gov/reports/rawexport.aspx"
    # Download the ZIP for the desired employer type and year
    pass
```

## Gotchas

- Transparent California has no official API -- scraping may break
- GCC site (publicpay.ca.gov) blocks automated access (403 errors) -- use official CSV download
- "Benefits" is employer cost, not employee take-home
- Different agencies report to different systems; TC may have more granular data
- TC's "pension debt" metric is their own calculation
- Data availability varies by agency and year
- GCC is calendar year; budget data is fiscal year -- careful when joining
- Lump Sum Pay in GCC includes one-time payouts that inflate single-year totals
