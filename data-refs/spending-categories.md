# Normalizer: Spending Category Taxonomy

## What this does

Maps spending categories from different California government data sources into a single universal taxonomy so you can honestly compare spending across cities, counties, school districts, and special districts. Without normalization, "Public Safety" in one dataset and "Public Protection" in another look like different things when they mean the same thing, and "General Government" hides very different cost structures depending on entity type.

## The problem

Each SCO reporting system uses different category names:

- **Cities** (dataset `ju3w-4gxp`): "Public Safety", "Transportation", "Community Development", "Health", "Culture and Leisure", "General Government"
- **Counties** (dataset `uctr-c2j8`): "Public Protection", "Public Ways and Facilities", "Education", "Public Assistance", "Health", "Sanitation", "Recreation and Cultural Services", "General Government"
- **Special Districts** (dataset `m9u3-wdam`): "Salaries and Wages", "Services and Supplies", "Fixed Assets", "Employee Benefits" (by object, not by function)
- **School Districts** (CDE SACS): Function codes 1000-9000 with a completely different taxonomy: "Instruction", "School Administration", "Pupil Services", "Plant Services"

## Universal taxonomy

| Universal Category | Code | Description |
|-------------------|------|-------------|
| **Public Safety** | `PS` | Police, fire, corrections, prosecution, courts, animal control, emergency services |
| **Infrastructure** | `INF` | Roads, bridges, transit, water, sewer, solid waste, airports, harbors, public works |
| **Health & Human Services** | `HHS` | Public health, hospitals, mental health, social services, public assistance, housing |
| **Education** | `EDU` | K-12 instruction, libraries, community colleges, after-school programs |
| **Community & Culture** | `CC` | Parks, recreation, arts, community events, open space, leisure facilities |
| **General Administration** | `ADM` | Elected officials, finance, HR, legal, city/county manager, IT, general overhead |
| **Debt & Capital** | `DC` | Debt service, bond payments, capital outlay, major construction projects |
| **Personnel Costs (Cross-cutting)** | `PER` | Pension contributions, employee benefits -- reported separately because these inflate every other category |

**Note on Personnel Costs**: This is not a functional category. Pension and benefit costs are embedded within every other category. The `PER` code is used when a data source reports by object rather than function. Do NOT double-count by adding PER to other categories.

## Field Inventory

This normalizer does not have its own data source. It maps fields from other sources:

| Source | Input Field | Maps To | Completeness |
|--------|-----------|---------|-------------|
| SCO Cities | `category` | Universal code | 100% of rows mappable |
| SCO Counties | `category` | Universal code | ~95% (some combined categories) |
| SCO Special Districts | `category` + district type | Universal code | ~80% (object-based reporting) |
| CDE SACS | `Function` code | Universal code | 100% |
| CDE SACS | `Object` code | `PER` for pension/benefits | 100% |

## Time Coverage

- The mapping is stable over time; SCO category names have not changed significantly since 2003
- SACS function codes have been stable since 2004
- The universal taxonomy itself is version 1.0 (created for Public Return)

## Data Quality

- **Mapping accuracy**: ~95% of spending can be unambiguously mapped. The remaining 5% involves judgment calls on combined categories and "Other" categories.
- **Known ambiguities**: "Community Development" (INF or ADM?), combined categories, "Other Expenditures"
- **Validation**: Always verify enterprise fund treatment is consistent and pension costs are not double-counted

## What the Data CANNOT Tell You

