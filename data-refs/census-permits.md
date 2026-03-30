# Census Bureau Building Permits Survey

## What this is

The U.S. Census Bureau's Building Permits Survey (BPS) tracks new privately-owned residential construction permits issued by ~20,100 permit-issuing jurisdictions nationwide. Data is available at the place (city), county, CBSA (metro area), state, and national levels, going back to 1980+. This is the best leading indicator of development activity -- permits precede construction by 6-18 months.

## Base URL

```
https://www.census.gov/construction/bps/
```

## Data download (Place-level ASCII files)

```
https://www2.census.gov/econ/bps/Place/
```

Files organized by Census region:
- `Place/West Region/` -- California is here (region code 4, division code 9 "Pacific")

### File naming convention

| Type | Pattern | Example | Description |
|------|---------|---------|-------------|
| Annual summary | `<Region><YYYY>A.TXT` | `WE2024A.TXT` | Full-year totals |
| Annual revised | `<Region><YYYY>R.TXT` | `WE2024R.TXT` | Monthly breakdowns |
| Current month | `<Region><YYMM>C.TXT` | `WE2601C.TXT` | Single month |

Region codes: `NE` (Northeast), `MW` (Midwest), `SO` (South), `WE` (West)

## Authentication

None. Fully public. No API key required.

## Field Inventory

| Field # | Type | Example Value | Completeness | Description |
|---------|------|---------------|-------------|-------------|
| 1 | string | `"202499"` | 100% | Survey Date (YYYYMM) |
| 2 | string | `"06"` | 100% | FIPS state code |
| 3 | string | `"060102"` | 100% | BPS Survey ID |
| 4 | string | `"081"` | 100% | FIPS county code |
| 5 | string | `"6010"` | 100% | Census Place code |
| 6 | string | `"60102"` | 100% | FIPS Place code |
| 7 | string | `"99999"` | ~90% | FIPS MCD code |
| 8 | int | `75402` | 100% | 2000 Population (frozen) |
| 16 | int | `12` | 100% | Months reported |
| 17 | string | `"Redwood City"` | 100% | Place Name |
| 18-29 | int/int/int x4 | varies | ~95% | Estimated: buildings, units, valuation by structure type |
| 30-41 | int/int/int x4 | varies | ~90% | Reported only (excludes imputed) |

### Structure types (fields 18-29, repeated)

| Code | Meaning | Fields |
|------|---------|--------|
| 101 | 1-unit (single family) | buildings, units, valuation |
| 103 | 2-units (duplex) | buildings, units, valuation |
| 104 | 3-4 units | buildings, units, valuation |
| 105 | 5+ units (apartments) | buildings, units, valuation |

## Time Coverage

- **First year**: 1980 (place-level); earlier at state/national level
- **Last year**: 2024 annual (as of early 2026)
- **Publication lag**: Annual data released first workday of May for the prior year
- **Monthly data**: Available with ~6-week lag
- **Refresh schedule**: Annual files released once; monthly files updated monthly

## Entity Coverage

- **California places**: ~480 incorporated cities + some unincorporated CDPs
- **San Mateo County**: All 20 incorporated cities report
- **Who doesn't report**: Unincorporated areas (permits through county); some very small jurisdictions
- **Imputation**: Non-responding jurisdictions have data imputed by Census (fields 18-29 include imputed; fields 30-41 are reported-only)

## Data Quality

- **Self-reported by jurisdictions**: Local building departments report to Census. Not independently audited.
- **Imputed data**: ~10-15% of place-level data is imputed for non-reporters. Use "Estimated with imputation" (fields 18-29) for analysis.
- **Valuation**: In thousands of dollars. Reflects construction cost at time of permit, not market value.
- **Accuracy**: Good for counts of units; valuation figures are less reliable (self-reported by applicants).
- **Lag**: Permits precede construction starts by months and completions by 1-2+ years.

## Format Changes Over Time

- No header row (use field layout documentation)
- File format has been stable since ~2004
- Place name field may have footnote suffixes (`#`, `(N)`, `@1`)
- 2000 Population field is frozen at Census 2000 values -- do not use for per-capita
- CBSA-level files added in 2024

## What the Data CANNOT Tell You

- Whether permitted units were actually built (permits != completions)
- Commercial or industrial construction (residential only)
- Renovations or additions (new construction only)
- Affordable vs. market-rate breakdown
- How long from permit to occupancy
- ADU (Accessory Dwelling Unit) permits -- may or may not be included depending on local reporting practices

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| SCO ByTheNumbers | `Place Name` -> `entity_name` | Name matching; strip footnote suffixes |
| DOF population | `Place Name` -> DOF city name | For per-capita permit rates |
| Census demographics | `FIPS Place code` (field 6) | Direct join to ACS place-level data |
| RHNA targets | City name or FIPS code | HCD RHNA data uses city names |
| Property tax (BOE) | Via city name | No direct code-based join |

## Refresh Schedule

- Annual data: first workday of May for prior calendar year
- Monthly data: ~6 weeks after reference month
- Check: visit `https://www2.census.gov/econ/bps/Place/West%20Region/` and look for latest year file

## Key FIPS codes for San Mateo County

| City | FIPS Place Code |
|------|----------------|
| Redwood City | 60102 |
| San Mateo | 68252 |
| Daly City | 17918 |
| South San Francisco | 73262 |
| San Carlos | 65028 |
| Menlo Park | 46870 |
| Foster City | 25338 |
| Belmont | 05108 |
| San Bruno | 65070 |
| Half Moon Bay | 31708 |

San Mateo County FIPS: `06081`
CBSA (San Francisco-Oakland-Berkeley): `41860`

## How to query

```python
import csv
import io
import httpx

async def get_ca_permits(year: int = 2024):
    url = f"https://www2.census.gov/econ/bps/Place/West%20Region/we{year}a.txt"
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)
        resp.raise_for_status()

    reader = csv.reader(io.StringIO(resp.text))
    results = []
    for row in reader:
        if len(row) < 29:
            continue
        fips_state = row[1].strip()
        if fips_state != "06":
            continue
        results.append({
            "survey_date": row[0].strip(),
            "fips_state": fips_state,
            "fips_county": row[3].strip(),
            "fips_place": row[5].strip(),
            "place_name": row[16].strip(),
            "single_family_units": int(row[18]) if row[18].strip() else 0,
            "duplex_units": int(row[21]) if row[21].strip() else 0,
            "three_four_units": int(row[24]) if row[24].strip() else 0,
            "five_plus_units": int(row[27]) if row[27].strip() else 0,
        })
    return results
```

## Gotchas

- Files have NO header row -- use the field layout
- Valuation is in thousands of dollars
- Place names may have footnote suffixes (`#`, `(N)`, `@1`) -- strip before matching
- `(N)` means added after 2004 universe; NOT in summary statistics
- The 2000 Population field is frozen -- do not use for per-capita
- Not all jurisdictions issue permits (unincorporated areas through county)
- Annual data typically released first workday of May
- "Reported and Imputed" (fields 18-29) is usually what you want
