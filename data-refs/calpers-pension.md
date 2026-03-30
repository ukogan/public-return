# CalPERS Pension Data

## What this is

The California Public Employees' Retirement System (CalPERS) is the largest public pension fund in the US, managing retirement benefits for ~2 million members across ~3,000 public employers. CalPERS publishes actuarial valuation reports for every contracting public agency, disclosing funded status, unfunded liabilities, and required employer contribution rates. This data is critical for understanding how much of a city's budget is consumed by pension obligations.

**Important**: San Mateo County employees (including the county itself) are NOT in CalPERS. They use SamCERA (San Mateo County Employees' Retirement Association). Cities within San Mateo County (Redwood City, San Mateo, etc.) ARE in CalPERS. See the SamCERA section at the bottom.

## Data sources

### 1. Summary Valuation Results (Interactive Tool)

```
https://www.calpers.ca.gov/employers/actuarial-resources/summary-valuation-results-overview
```

Full-window tool:
```
https://www.calpers.ca.gov/employers/actuarial-resources/summary-valuation-results-overview/summary-valuation-full-window
```

### 2. Individual Agency Valuation Reports (PDF)

```
https://www.calpers.ca.gov/employers/actuarial-resources/public-agency-actuarial-valuation-reports
```

### 3. SCO ByTheNumbers - City Pension Dataset

- **Socrata ID**: `83vk-3ee7`
- **Endpoint**: `https://bythenumbers.sco.ca.gov/resource/83vk-3ee7.json`
- **Years**: 2021-2024

## Authentication

None. All data is public.

## Field Inventory

### SCO Pension Dataset (83vk-3ee7)

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `entity_name` | string | `"Redwood City"` | 100% |
| `fiscal_year` | string | `"2023-2024"` | 100% |
| `county` | string | `"San Mateo"` | 100% |
| Various pension fields | decimal | varies | ~90% |

### CalPERS Valuation Report Fields

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| Accrued Liability | decimal | `$450,000,000` | 100% (in PDF) |
| Market Value of Assets (MVA) | decimal | `$340,000,000` | 100% |
| Unfunded Accrued Liability (UAL) | decimal | `$110,000,000` | 100% |
| Funded Ratio | percentage | `75.5%` | 100% |
| Employer Normal Cost Rate | percentage | `12.5%` | 100% |
| UAL Amortization Payment | decimal | `$8,500,000` | 100% |
| Total Employer Contribution Rate | percentage | `38.2%` | 100% |
| Active Members | int | `350` | 100% |
| Covered Payroll | decimal | `$45,000,000` | 100% |

## Time Coverage

- **SCO pension dataset**: FY 2021-22 through FY 2023-24 only
- **CalPERS valuation reports**: Latest 3 years of PDFs available online (~2021-2023 valuations)
- **Summary Valuation tool**: Covers ~10 years of historical data (varies by field)
- **Publication lag**: 2-year lag. June 30, 2023 valuation published mid-2024, sets FY 2025-26 rates.
- **Refresh schedule**: Annual; new valuations released ~October-December for the prior June 30

## Entity Coverage

- **Agencies**: ~3,000 contracting public agencies (cities, counties, special districts, schools for classified staff)
- **Plan types**: Most agencies have Miscellaneous (non-safety) and Safety (police/fire) plans
- **Who is NOT in CalPERS**: San Mateo County (SamCERA), LA County (LACERA), SF (SFERS), 20 other 1937 Act counties, UC system (UCRS), CalSTRS (teachers)
- **Risk pools**: Small agencies (<100 active members in a plan) are in CalPERS risk pools; their funded ratio reflects pool experience, not individual agency

## Data Quality

- **Actuarial standard**: Valuations prepared by CalPERS actuaries following professional standards (ASB)
- **Assumptions matter**: Funded ratios depend heavily on discount rate (currently 6.8%) and demographic assumptions. A lower discount rate would show larger unfunded liabilities.
- **Market value vs actuarial value**: CalPERS smooths investment gains/losses over 5 years. Market value funded ratio can differ significantly from actuarial value funded ratio.
- **PDF format**: Individual valuation reports are PDFs, not structured data. The Summary Valuation tool and SCO dataset are the machine-readable options.

## Format Changes Over Time

- Pre-2018: CalPERS used a higher discount rate (7.5%+); funded ratios were higher
- 2018: Discount rate lowered to 7.0%; funded ratios dropped
- 2021: Discount rate lowered to 6.8%; further impact
- UAL amortization policies changed in 2013 (moved from rolling 30-year to declining 20-year)
- PEPRA (2013) created new benefit tiers but did not change reporting format

## What the Data CANNOT Tell You

- Whether a city will actually make its pension payments (political/fiscal risk)
- What happens if CalPERS investment returns miss assumptions
- Individual employee pension benefits
- How pension costs will change beyond CalPERS' own projections (which assume smooth investment returns)
- The political feasibility of pension reform
- OPEB (Other Post-Employment Benefits like retiree health) -- separate from CalPERS pensions

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| SCO ByTheNumbers | `entity_name` -> `entity_name` | Usually matches; CalPERS uses "City of X" format sometimes |
| Transparent CA | Agency name matching | To compute pension per employee |
| CDE SACS | District name | School districts are in CalPERS for classified staff; CalSTRS for teachers |
| DOF population | Via city name | To compute per-capita pension burden |

## Refresh Schedule

- New valuations: October-December for the prior June 30
- SCO pension dataset: Updates with the main ByTheNumbers refresh (October-January)
- Check CalPERS: visit the Public Agency Actuarial Valuation Reports page for the latest year

## CalPERS plan types

Most cities have two CalPERS plans:
- **Miscellaneous**: Non-safety employees (admin, planning, public works, etc.)
- **Safety**: Police and fire employees (higher benefits, higher costs)

PEPRA (2013 reform) created lower-cost tiers for employees hired after January 1, 2013, but Classic members (pre-PEPRA) still dominate costs at most agencies.

## SamCERA (San Mateo County)

San Mateo County and its direct employees use SamCERA, not CalPERS.

```
https://www.samcera.org/actuarial-valuations
```

- As of June 30, 2024: funded ratio of 87.6%, total fund value of $6.73 billion
- Financial reports: `https://www.samcera.org/financial-reports`
- SamCERA's funded ratio (87.6%) is significantly higher than the average CalPERS agency statewide (~68%)

## How to query

### SCO pension data via SODA API

```python
import httpx

async def get_city_pension_data(city: str, year: str = "2023-2024"):
    url = "https://bythenumbers.sco.ca.gov/resource/83vk-3ee7.json"
    params = {
        "$where": f"entity_name='{city}' AND fiscal_year='{year}'",
        "$limit": 100,
    }
    async with httpx.AsyncClient() as client:
        resp = await client.get(url, params=params)
        return resp.json()
```

## Gotchas

- CalPERS valuation reports are PDFs, not structured data
- Valuations have a 2-year lag: June 30, 2023 valuation sets FY 2025-26 rates
- "Funded ratio" can be market value or actuarial value -- these differ
- Each city may have multiple plans (Miscellaneous, Safety, sometimes separate tiers)
- Small cities may be in CalPERS risk pools -- their funded ratio reflects the pool
- Employer contribution rates = percentage of payroll PLUS a fixed dollar UAL payment
- San Mateo County (SamCERA) and UC system (UCRS) are separate from CalPERS
- The SCO pension dataset only covers 2021-2024; for older data, use valuation reports
