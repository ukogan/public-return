# BOE/CDTFA: Tax Rate Area (TRA) Lookup

## What this is

A Tax Rate Area (TRA) is a geographic zone within a California county that defines the unique combination of taxing jurisdictions (city, school districts, special districts, redevelopment areas) that levy property taxes on parcels in that area. Every property in California belongs to exactly one TRA, identified by a 6-digit code. The TRA is the key that connects an address to all the government entities funded by its property taxes.

TRA boundaries and assignments are maintained by the Board of Equalization (BOE) Tax Area Services Section (TASS), now administratively housed under the California Department of Tax and Fee Administration (CDTFA). Data is published annually for each assessment roll year.

## Data sources

### 1. Interactive TRA Maps (per county)

```
https://boe.ca.gov/maps/{CountyName}Co.htm
```

Examples:
- `https://boe.ca.gov/maps/SanMateoCo.htm`
- `https://boe.ca.gov/maps/SantaClaraCo.htm`

### 2. GIS Data (ArcGIS Hub)

```
https://cdtfa.hub.arcgis.com/
```

Example dataset for San Mateo 2025:
```
https://cdtfa.hub.arcgis.com/maps/CDTFA::san-mateo-2025-roll-year/about
```

Available in: Shapefile (ZIP), GeoJSON, KML, File Geodatabase, CSV, Excel, GeoPackage.

### 3. CDTFA Tax Rate API (sales tax, not property tax)

By address:
```
GET https://services.maps.cdtfa.ca.gov/api/taxrate/GetRateByAddress?address={street}&city={city}&zip={zip}
```

By coordinates:
```
GET https://services.maps.cdtfa.ca.gov/api/taxrate/GetRateByLngLat?latitude={lat}&longitude={lng}
```

**Note**: This API returns *sales tax* rates and TAC codes, not property tax TRAs.

### 4. Annual TRA datasets (via email)

Full annual TRA datasets from TASS:
- Email: TASS@boe.ca.gov
- Phone: 916-274-3250
- Published May 1 each year (preliminary March 15)

## Authentication

- BOE map pages: None
- ArcGIS Hub downloads: None
- CDTFA Tax Rate API: None
- Annual TASS datasets: Email request required

## Field Inventory

### TRA-to-District table

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `TRA` | string(6) | `"009001"` | 100% |
| `DistrictCode` | string | `"RWC"` | 100% |
| `DistrictName` | string | `"Redwood City"` | 100% |
| `DistrictType` | string | `"City"` | ~95% |
| `TaxRate` | decimal | `0.1080` | ~90% (some tables omit rates) |

### ArcGIS Feature attributes (vary by county/year)

| Field | Type | Example Value | Completeness |
|-------|------|---------------|-------------|
| `TRA_NUM` or `TRA` | string | `"009001"` | 100% |
| `COUNTY` | string | `"San Mateo"` | 100% |
| `geometry` | polygon | GeoJSON polygon | 100% |

## Time Coverage

- **First year available online**: Varies by county; most have 2015+ on ArcGIS Hub
- **Last year**: 2025 roll year (for most counties)
- **Publication lag**: New roll year maps posted June-August; some counties lag
- **Refresh schedule**: Annual, tied to the assessment roll year (lien date January 1)

## Entity Coverage

- **Counties**: All 58 California counties have TRA maps
- **TRAs per county**: Ranges from ~50 (small rural) to 5,000+ (LA County)
- **San Mateo County**: ~200 TRAs
- **Who doesn't have good online data**: Some rural counties have limited ArcGIS coverage; may need to request from TASS

## Data Quality

- **Official source**: TRA boundaries are the authoritative definition of taxing jurisdiction overlaps
- **Updated annually**: Annexations, new districts, and boundary changes create new TRAs each year
- **ArcGIS accuracy**: Boundary precision varies; some older TRA polygons may not align perfectly with parcel boundaries
- **TRA-to-District tables**: When available, these are definitive. Not all counties make them downloadable.

## Format Changes Over Time

- Pre-2015: TRA data was primarily paper/PDF based
- 2015+: ArcGIS Hub became the primary digital distribution channel
- Feature service names and URLs change between roll years (not stable URLs)

