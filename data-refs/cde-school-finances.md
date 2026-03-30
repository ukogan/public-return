# CA Department of Education: School Finances (SACS)

## What this is

The Standardized Account Code Structure (SACS) is California's uniform financial reporting system for all K-12 local educational agencies (LEAs) -- school districts, county offices of education, and charter schools. Every LEA submits annual "unaudited actual" financial data to CDE using SACS codes. This is the definitive source for understanding how California school districts spend money. Data is available from FY 1995-96 through 2024-25.

For FY 2024-25, 1,743 LEAs (983 districts, 702 charter schools, 58 county offices) submitted data.

## Data URL

Download page:
```
https://www.cde.ca.gov/ds/fd/fd/
```

Direct download (most recent year):
```
https://www3.cde.ca.gov/fiscal-downloads/sacs_data/2024-25/sacs2425.exe
https://www3.cde.ca.gov/fiscal-downloads/sacs_data/2023-24/sacs2324.exe
```

URL pattern for any year:
```
https://www3.cde.ca.gov/fiscal-downloads/sacs_data/{YYYY-YY}/sacs{YYYYYY}.exe
```
Example: `2022-23` -> `sacs2223.exe`

SACS Data Viewer (web UI, 2022-23 onward):
```
https://www.cde.ca.gov/ds/fd/dv/
```

Ed-Data (friendly interface for browsing, not bulk download):
```
https://www.ed-data.org/
```

## Authentication

None. Public download. No key required.

## File format

- Self-extracting EXE containing a Microsoft Access database (`.mdb`)
- Each file is 40-45 MB compressed
- On Mac/Linux, use `7z` or `unzip` to extract (the EXE is a standard ZIP archive)
- The `.mdb` file can be read with `mdbtools` (command line) or Python's `pandas` via `pyodbc`/`mdb-export`

## Field Inventory

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `Ccode` | Text(2) | `"41"` | 100% |
| `Dcode` | Text(5) | `"69005"` | 100% |
| `SchoolCode` | Text(7) | `"0000000"` | 100% |
| `Fiscalyear` | Text(4) | `"2324"` | 100% |
| `Period` | Text(4) | `"A"` | 100% |
| `Fund` | Text(2) | `"01"` | 100% |
| `Resource` | Text(4) | `"0000"` | 100% |
| `Goal` | Text(4) | `"1110"` | 100% |
| `Function` | Text(4) | `"1000"` | 100% |
| `Object` | Text(4) | `"1100"` | 100% |
| `Value` | Decimal | `4567890.12` | 100% (includes $0 and negative) |
| `Dname` | Text(75) | `"Redwood City Elementary"` | 100% |

## Time Coverage

- **First year**: FY 1995-96 (limited data); comprehensive from FY 2003-04
- **Last year**: FY 2024-25 (latest available as of early 2026)
- **Publication lag**: Unaudited actuals published ~December for the prior fiscal year ending June 30
- **Refresh schedule**: Annual; the data file for each year is published once (corrections appear in subsequent interim reports, not retroactive file updates)

## Entity Coverage

- **Districts**: All 983 school districts
- **Charter schools**: ~700 charters file via SACS; ~200 use the "Alternative Form" (separate download)
- **County offices**: All 58 county offices of education
- **Who doesn't report via SACS**: Some charter schools use the alternative form; a few tiny districts may file late
- **Why gaps**: Charter reporting pathways are complex; some charters report through their authorizer

## Data Quality

- **Standardized coding**: SACS codes are uniform statewide, making cross-district comparison valid at the code level
- **Self-reported**: Districts prepare their own reports. Not audited by CDE (though districts must have independent audits).
- **Known inaccuracies**: Function code assignment can vary between districts (e.g., whether a counselor is coded as Function 1000 Instruction or Function 3100 Guidance). Object codes are more reliable.
- **Period "A" = Unaudited Actual**: This is the year-end actual data. Other periods (B = Budget, I1/I2 = Interim) are projections.
- **Negative values**: Adjustments, reversals, and accounting corrections produce negative line items. These are legitimate.