- Whether spending within a category is efficient or effective
- How to split combined categories when subcategory data is unavailable
- The "right" amount to spend in any category (that's a policy question)

## Mapping tables

### SCO Cities -> Universal

| SCO City Category | Universal | Notes |
|------------------|-----------|-------|
| Public Safety | **PS** | Direct match |
| Transportation | **INF** | Roads, streets, transit |
| Community Development | **INF** | Planning, building inspection, code enforcement, redevelopment |
| Health | **HHS** | Direct match |
| Culture and Leisure | **CC** | Parks, recreation, libraries, arts |
| General Government | **ADM** | Elected officials, city manager, finance, legal, HR |
| Public Utilities | **INF** | Water, sewer, electric, gas (enterprise fund) |
| Other Expenditures | varies | Inspect subcategory to classify |
| Capital Outlay | **DC** | Major construction, equipment |
| Debt Service | **DC** | Bond payments, interest |
| General Government and Public Safety | split | Inspect subcategories |
| All Enterprise Funds | **INF** | (except Hospital -> HHS) |
| Internal Service Fund | **ADM** | Fleet, purchasing, self-insurance |

### SCO Counties -> Universal

| SCO County Category | Universal | Notes |
|--------------------|-----------|-------|
| Public Protection | **PS** | Sheriff, DA, probation, courts, fire |
| Public Ways and Facilities | **INF** | Roads, bridges |
| Education | **EDU** | County Office of Education, libraries |
| Public Assistance | **HHS** | CalWORKs, CalFresh, General Relief |
| Health | **HHS** | Public health, behavioral health |
| Sanitation | **INF** | Waste management, water quality |
| Recreation and Cultural Services | **CC** | Parks, community centers |
| General Government | **ADM** | Board of Supervisors, assessor, auditor, etc. |

### CDE SACS -> Universal

| SACS Function Code | Universal | Sub-category |
|-------------------|-----------|-------------|
| 1000 (Instruction) | **EDU** | Classroom instruction |
| 2100-2600 (Instructional support) | **EDU** | Curriculum, library, tech |
| 2700 (School administration) | **ADM** | Principals, school office |
| 3100 (Guidance/counseling) | **HHS** | Student support |
| 3600 (Transportation) | **INF** | School buses |
| 3700 (Food services) | **HHS** | Cafeteria |
| 4000 (Ancillary/athletics) | **CC** | Sports, extracurriculars |
| 7100-7700 (General admin) | **ADM** | District office, board |
| 8000-8999 (Plant services) | **INF** | Maintenance, custodial |
| 9000-9999 (Other outgo) | **DC** | Debt service, transfers |

### SACS Object Codes for pension

| SACS Object Code | Universal | Description |
|-----------------|-----------|-------------|
| 3101-3102 | **PER** | CalSTRS employer contributions |
| 3201-3202 | **PER** | CalPERS employer contributions |
| 3401-3602 | **PER** | Health/welfare benefits |

## How to apply

```python
CITY_CATEGORY_MAP = {
    "Public Safety": "PS",
    "Transportation": "INF",
    "Community Development": "INF",
    "Health": "HHS",
    "Culture and Leisure": "CC",
    "General Government": "ADM",
    "Public Utilities": "INF",
    "Capital Outlay": "DC",
    "Debt Service": "DC",
    "Debt Service and Capital Outlay": "DC",
    "Internal Service Fund": "ADM",
    "Other Expenditures": "ADM",
}

def sacs_function_to_universal(func_code: str) -> str:
    code = int(func_code)
    if 1000 <= code <= 1999: return "EDU"
    if 2000 <= code <= 2699: return "EDU"
    if code == 2700: return "ADM"
    if 3000 <= code <= 3199: return "HHS"
    if code == 3600: return "INF"
    if code == 3700: return "HHS"
    if 4000 <= code <= 4999: return "CC"
    if 5000 <= code <= 5999: return "CC"
    if 7000 <= code <= 7999: return "ADM"
    if 8000 <= code <= 8999: return "INF"
    if 9000 <= code <= 9999: return "DC"
    return "ADM"

UNIVERSAL_LABELS = {
    "PS": "Public Safety",
    "INF": "Infrastructure & Utilities",
    "HHS": "Health & Human Services",
    "EDU": "Education",
    "CC": "Community & Culture",
    "ADM": "General Administration",
    "DC": "Debt & Capital",
    "PER": "Personnel Costs (Cross-cutting)",
}
```

## Tricky cases

1. **"General Government" varies by entity type**: County ADM is larger than city ADM because counties run more mandatory functions (assessor, recorder, etc.)
2. **Community Development**: Mapped to INF; some subcategories are closer to ADM
3. **Enterprise funds distort comparisons**: Exclude or note which cities operate utilities
4. **Special districts report by object, not function**: Use district type to infer function
5. **Pension costs are embedded everywhere**: Pull pension separately from Object 3000-series; do not double-count
6. **Combined categories**: Some entities report "General Government and Public Safety" -- inspect subcategories or flag as approximate
7. **Capital vs. operating**: Large one-time capital projects create spikes; consider separating

## Validation checklist

- [ ] Enterprise fund treatment is consistent
- [ ] Combined categories are flagged or split
- [ ] Pension costs are not double-counted
- [ ] Capital outlays are identified (one-time vs. recurring)
- [ ] Per-capita denominators use consistent population sources
- [ ] Fiscal years match across entities
- [ ] Entity types being compared are acknowledged
