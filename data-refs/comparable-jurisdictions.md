# Normalizer: Comparable Jurisdiction Methodology

## What this does

Defines how to find a defensible set of "peer" jurisdictions for any California city, county, or school district. Comparisons are the backbone of Public Return -- they turn raw numbers into meaning. This skill ensures peer groups are honest, not cherry-picked.

## Why this is hard

No two jurisdictions are truly comparable. The goal is to control for the variables that most explain spending differences:

1. **Population/enrollment size** -- Economies of scale
2. **Income/wealth** -- Revenue capacity and service expectations
3. **Demographics** -- Age, poverty, English learners drive service demand
4. **Geography/region** -- Cost of living and labor markets
5. **Governance structure** -- What services an entity provides

## Data sources for comparison metrics

| Metric | Source | How to Get It |
|--------|--------|---------------|
| Population | Census ACS 5-year or DOF E-1 | `api.census.gov` Table B01003 or DOF download |
| Median household income | Census ACS 5-year | Table B19013 |
| % below poverty | Census ACS 5-year | Table B17001 |
| Median home value | Census ACS 5-year | Table B25077 |
| City expenditure per capita | SCO ByTheNumbers | Dataset `ju3w-4gxp` |
| School enrollment (ADA) | CDE SACS | ADA field |
| % socioeconomically disadvantaged | CDE DataQuest | FRPM data |
| % English learners | CDE DataQuest | EL enrollment |
| Services provided | SCO ByTheNumbers | Presence/absence of enterprise fund categories |

## Field Inventory

This normalizer produces a comparison set, not a single data source. Key output fields:

| Field | Type | Example | Notes |
|-------|------|---------|-------|
| Target entity | string | `"Redwood City"` | The entity being analyzed |
| Peer entity | string | `"San Mateo"` | Each comparison entity |
| Similarity score | float | `0.08` | 0 = identical, 1 = maximally different |
| Population | int | `105000` | From DOF E-1 |
| Median income | int | `125000` | From Census ACS |
| % poverty | float | `6.0` | From Census ACS |
| Region | string | `"Bay Area"` | See region definitions |
| Structural notes | string | `"Operates own utilities"` | Key governance differences |

## Time Coverage

- Census ACS: 5-year estimates (most recent ~2020-2024)
- DOF E-1: Annual, published each May
- SCO: FY 2002-03 through 2023-24
- Comparison metrics should use the most current available data

## Data Quality

- **DOF vs Census disagreement**: DOF and Census ACS can differ 1-3% for fast-growing cities. Use DOF for per-capita calculations.
- **ACS margin of error**: For small cities, ACS estimates have wide confidence intervals. Note when MOE > 10%.
- **Governance data**: Must be verified manually (does the city operate utilities? contract police/fire?)

## What the Data CANNOT Tell You

