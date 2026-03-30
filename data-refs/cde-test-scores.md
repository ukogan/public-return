# CA Department of Education: Test Scores (CAASPP)

## What this is

The California Assessment of Student Performance and Progress (CAASPP) publishes annual test results for every school and district in California. This is the primary outcome metric for K-12 education spending. Data is available as bulk CSV downloads -- no API, but the files are well-structured and freely downloadable.

## Data URL

Research files (bulk download):
```
https://caaspp-elpac.ets.org/caaspp/ResearchFileListSB?ps=true&lstTestYear=2024&lstTestType=B
```

Change `lstTestYear` for different years. Available from 2014-15 (2015) through 2024-25 (2025).

## Authentication

None. Public download. No key required.

## File format

- Caret-delimited CSV (separator: `^`)
- Also available as fixed-width TXT
- Files range from 8 MB to 200+ MB depending on granularity
- One row per school/district/subgroup/grade/test combination

## Field Inventory

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `County_Code` | string(2) | `"41"` | 100% |
| `District_Code` | string(5) | `"69005"` | 100% |
| `School_Code` | string(7) | `"0000000"` | 100% |
| `Filler` | string | `""` | N/A |
| `Test_Year` | int | `2024` | 100% |
| `Subgroup_ID` | int | `1` | 100% |
| `Grade` | int | `13` | 100% |
| `Test_Id` | int | `1` | 100% |
| `CAASPP_Reported_Enrollment` | int | `8500` | ~98% |
| `Students_Tested` | int | `8200` | ~98% |
| `Students_with_Scores` | int | `8100` | ~98% |
| `Mean_Scale_Score` | float | `2523.4` | ~95% (suppressed for small N) |
| `Percentage_Standard_Exceeded` | float/string | `25.3` or `*` | ~90% (`*` = suppressed) |
| `Percentage_Standard_Met` | float/string | `30.1` or `*` | ~90% |
| `Percentage_Standard_Met_and_Above` | float/string | `55.4` or `*` | ~90% |
| `Percentage_Standard_Nearly_Met` | float/string | `22.3` or `*` | ~90% |
| `Percentage_Standard_Not_Met` | float/string | `22.3` or `*` | ~90% |
| `Type_Id` | int | `7` | 100% |
| `Area` | int | various | 100% |

## Time Coverage