## Format Changes Over Time

- Pre-2004 data uses J-200 format (different structure; archive conversion available)
- LCFF implementation (FY 2013-14) changed revenue resource codes significantly
- PEPRA (2013) did not change SACS codes but changed the magnitude of pension object codes
- The MDB file structure has been consistent since ~2004
- Some newer years include additional tables (ADA, enrollment) within the MDB

## What the Data CANNOT Tell You

- Student outcomes (spending data only; join with CAASPP for outcomes)
- Teacher quality or effectiveness
- How classroom spending translates to instruction quality
- Whether a dollar spent on "Instruction" went to a great teacher or a mediocre one
- How much of a categorical grant actually reached students vs. was consumed by compliance overhead
- Real-time budget status (SACS unaudited actuals are ~6 months after year-end)

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| CAASPP test scores | `Ccode` + `Dcode` -> `County_Code` + `District_Code` | Direct match |
| Transparent CA | `Dname` -> agency name | Name format differs; "Redwood City Elementary" vs "Redwood City Elementary School District" |
| CalPERS pension | `Dname` -> CalPERS agency name | School districts are in CalPERS for classified staff |
| CalSTRS pension | `Ccode` + `Dcode` | CalSTRS employer reports use CDS codes |
| SCO ByTheNumbers | No direct join | School districts are separate from cities in SCO data |
| Census demographics | CDS code -> NCES ID -> Census SDUNI | Requires NCES crosswalk |
| DOF population | No direct join | School district boundaries don't align to city boundaries |

## Refresh Schedule

- Unaudited actuals for FY ending June 30 are typically available by December
- Check: visit `https://www.cde.ca.gov/ds/fd/fd/` and look for the latest year's download link
- Historical files remain available at the same URL pattern

## SACS account code structure

Each financial line item is coded with a 19-digit account string:

```
Fund(2) - Resource(4) - Year(1) - Goal(4) - Function(4) - Object(4) - Site(2)
```

Example: `62-6300-0-1110-1000-4300-01`

### Object codes (what was spent)

| Object Code | Definition |
|-------------|------------|
| 1000-1999 | Certificated Personnel Salaries (teachers, administrators) |
| 2000-2999 | Classified Personnel Salaries (non-credentialed staff) |
| 3000-3999 | Employee Benefits (STRS, PERS, health insurance) |
| 4000-4999 | Books and Supplies |
| 5000-5999 | Services and Other Operating Expenditures |
| 6000-6999 | Capital Outlay |
| 7000-7499 | Other Outgo |
| 7600-7699 | Other Financing Uses |
| 8000-8999 | Revenues and Other Financing Sources |
| 9000-9999 | Balance Sheet |

### Function codes (what service was performed)

| Function | Description |
|----------|-------------|
| 1000-1999 | **Instruction** (classroom teaching) |
| 1000 | Instruction (general) |
| 1110-1190 | Special Education instruction |
| 2000-2999 | **Instruction-Related Services** |
| 2100-2150 | Instructional supervision and administration |
| 2420 | Library, media, and technology |
| 2700 | School administration |
| 3000-3999 | **Pupil Services** |
| 3110 | Guidance and counseling |
| 3140 | Health services |
| 3600 | Pupil transportation |
| 3700 | Food services |
| 4000-4999 | **Ancillary Services** (athletics, etc.) |
| 5000-5999 | **Community Services** |
| 7000-7999 | **General Administration** |
| 7100 | Board and superintendent |
| 7200 | Other general administration |
| 7300-7700 | Fiscal, HR, central services |
| 8000-8999 | **Plant Services** (maintenance, operations, security) |
| 9000-9999 | **Other Outgo** (debt, transfers) |

### Fund codes (which pot of money)