## What the Data CANNOT Tell You

- The actual dollar amount of property tax paid by a specific parcel (need assessor data for assessed value)
- Historical tax rates for a specific TRA over time (must download each year's TRA table separately)
- Why a TRA boundary is where it is (result of decades of annexations and district formations)
- Voter-approved bonds and parcel taxes (these are ON TOP of the 1% base levy and not part of the TRA allocation)
- Mello-Roos CFD assessments (separate from TRA)

## Join Keys

| To join with... | Key fields | Notes |
|----------------|-----------|-------|
| SCO ByTheNumbers | `DistrictName` -> `entity_name` | Name matching required; TRA uses short names |
| CDE SACS | `DistrictName` -> district name | School district names in TRA may be abbreviated |
| CalPERS pension | `DistrictName` -> agency name | For cities in the TRA |
| County assessor | `TRA` -> assessor parcel records | Assessor data links parcels to TRAs |
| Census geography | Point-in-polygon or geocoding | No direct code-based join |

## Refresh Schedule

- New roll year data typically posted June-August
- Check: visit `https://cdtfa.hub.arcgis.com/` and search for the county name + year
- TASS distributes full datasets via BOX folder (email request)

## How TRAs work

1. Every parcel in California belongs to one TRA
2. The TRA code (6 digits, zero-padded) identifies the unique combination of taxing entities
3. A TRA-to-District table maps each TRA to its constituent taxing jurisdictions
4. When jurisdictions change boundaries (annexation, formation, dissolution), TRAs are updated

## How to use

### Look up a TRA for an address (manual)

1. Go to `https://boe.ca.gov/maps/SanMateoCo.htm`
2. Enter the address in the search bar
3. The map zooms to the location and displays the TRA number
4. Click the TRA polygon for details

### Look up a TRA programmatically

```python
import httpx

async def get_sales_tax_info(address: str, city: str, zip_code: str):
    """Use CDTFA API to get tax area code for an address.
    Note: Returns sales tax TAC, not property tax TRA."""
    url = "https://services.maps.cdtfa.ca.gov/api/taxrate/GetRateByAddress"
    params = {
        "address": address.replace(" ", "+"),
        "city": city.replace(" ", "+"),
        "zip": zip_code,
    }
    async with httpx.AsyncClient() as client:
        resp = await client.get(url, params=params)
        return resp.json()
```

### Download and query TRA shapefiles

```python
import geopandas as gpd
from shapely.geometry import Point

# Query features via ArcGIS REST API
url = (
    "https://services3.arcgis.com/uknczv4rpevve42E/arcgis/rest/services/"
    "San_Mateo_2025_Roll_Year/FeatureServer/0/query"
)
params = {
    "where": "1=1",
    "outFields": "*",
    "f": "geojson",
    "resultRecordCount": 100,
}

gdf = gpd.read_file(f"{url}?where=1%3D1&outFields=*&f=geojson&resultRecordCount=100")

def find_tra(gdf, lat: float, lon: float) -> str:
    point = Point(lon, lat)
    match = gdf[gdf.geometry.contains(point)]
    if len(match) == 0:
        return None
    return match.iloc[0]["TRA"]
```

## Gotchas

- **TRA != TAC**: Property tax TRA (6 digits, from BOE) is different from sales tax TAC (from CDTFA).
- **TRA codes are county-specific**: TRA `009001` in San Mateo is different from `009001` in Santa Clara.
- **TRA codes must be 6 digits, zero-padded**: Enter `009001`, not `9001`.
- **TRAs change annually**: Annexations and new districts create/modify TRAs.
- **ArcGIS Hub URLs are not stable**: Dataset URLs change between roll years.
- **Feature service names vary**: ArcGIS REST service names vary by county and year.
- **Shapefiles can be large**: LA County has thousands of TRAs.
- **CDTFA Tax Rate API is sales tax only**: Does not return property tax TRA numbers.
- **Not all counties have maps posted at the same time**: Some counties lag.
- **TRA-to-District tables may not be downloadable**: May need to request from TASS@boe.ca.gov.
