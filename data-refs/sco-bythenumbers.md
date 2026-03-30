# CA State Controller: ByTheNumbers

## What this is

The California State Controller's Office publishes standardized financial data for every city, county, special district, and transit operator in the state via a Socrata-powered open data platform. Data goes back ~20 years (FY 2002-03 through 2023-24). This is the single best source for comparing government spending across California jurisdictions.

## Base URL

```
https://bythenumbers.sco.ca.gov
```

Sub-portals:
- Cities: `bythenumbers.sco.ca.gov`
- Counties: `counties.bythenumbers.sco.ca.gov`
- Special Districts: `districts.bythenumbers.sco.ca.gov`
- Transit: `transit.bythenumbers.sco.ca.gov`
- Property Tax: `propertytax.bythenumbers.sco.ca.gov`
- Roads/Streets: `roads.bythenumbers.sco.ca.gov`, `streets.bythenumbers.sco.ca.gov`
- Retirement: `retirement.bythenumbers.sco.ca.gov`

## Authentication

None. Fully public. No API key required.

## Rate limits

Standard Socrata limits. No published cap but be polite (~1 req/sec).

## Key datasets

### City Expenditures
- **Socrata ID**: `ju3w-4gxp`
- **Endpoint**: `https://bythenumbers.sco.ca.gov/resource/ju3w-4gxp.json`
- **Columns**: `fiscal_year`, `county`, `entity_name`, `category`, `subcategory_1`, `subcategory_2`, `line_description`, `value`, `estimated_population`
- **Categories include**: Public Safety, Transportation, Community Development, Health, Culture & Leisure, General Government, Utilities, Debt Service

### City Expenditures Per Capita
- **Socrata ID**: `ykhf-vfsr`

### City Pension Data
- **Socrata ID**: `83vk-3ee7`
- **Years**: 2021-2024

### Special District Expenditures
- **Socrata ID**: `m9u3-wdam`

## How to query (SODA API)

Filter by city:
```
GET https://bythenumbers.sco.ca.gov/resource/ju3w-4gxp.json?entity_name=Redwood City
```

Filter by city and year:
```
GET https://bythenumbers.sco.ca.gov/resource/ju3w-4gxp.json?entity_name=Redwood City&fiscal_year=2022-2023
```

Filter by category:
```
GET https://bythenumbers.sco.ca.gov/resource/ju3w-4gxp.json?entity_name=Redwood City&category=Public Safety
```

SoQL query (SQL-like):
```
GET https://bythenumbers.sco.ca.gov/resource/ju3w-4gxp.json?$where=entity_name='Redwood City' AND fiscal_year='2022-2023'&$order=value DESC&$limit=50
```

Compare two cities:
```
GET https://bythenumbers.sco.ca.gov/resource/ju3w-4gxp.json?$where=entity_name in ('Redwood City','Mountain View') AND fiscal_year='2022-2023'&$order=entity_name,category
```

Bulk CSV download:
```
GET https://bythenumbers.sco.ca.gov/api/views/ju3w-4gxp/rows.csv?accessType=DOWNLOAD
```

## What to do with it

### Basic city spending profile
Query all expenditures for a city and fiscal year. Group by `category` to see the top-level breakdown (Public Safety, Transportation, etc.). Drill into `subcategory_1` and `subcategory_2` for detail.

### Multi-year trend
Query the same city across all fiscal years. Plot spending by category over time. Identify where growth is fastest (usually: public safety personnel costs and pension contributions).

### City comparison
Pull the same fiscal year for multiple similar-sized cities. Compare per-capita spending by category. Identify outliers: "Redwood City spends 40% more per capita on public safety than Mountain View. Why?"

### Pension burden
Use the pension dataset (`83vk-3ee7`) to see employer pension contributions as a share of total spending. Compare across cities.

## Field Inventory

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `fiscal_year` | string | `"2022-2023"` | 100% |
| `county` | string | `"San Mateo"` | 100% |
| `entity_name` | string | `"Redwood City"` | 100% |
| `category` | string | `"Public Safety"` | 100% |
| `subcategory_1` | string | `"Police"` | ~95% (some rows blank) |
| `subcategory_2` | string | `"Salaries and Wages"` | ~80% (often blank) |
| `line_description` | string | `"Regular Employees"` | ~70% |
| `value` | number/string | `45678901.23` | 100% (but may be string) |
| `estimated_population` | number | `84000` | ~98% (missing for some small cities) |

