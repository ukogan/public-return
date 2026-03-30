# CAL-ACCESS: California Campaign Finance Data

## What this is

CAL-ACCESS is the California Secretary of State's database tracking money in state politics -- campaign contributions, expenditures, and lobbying activity. It contains every dollar donated to or spent by California state candidates, ballot measure committees, and political parties. The raw database has 76 tables and is notoriously messy. Two access paths: cleaned CSVs from the California Civic Data Coalition (recommended) and raw bulk downloads from the Secretary of State.

## Data sources

### 1. Processed CSVs via Big Local News (recommended)

```
https://biglocalnews.org
```

Register (free), search for "California campaign finance data." Files update daily.

Documentation: `https://calaccess.californiacivicdata.org/documentation/processed-files/`

### 2. Raw bulk download from Secretary of State

```
https://campaignfinance.cdn.sos.ca.gov/dbwebexport.zip
```

Updated daily. ~1 GB compressed, 76 tab-delimited tables.

### 3. Interactive search

```
https://powersearch.sos.ca.gov/
```

## Authentication

None. All data is public.

## Field Inventory

### Form460ScheduleAItem (monetary contributions -- core table)

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `id` | int | `12345678` | 100% |
| `filing` | FK | `9876543` | 100% |
| `date_received` | date | `"2024-03-15"` | ~95% |
| `amount` | decimal | `5000.00` | 100% |
| `cumulative_election_amount` | decimal | `15000.00` | ~80% |
| `contributor_code` | string | `"IND"` | ~95% |
| `contributor_lastname` | string | `"Smith"` | ~98% |
| `contributor_firstname` | string | `"John"` | ~90% (blank for orgs) |
| `contributor_city` | string | `"Redwood City"` | ~90% |
| `contributor_state` | string | `"CA"` | ~95% |
| `contributor_zip` | string | `"94062"` | ~90% |
| `contributor_employer` | string | `"Meta Platforms"` | ~70% (IND only) |
| `contributor_occupation` | string | `"Software Engineer"` | ~65% (IND only) |
| `contributor_committee_id` | string | `"1234567"` | ~80% (COM only) |
| `transaction_id` | string | `"PDG24-001"` | ~98% |
| `transaction_type` | string | `""` or `"R"` | ~90% |

Contributor codes: `IND` (individual), `COM` (committee), `OTH` (other), `PTY` (party), `SCC` (small contributor committee), `OFF` (officeholder), `RCP` (recipient committee)

### Form460ScheduleEItem (expenditures)

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `amount` | decimal | `2500.00` | 100% |
| `payee_lastname` | string | `"Campaign Solutions LLC"` | ~95% |
| `expense_description` | string | `"Printing"` | ~85% |

## Time Coverage

- **Data goes back to**: ~1998 (older records less complete)
- **Last year**: Current (daily updates)
- **Publication lag**: Filings appear within hours to days of submission
- **Filing schedule**: Semi-annual (Jan 31, Jul 31) + pre-election (within 60 days of election) + late contribution reports (Form 497, within 24 hours near election)
- **Refresh**: Daily for both processed CSVs and raw bulk

## Entity Coverage

- **Candidates**: All CA state candidates (Governor, Legislature, constitutional officers, Board of Equalization)
- **Committees**: ~30,000+ active and historical committees
- **Ballot measures**: State ballot measures and their support/oppose committees
- **NOT included**: Local candidates (city council, school board) unless they also have state committee
- **NOT included**: Federal candidates (covered by FEC, not CAL-ACCESS)

## Data Quality

- **Self-reported by filers**: Campaign treasurers prepare reports. Not independently audited by SOS (FPPC enforces).
- **Name inconsistency**: "John Smith", "SMITH, JOHN", "Smith, John Q." may all be the same person. No unique donor ID.
- **Duplicate filings**: Amended returns create duplicate records. Use latest filing version or processed `*Version` tables.
- **Negative amounts**: Returned contributions appear as negative amounts.
- **Employer/occupation**: Only required for individual contributions >$100. Often incomplete or vague.
- **Industry coding**: No standard industry classification. Must infer from employer name or occupation.

## Format Changes Over Time

- Processed CSVs have been stable since 2018
- Raw data format (76 tables) has been stable; column names unchanged
- New forms added occasionally (e.g., 24-hour contribution reporting rules tightened)
- Pre-2000 data is sparse

## What the Data CANNOT Tell You

- Why someone donated (ideological, transactional, social)
- Dark money (independent expenditures through nonprofit intermediaries not fully disclosed)
- Local campaign finance (city council, school board races use separate FPPC filing, not in CAL-ACCESS)
- Whether donations influenced votes (correlation vs causation)
- The full picture of political spending (lobbying expenditures are separate; non-campaign organizing not tracked)
- Federal campaign contributions (FEC data, not CAL-ACCESS)

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| Open States (legislators) | `filer_id` or name matching | Different name formats; fuzzy match needed |
| Census demographics | `contributor_zip` -> Census ZCTA | For donor geography analysis |
| SCO ByTheNumbers | Manual; filer name -> entity | For "do donors benefit from contracts?" |
| Transparent CA | Manual; legislator name | For compensation vs. fundraising analysis |

## Refresh Schedule

- Both raw and processed data update daily
- Check processed: visit Big Local News project page
- Check raw: `dbwebexport.zip` has file date in header

## How to use

```python
import pandas as pd

# After downloading from Big Local News:
contributions = pd.read_csv("Form460ScheduleAItem.csv")
filings = pd.read_csv("Form460Filing.csv")

merged = contributions.merge(
    filings[["id", "filer_id", "filer_lastname", "filer_firstname", "election_date"]],
    left_on="filing",
    right_on="id",
    suffixes=("", "_filing"),
)

def top_donors(df, filer_id, n=20):
    filer_contribs = df[df["filer_id"] == filer_id]
    return (
        filer_contribs
        .groupby(["contributor_lastname", "contributor_firstname"])
        .agg(total=("amount", "sum"), count=("amount", "count"))
        .sort_values("total", ascending=False)
        .head(n)
    )
```

## Gotchas

- **Use processed CSVs, not raw**: Raw has 76 tables with cryptic column names.
- **Big Local News requires free registration**
- **`filer_id` is the key**: Links contributions to candidates/committees. Same person may have multiple filer IDs.
- **Contribution limits exist but appear in data**: Over-limit contributions present; may be returned later.
- **Duplicate filings**: Use latest version to avoid double-counting.
- **`amount` can be negative**: Returned contributions.
- **Name matching is messy**: Use employer + ZIP + name fuzzy matching for deduplication.
- **Late contributions (Form 497) and independent expenditures (Form 496)**: Separate tables. Need all three for complete picture near elections.
- **Ballot measure committees**: Map via `BallotMeasureFlat` table.