- **First year**: 2015 (school year 2014-15; first year of Smarter Balanced assessments)
- **Last year**: 2025 (school year 2024-25, if released)
- **COVID gap**: 2020 and 2021 data is missing or near-empty (testing canceled statewide)
- **Publication lag**: Results typically released September-October for the prior spring's tests
- **Refresh schedule**: Annual; files are posted once and not revised (corrections in next year's file)

## Entity Coverage

- **Schools**: ~10,000 schools statewide
- **Districts**: ~1,050 school districts + 58 county offices
- **Charter schools**: Included, reported under their authorizing district
- **Who doesn't report**: Private schools, home-schooled students, students exempted from testing (parental opt-out, severe disabilities)
- **Participation rate**: ~95% of enrolled students statewide; lower in some wealthy districts (higher opt-out rates)

## Data Quality

- **Standardized assessment**: Smarter Balanced Consortium tests administered statewide under controlled conditions. Results are comparable across districts.
- **Suppression rules**: Results suppressed (`*`) when fewer than 11 students tested in a subgroup/grade/test combination. This affects small schools and small subgroups.
- **COVID disruption**: Even post-2021 data shows pandemic effects. 2022 scores were significantly lower than 2019 in most districts. Recovery trajectories vary.
- **Opt-out bias**: Higher opt-out rates in wealthier districts may slightly depress their reported proficiency (opt-out students tend to be higher-performing).
- **Score comparability over time**: Smarter Balanced tests have been consistent since 2015, so year-over-year comparison is valid (unlike the transition from CST to CAASPP in 2014-15).

## Format Changes Over Time

- 2015: First year of Smarter Balanced; no prior-year comparison possible
- 2020-2021: Data missing (COVID)
- 2022: First full post-COVID year; lower scores across the board
- File column layout has been stable since 2015, but verify column count when parsing

## What the Data CANNOT Tell You

- Why scores changed (curriculum, staffing, funding, demographics, pandemic effects)
- Student growth over time (CAASPP is a snapshot, not a longitudinal tracker -- no individual student tracking in public data)
- How a specific school's instruction quality compares (scores reflect student demographics as much as teaching)
- College readiness beyond ELA/math proficiency
- Performance of private school or home-schooled students
- Teacher effectiveness (no public teacher-level score data)

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| CDE SACS (finances) | `County_Code` + `District_Code` -> `Ccode` + `Dcode` | Direct match; zero-pad codes |
| SCO ByTheNumbers | Manual mapping: district -> city | A city may contain multiple school districts |
| Census demographics | CDS code -> NCES district ID -> Census SDUNI | Requires crosswalk file from NCES |
| Transparent CA | District name matching | Name format differs; fuzzy match needed |
| DOF population | No direct join | School districts don't align to cities; use county-level or manual mapping |

## Refresh Schedule

- New test results typically released September-October
- Check: visit the research files page and look for the latest `lstTestYear` value
- Historical files remain available at the same URLs

## Key columns

| Column | Description |
|--------|-------------|
| `County_Code` | 2-digit county FIPS (San Mateo = 41) |
| `District_Code` | 5-digit district code |
| `School_Code` | 7-digit school code (0000000 = district aggregate) |
| `Test_Year` | e.g., 2024 |
| `Subgroup_ID` | 1 = All Students, 74 = Socioeconomically Disadvantaged, etc. |
| `Grade` | 13 = All Grades combined |
| `Test_Id` | 1 = ELA, 2 = Math |
| `Students_Tested` | Count |
| `Percentage_Standard_Met_and_Above` | The key outcome metric |
| `Percentage_Standard_Exceeded` | Top performers |
| `Percentage_Standard_Not_Met` | Lowest performers |

## How to use

### Download and filter

```python
import csv
import io
import httpx

async def get_district_scores(county_code: str, district_code: str, year: int = 2024):
    """Download CAASPP data and filter to a specific district."""
    # The entity-level file is smaller than the full file
    url = f"https://caaspp-elpac.ets.org/caaspp/ResearchFileListSB?ps=true&lstTestYear={year}&lstTestType=B"
    # Direct file URL pattern (entity-level, all students):
    file_url = f"https://caaspp-elpac.ets.org/caaspp/DashViewReportSB?ps=true&lstTestYear={year}&lstTestType=B&lstCounty={county_code}&lstDistrict={district_code}&lstSchool=0000000"

    # For bulk analysis, download the research file:
    # sb_ca{year}_all_csv_v3.zip from the research files page
    # Then filter by County_Code and District_Code
    pass
```

### Key district codes for 94062

| District | County Code | District Code | CDS Code |
|----------|-------------|---------------|----------|
| Redwood City Elementary | 41 | 69005 | 41-69005 |
| Sequoia Union High | 41 | 69062 | 41-69062 |

### What questions this answers

- What percentage of students in my district meet grade-level standards in ELA and math?
- How does my district compare to similar districts?
- Has performance improved or declined over the last 5-10 years?
- Is there an achievement gap between subgroups (income, race, English learner status)?
- How do per-pupil spending levels correlate with test performance across districts?

### Combining with spending data

The power is in the join: pull spending from CDE SACS or SCO ByTheNumbers, pull outcomes from CAASPP, and compare across districts. This answers: "Are districts that spend more per pupil actually getting better results?"

Spoiler: the correlation is weak, because spending differences are driven largely by pension obligations and personnel costs, not by classroom resources.

## Gotchas

- File is caret-delimited (`^`), not comma-delimited
- `Percentage_Standard_Met_and_Above` may be `*` (suppressed for small student counts <11)
- `Subgroup_ID` 1 = "All Students" is what you usually want for district comparison
- `Grade` 13 = "All Grades" aggregate
- `School_Code` 0000000 = district-level aggregate (not a specific school)
- Files are large -- download once and cache locally
- 2020 and 2021 data is missing or incomplete due to COVID testing cancellations