## Time Coverage

- **First year**: FY 2002-03
- **Last year**: FY 2023-24 (as of early 2026; FY 2024-25 expected mid-2026)
- **Publication lag**: 12-18 months after fiscal year end (FY ending June 2024 published ~late 2025)
- **Refresh schedule**: Annual, typically published October-January for the prior fiscal year

## Entity Coverage

- **Cities**: All 482 incorporated cities in California report
- **Counties**: All 58 counties
- **Special Districts**: ~2,000 of ~3,400 independent special districts (many small districts do not report or report late)
- **Who doesn't report**: Very small special districts, some JPAs (Joint Powers Authorities), redevelopment successor agencies
- **Why gaps**: SCO relies on voluntary reporting for some district types; filing deadlines are not strictly enforced

## Data Quality

- **Self-reported**: Cities and counties submit their own financial data to the SCO using standardized forms. Not independently audited by SCO.
- **Consistency**: Category definitions are standardized, but cities have discretion in how they classify some expenditures (especially at subcategory level).
- **Known issues**: Some cities combine categories (e.g., "General Government and Public Safety" as a single line). Some small cities have incomplete subcategory breakdowns.
- **Vs. city budget documents**: SCO data may differ from a city's own adopted budget because SCO uses its own reporting categories. The dollar totals should match roughly, but category breakdowns may not align perfectly.

## Format Changes Over Time

- Pre-2010 data may have fewer subcategory columns
- Enterprise fund reporting became more granular around 2012
- Pension-specific dataset (`83vk-3ee7`) only covers 2021-2024; for earlier pension data, extract from the expenditure categories
- Population estimates changed source (Census 2010 vs 2020 benchmarks) around 2021

## What the Data CANNOT Tell You

- **Why** a city spends what it does (policy choices, mandates, contracts)
- Staffing levels (headcount is not in this dataset)
- Service quality or outcomes (spending input only, not output)
- How spending relates to revenue (this is the expenditure side only; revenue is a separate dataset)
- Department-level budgets (categories are functional, not organizational)
- Capital project details (capital outlay is a lump category)
- Contract vs. in-house service delivery

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| Census data | `entity_name` -> Census place name | Name matching required; some cities have different Census names |
| DOF population | `entity_name` -> DOF city name | Usually exact match |
| CalPERS pension | `entity_name` -> CalPERS agency name | Close but not always exact; CalPERS uses "City of Redwood City" |
| CDE school data | Via TRA or manual mapping | No direct key; a city may contain multiple school districts |
| DOJ crime data | `entity_name` -> agency name, `county` | Crime data is by agency (PD), not city; most 1:1 |
| Transparent CA | `entity_name` -> agency slug | Slug is kebab-case of city name |
| SCO pension dataset | `entity_name` + `fiscal_year` | Same portal, direct join |

## Refresh Schedule

- New data typically drops October-January for the prior fiscal year
- Check for updates: browse `https://bythenumbers.sco.ca.gov` and look at the "Last Updated" date on the dataset page
- The Socrata metadata endpoint shows update timestamps:
  ```
  GET https://bythenumbers.sco.ca.gov/api/views/ju3w-4gxp.json
  ```
  Look for `rowsUpdatedAt` field

## Example: Quick spending profile

```python
import httpx

async def get_city_spending(city: str, year: str = "2022-2023"):
    url = "https://bythenumbers.sco.ca.gov/resource/ju3w-4gxp.json"
    params = {
        "$where": f"entity_name='{city}' AND fiscal_year='{year}'",
        "$order": "value DESC",
        "$limit": 200,
    }
    async with httpx.AsyncClient() as client:
        resp = await client.get(url, params=params)
        return resp.json()
```

## Gotchas

- `fiscal_year` is a string like `"2022-2023"`, not a number
- `value` is the dollar amount but may be stored as a string in some responses -- cast to float
- Some line items have negative values (transfers, offsets)
- City names must match exactly (case-sensitive in some queries): use `"Redwood City"` not `"redwood city"`
- Not all cities report every year -- check for gaps
- Special districts use a different dataset ID than cities
- The data reflects what cities REPORTED to the SCO, which may differ from their own budget documents due to reporting standards
