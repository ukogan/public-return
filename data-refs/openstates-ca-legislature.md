# Open States API v3: CA State Legislature

## What this is

Open States tracks bills, votes, and legislators for all 50 US state legislatures. The API v3 provides structured access to California's legislative data including bill text, roll call votes with individual legislator positions, committee assignments, and legislator contact info. This is the best programmatic source for answering "how did my state legislator vote?" and "what bills are moving on topic X?"

Data is scraped from the official CA Legislature website (leginfo.legislature.ca.gov) and normalized.

## Base URL

```
https://v3.openstates.org/
```

Interactive docs: `https://v3.openstates.org/docs/`

## Authentication

API key required. Get one free at:
```
https://open.pluralpolicy.com/
```

Pass via header or query parameter:
```
X-API-KEY: {your_key}
# or
?apikey={your_key}
```

## Rate limits

| Tier | Per Minute | Per Day |
|------|-----------|---------|
| Default (free) | 10 | 500 |
| Bronze | 40 | 5,000 |
| Silver | 80 | 50,000 |
| Unlimited | 240 | 1,000,000,000 |

For bulk analysis, use CSV/JSON/PostgreSQL dumps instead.

## Field Inventory

### Bill object

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `id` | string | `"ocd-bill/..."` | 100% |
| `identifier` | string | `"AB 1234"` | 100% |
| `title` | string | `"An act relating to housing"` | 100% |
| `session` | string | `"2023-2024"` | 100% |
| `classification` | array | `["bill"]` | 100% |
| `subject` | array | `["Housing"]` | ~40% (inconsistent tagging) |
| `first_action_date` | date | `"2023-02-15"` | ~99% |
| `latest_action_date` | date | `"2024-08-30"` | ~99% |
| `latest_action_description` | string | `"Chaptered by SOS"` | ~99% |
| `openstates_url` | string | URL | 100% |

### VoteEvent object (via `include=votes`)

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `motion_text` | string | `"Do pass as amended"` | 100% |
| `start_date` | date | `"2024-06-15"` | 100% |
| `result` | string | `"pass"` or `"fail"` | 100% |
| `counts` | array | `[{"option":"yes","value":52}]` | 100% |
| `votes` | array | `[{"voter_name":"Smith","option":"yes"}]` | 100% |

### Person object

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `name` | string | `"Josh Becker"` | 100% |
| `party` | string | `"Democratic"` | 100% |
| `current_role.title` | string | `"Senator"` | 100% |
| `current_role.district` | string | `"13"` | 100% |

## Time Coverage

- **Sessions available**: All CA sessions from ~2009 to current (2025-2026)
- **Vote detail**: Available for most floor votes; committee votes less complete
- **Publication lag**: Hours to days after official action (scraped from leginfo)
- **Refresh schedule**: Continuous scraping during session; less frequent during recess

## Entity Coverage

- **Legislators**: All 120 CA legislators (40 Senate + 80 Assembly)
- **Bills**: All bills, resolutions, and constitutional amendments
- **Committees**: Standing and select committees
- **What's missing**: Some committee votes, informal caucus actions, closed-session items
- **Historical**: Former legislators and past sessions accessible

## Data Quality

- **Scraped, not official**: Open States scrapes leginfo.legislature.ca.gov. Occasional scraping failures create gaps.
- **Vote accuracy**: Floor votes are highly accurate. Committee votes less so.
- **Subject tags**: Inconsistent -- not all bills tagged. Full-text search is more reliable.
- **Timing**: Not real-time; lag of hours to days for new actions.
- **Name consistency**: Legislator names are consistent within Open States but may differ from CAL-ACCESS name formatting.

## Format Changes Over Time

- API v3 is the current version (v2 deprecated)
- Session format changed from `20232024` to `2023-2024` in v3
- Bulk data format (CSV/JSON) has been stable

## What the Data CANNOT Tell You

- Why a legislator voted a certain way
- Behind-the-scenes negotiations or amendments that were considered but not introduced
- Effectiveness of legislation after passage
- Constituent opinions or lobbying pressure
- Informal agreements between legislators
- Executive branch implementation of passed legislation

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| CAL-ACCESS campaign finance | Legislator name -> filer name | Fuzzy name matching; different name formats |
| Census demographics | District number -> Census district geography | For analyzing district characteristics |
| CDE test scores | Via district geography | For education legislation impact |
| SCO ByTheNumbers | No direct join | Can analyze bills affecting specific jurisdictions |
| DOF population | Via district geography | For per-constituent analysis |

## Refresh Schedule

- During session: Scraped daily or more frequently
- During recess: Less frequent
- Bulk data: Monthly PostgreSQL dumps at `https://data.openstates.org/`
- Check: use the API with `updated_since` parameter to find recent changes

## Endpoints

### Bills
```
GET /bills?jurisdiction=California&session=2025-2026&q=housing
```

### People (Legislators)
```
GET /people?jurisdiction=California&org_classification=legislature
```

### Geo lookup
```
GET /people.geo?lat=37.485&lng=-122.236
```

### Committees
```
GET /committees?jurisdiction=California
```

## Bulk data

```
https://open.pluralpolicy.com/data/
https://data.openstates.org/{YYYY-MM}-public.pgdump
```

## How to use

```python
import httpx

API_KEY = "your_key_here"
BASE = "https://v3.openstates.org"

async def search_bills(query: str, session: str = "2025-2026"):
    async with httpx.AsyncClient() as client:
        resp = await client.get(
            f"{BASE}/bills",
            params={
                "jurisdiction": "California",
                "session": session,
                "q": query,
                "include": ["sponsorships", "actions"],
                "per_page": 20,
                "sort": "latest_action_desc",
            },
            headers={"X-API-KEY": API_KEY},
        )
        return resp.json()

async def find_legislators(lat: float, lng: float):
    async with httpx.AsyncClient() as client:
        resp = await client.get(
            f"{BASE}/people.geo",
            params={"lat": lat, "lng": lng},
            headers={"X-API-KEY": API_KEY},
        )
        return resp.json()
```

## Gotchas

- **Session format is `YYYY-YYYY`**: Use `2023-2024`, not `20232024`.
- **Bill identifiers include spaces**: Use `AB 1234`, not `AB1234`.
- **`include` must be specified**: Votes and sponsorships not returned by default.
- **Rate limit is tight on free tier**: 10 req/min, 500/day. Cache aggressively.
- **Not real-time**: Hours to days lag.
- **Vote `option` values**: `yes`, `no`, `not voting`, `absent`, `abstain`, `excused`.
- **Pagination**: Default 10 results per page. Always paginate.
- **Subject tags are inconsistent**: Full-text search is more reliable.