| Fund | Description |
|------|-------------|
| 01 | General Fund (main operating fund for districts) |
| 09 | Charter School Special Revenue Fund |
| 11 | Adult Education |
| 12 | Child Development |
| 13 | Cafeteria |
| 14 | Deferred Maintenance |
| 21 | Capital Building Bond |
| 25 | Capital Facilities |
| 51 | Bond Interest and Redemption |
| 62 | Charter School Enterprise Fund |

### Goal codes (what population is served)

| Goal | Description |
|------|-------------|
| 0000 | Undistributed |
| 0001 | General Education, Pre-K |
| 1110 | Regular Education, K-12 |
| 3100-3800 | Alternative/continuation/vocational schools |
| 5000-5999 | Special Education |
| 7110 | Nonagency - Educational |

## How to use

### Extract and load the data (Mac/Linux)

```bash
pip install mdbtools  # or: brew install mdbtools
curl -o sacs2324.exe https://www3.cde.ca.gov/fiscal-downloads/sacs_data/2023-24/sacs2324.exe
7z x sacs2324.exe -o./sacs2324/
mdb-tables sacs2324/sacs2324.mdb
mdb-export sacs2324/sacs2324.mdb SACS > sacs2324.csv
```

### Load into Python

```python
import subprocess
import pandas as pd
import io

def load_sacs(mdb_path: str, table: str = "SACS") -> pd.DataFrame:
    result = subprocess.run(
        ["mdb-export", mdb_path, table],
        capture_output=True, text=True
    )
    return pd.read_csv(io.StringIO(result.stdout))

df = load_sacs("sacs2324/sacs2324.mdb")
```

### Filter to a specific district

```python
# Redwood City Elementary: County=41, District=69005
rce = df[(df["Ccode"] == "41") & (df["Dcode"] == "69005")]

# General Fund expenditures only (Fund 01, Object 1000-7999)
expenditures = rce[
    (rce["Fund"] == "01") &
    (rce["Object"].str[:1].isin(["1","2","3","4","5","6","7"]))
]
```

### Calculate pension burden

```python
# Object 3101-3102 = STRS contributions
# Object 3201-3202 = PERS contributions
pension = expenditures[
    expenditures["Object"].str[:3].isin(["310", "320"])
]["Value"].sum()

total_expenditures = expenditures["Value"].sum()
pension_pct = round(pension / total_expenditures * 100, 1)
print(f"Pension as % of spending: {pension_pct}%")
```

## Gotchas

- **File format is .exe wrapping an Access .mdb**: On Mac/Linux, treat the .exe as a ZIP and use `mdbtools` to extract CSV data. Do not try to run the .exe.
- **CDS codes must be zero-padded**: County is 2 digits, district is 5 digits, school is 7 digits. Always use string comparison, not numeric.
- **Fund 01 is the main operating fund**: For most district comparisons, filter to Fund 01 (General Fund). Charter schools may use Fund 09 or 62.
- **Object codes 1000-7999 = expenditures, 8000-8999 = revenues**: Do not mix them when calculating totals.
- **Negative values exist**: Adjustments, reversals, and transfers can produce negative line items.
- **Period "A" = Unaudited Actual**: This is the year-end actual data. Other periods (B, I1, I2) are budget and interim reports.
- **Not all charter schools file via SACS**: Some use the "Alternative Form" (separate download). About 700 charters are in SACS; others are in the alt form file.
- **Per-pupil calculations need ADA, not enrollment**: Use K12ADA (Average Daily Attendance) from the same dataset for per-pupil calculations. ADA is lower than enrollment.
- **Pension object codes**: CalSTRS is roughly object 3101-3102, CalPERS is 3201-3202. Employee health/welfare benefits are 3401-3602. Check the CSAM for exact mappings.
- **The data reflects what LEAs reported**: It may differ from board-adopted budgets or audited financials.
- **Pre-2004 data uses J-200 format**: A different structure. An archive file converts it to comparable format but requires separate handling.