- Whether spending differences are "good" or "bad" (that's a policy question)
- Why two similar-looking cities have different outcomes
- How to weight comparison dimensions (the weights below are informed judgments, not statistical derivations)
- Cultural or historical factors that shape governance

## Methodology: Cities

### Step 1: Mandatory filters

| Filter | Rule | Rationale |
|--------|------|-----------|
| State | California only | Cross-state governance differs |
| Population band | 0.33x to 3x target | Economies of scale |
| Governance match | Same major services | Enterprise fund cities can't compare to non-enterprise |

### Step 2: Similarity scoring

| Dimension | Weight | Metric | Distance |
|-----------|--------|--------|----------|
| Population | 25% | Total pop | `abs(log(pop_a/pop_b))` |
| Income | 25% | Median HH income | Relative difference |
| Demographics | 20% | % poverty | Percentage point difference |
| Geography | 20% | Same metro/region | 0=same, 0.3=adjacent, 1=distant |
| Home value | 10% | Median home value | `abs(log(val_a/val_b))` |

### Step 3: Select peer group

1. Rank by similarity score, take top 8-10
2. Verify geographic diversity (not all from one county)
3. Verify range (includes cities above and below target on key metrics)
4. If <5 pass filters, relax population band to 0.25x-4x

### Step 4: Structural adjustment

- Remove enterprise fund spending for utility cities
- Note contracted services (police/fire)
- Separate capital from operating

### Example: Redwood City peers

| City | Pop | Med Income | % Poverty | Region | Score |
|------|-----|-----------|-----------|--------|-------|
| San Mateo | 105K | $125K | 6% | Peninsula | 0.08 |
| Mountain View | 82K | $135K | 5% | South Bay | 0.10 |
| Santa Clara | 127K | $140K | 6% | South Bay | 0.14 |
| Daly City | 104K | $100K | 8% | Peninsula | 0.15 |
| Milpitas | 80K | $130K | 5% | South Bay | 0.16 |
| Hayward | 162K | $95K | 10% | East Bay | 0.22 |

## Methodology: School Districts

### Step 1: Mandatory filters

| Filter | Rule |
|--------|------|
| State | California only |
| District type | Must match (elementary, high, unified) |
| Enrollment band | 0.33x to 3x target ADA |

### Step 2: Similarity scoring

| Dimension | Weight | Metric |
|-----------|--------|--------|
| Enrollment | 20% | ADA |
| % SED | 30% | FRPM % (strongest predictor of scores) |
| % English Learners | 15% | EL % |
| Geography | 20% | Same county/metro |
| Property wealth | 15% | AV per ADA |

### Example: Redwood City Elementary peers

| District | CDS | ADA | % SED | % EL | Region | Score |
|----------|-----|-----|-------|------|--------|-------|
| Jefferson Elem | 41-68619 | 7,000 | 55% | 35% | Peninsula | 0.12 |
| Sunnyvale Elem | 43-69807 | 6,000 | 40% | 25% | South Bay | 0.14 |
| Mountain View Whisman | 43-69450 | 5,200 | 35% | 28% | South Bay | 0.16 |
| San Mateo-Foster City | 41-68999 | 8,500 | 30% | 20% | Peninsula | 0.19 |

## Methodology: Counties

### Mandatory filters

| Filter | Rule |
|--------|------|
| State | California only |
| Population band | 0.33x to 3x |
| Urban/rural | Must match |

### Structural adjustments

- County hospitals (SF, LA, Santa Clara, San Mateo, Alameda)
- Consolidated city-county (SF)
- 1937 Act pension systems (SamCERA, LACERA)

## California region definitions

| Region | Counties |
|--------|----------|
| Bay Area | Alameda, Contra Costa, Marin, Napa, San Francisco, San Mateo, Santa Clara, Solano, Sonoma |
| Central Coast | Monterey, San Benito, San Luis Obispo, Santa Barbara, Santa Cruz, Ventura |
| Sacramento Metro | El Dorado, Placer, Sacramento, Sutter, Yolo, Yuba |
| San Joaquin Valley | Fresno, Kern, Kings, Madera, Merced, San Joaquin, Stanislaus, Tulare |
| SoCal Coastal | Los Angeles, Orange, San Diego |
| SoCal Inland | Imperial, Riverside, San Bernardino |
| North State | Butte, Colusa, Del Norte, Glenn, Humboldt, Lake, Lassen, Mendocino, Modoc, Nevada, Plumas, Shasta, Sierra, Siskiyou, Tehama, Trinity |
| Gold Country | Alpine, Amador, Calaveras, Inyo, Mariposa, Mono, Tuolumne |

## Anti-patterns

- **Do not cherry-pick peers** to support a narrative. Select peers BEFORE looking at the metric being compared.
- **Do not compare across entity types** (city admin vs school admin).
- **Do not ignore structural differences** (utility enterprise cities look expensive).
- **Do not compare raw test scores across different demographics** without subgroup analysis.
- **Do not present as rankings**. Goal is context, not competition.

## When to relax criteria

If <3 peers found, relax in order:
1. Expand population/enrollment band to 0.25x-4x
2. Expand geography to same state region
3. Relax income band from +/-30% to +/-50%
4. Note that few true peers exist
