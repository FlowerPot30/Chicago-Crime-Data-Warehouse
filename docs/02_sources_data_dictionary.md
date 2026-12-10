# 💽 Source Data Dictionary

## 🚔 1. Crimes - 2001 to Present

### 🗂️ Source Overview

|Item|Detail|
|---|---|
|Dataset name|Crimes - 2001 to Present|
|Dataset ID|ijzp-q8t2|
|Source|[`Crimes - 2001 to Present, Chicago Data Portal (Socrata Open Data / SODA API)`](https://dev.socrata.com/foundry/data.cityofchicago.org/ijzp-q8t2)|
|Endpoint|`https://data.cityofchicago.org/resource/ijzp-q8t2.json`|
|Update frequency|Daily (excludes the most recent 7 days, which are still under investigation)|
|Authentication|Not required, but App Token is recommended to avoid rate limiting|
|Request limit|50,000 rows/request (pagination via $limit / $offset is required) **wtf is this**|
|Approx. row count|~7.5–8 million rows (cumulative since 2001)|
|Column Count|22 columns|

### 📋 Full Field List 

|#|Field Name (API)|Socrata Type|Description|Nullable|Notes/Common Issues|
|---|---|---|---|---|---|
| 1 | `id` | Number | Unique record ID for each offense as recorded by the CPD | No | **Primary key for Silver/Gold layers** — 1 row per offense; a single offense may have multiple versions in the Bronze layer (select the latest version based on `updated_on`) |
| 2 | `case_number` | Text | Case number assigned by the Chicago Police Department (CPD) | No | **Not unique** — A single case may contain multiple offenses (multiple `id` values). Used as a degenerate dimension in `fact_crime` and as a natural key for `dim_arrest_status`. Do not use for deduplication. |
| 3 | `date` | Floating Timestamp | Date/time the incident occurred (approximate) | No | This is when the incident *happened*, not when the record was last touched — **do not use as watermark**, since old records that get corrected later would not be re-pulled |
| 4 | `block` | Text | Partial address (house number redacted for privacy) | No | Format example: `082XX S INGLESIDE AVE` |
| 5 | `iucr` | Text | Illinois Uniform Crime Reporting code | No | Join against an IUCR reference table to get standardized primary_type/description |
| 6 | `primary_type` | Text | High-level crime category | No | ~30+ distinct values (e.g. THEFT, BATTERY, NARCOTICS) — source for `dim_crime_type` |
| 7 | `description` | Text | Sub-category detail of the crime | No | A more granular breakdown of `primary_type` |
| 8 | `location_description` | Text | Type of location where the incident occurred, e.g. STREET, RESIDENCE, APARTMENT | Yes (some nulls) | Nulls occur when the location type wasn't clearly recorded |
| 9 | `arrest` | Boolean (Checkbox) | Whether an arrest was made | No | **Key field for SCD Type 2** — this value can change retroactively when a suspect is arrested later |
| 10 | `domestic` | Boolean (Checkbox) | Whether the incident was domestic-related | No | Used together with `arrest` in `dim_arrest_status` |
| 11 | `beat` | Text | Police patrol beat code (smallest police geography unit) | No | Part of `dim_location` |
| 12 | `district` | Text | Police district (larger than beat) | Yes (rare nulls) | |
| 13 | `ward` | Number | City council ward | Yes | Some older records may lack a value |
| 14 | `community_area` | Number | Community area code (77 community areas in Chicago) | Yes | Join against a community area reference table for full names if needed |
| 15 | `fbi_code` | Text | Crime classification per FBI (NIBRS) standard | No | Distinct from `iucr` — uses a different classification standard |
| 16 | `x_coordinate` | Number | X coordinate, Illinois State Plane East system | Yes | Frequently null together with `y_coordinate`, `latitude`, `longitude` |
| 17 | `y_coordinate` | Number | Y coordinate, Illinois State Plane East system | Yes | Same pattern as above |
| 18 | `year` | Number | Year the incident occurred (derived from `date`) | No | Already a derived field provided by the source |
| 19 | `updated_on` | Floating Timestamp | Date/time this record was last modified in the source system | No | **Used as the watermark column for incremental load**, and as the trigger for SCD Type 2 on `dim_arrest_status` |
| 20 | `latitude` | Number | Latitude (WGS84) | Yes | Null for some older or imprecisely located records |
| 21 | `longitude` | Number | Longitude (WGS84) | Yes | Same as latitude |
| 22 | `location` | Location | Object combining lat/long, GeoJSON-like format | Yes | Redundant with latitude/longitude — can be dropped in Silver to save storage |

---

## 🗺️ 2. Boundaries - Community Areas

### 🗂️ Source Overview 

|Item|Detail|
|---|---|
|Dataset name|Boundaries - Community Areas|
|Dataset ID|igwz-8jzy|
|Source|[`Boundaries - Community Areas, Chicago Data Portal (Socrata Open Data / SODA API)`](https://dev.socrata.com/foundry/data.cityofchicago.org/igwz-8jzy)|
|Endpoint|`https://data.cityofchicago.org/resource/igwz-8jzy.json`|
|Update frequency|Essentially static — community area boundaries are statistical dividing lines defined back in the 1920s; not updated daily|
|Approx. row count|~77 rows (1 row = 1 community area)|
|Column Count	approx.|6 columns|
|Load pattern|Full load|

### 📋 Full Field List 

|#|Field Name (API)|Socrata Type|Description|Nullable|Notes/Common Issues|
|---|---|---|---|---|---|
| 1 | `the_geom` | MultiPolygon (WGS84 lat/long) | Polygon boundary of the area | PySpark has no native geometry type — a real spatial join needs an extra library like Apache Sedona. This project keeps it as a raw GeoJSON string in `gold.ref_community_area_boundaries`, and the export notebook wraps it into a `.geojson` file for the Tableau Public map, so it is never parsed in Databricks. |
| 2 | `community` | Text | Community area name (uppercase, e.g. `LOWER WEST SIDE`) | Used as the map label |
| 3 | `area_numbe` (or `area_num_1`) | Number (or Text) | Community area number code | This is the join key against `community_area` in the crime table — but it's a Number on the crime side and Text here → needs a type cast before joining |
| 4 | `shape_area` | Number | Area (in sq ft, Illinois State Plane) | Different CRS from `the_geom` (`the_geom` is WGS84 lat/long, but `shape_area`/`shape_len` are computed from the projected coordinate system) — watch the units if you ever compute area yourself |
| 5 | `shape_len` | Number | Perimeter length | Same caveat as above |


> **`Boundaries - Community Areas` is used for**
>1. create `ref_community_area_boundaries` which is the table for joining with `dim_location` for getting `community_area_name` column
>2. create `community_areas.geojson` (by `scripts/export/tableau_export_csv`) which is the shape file for the Tableau Public filled map

## 🔢 3. IUCR Codes (reference data)

### 🗂️ Source Overview

|Item|Detail|
|---|---|
|Dataset name|Chicago Police Department - Illinois Uniform Crime Reporting (IUCR) Codes|
|Dataset ID|c7ck-438e|
|Source|[`Chicago Police Department - Illinois Uniform Crime Reporting (IUCR) Codes, Chicago Data Portal`](https://data.cityofchicago.org/d/c7ck-438e)|
|Endpoint|`https://data.cityofchicago.org/api/v3/views/c7ck-438e/query.json`|
|Update frequency|Essentially static (a list of codes that rarely changes)|
|Approx. row count|a little over 400 rows (1 row = 1 IUCR code)|
|Load pattern|Full load (`bronze.iucr_codes`, then `silver.ref_iucr`)|

### 📋 Field List

|#|Field|Type|Description|Notes|
|---|---|---|---|---|
| 1 | `iucr` | string | The 4-character IUCR code | Key; the code in the crime data must exist here |
| 2 | `primary_description` | string | The primary crime type of the code | Compared with `primary_type` of the crime: the pair (`iucr`, `primary_type`) must exist in this table |
| 3 | `secondary_description` | string | The sub-category of the code | |
| 4 | `index_code` | string | `I` for an Index offense, `N` for a Non-Index offense | |
| 5 | `active` | boolean | Whether the code is still in use | |

> **`IUCR Codes` is used for**
> 1. checking that every `iucr` of a crime exists
> 2. checking that `primary_type` belongs to its `iucr`. The check compares against this table, not against the other rows of the batch
