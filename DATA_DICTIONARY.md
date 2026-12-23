# Data dictionary

All the files are CSV with commas, in UTF-8, with the names of the columns in the first row. An empty cell means that there is no value. The decimal separator is a point.

"Values" gives the range or the possible values, with the number of rows in brackets. "Filled" is the share of rows that have a value.

## data/groundwater_ph_africa.csv

One row per measurement. 7,061 rows.

| Column | Unit | Meaning | Values | Filled |
|---|---|---|---|---|
| `record_id` |  | Identifier of the row. Rows that were in version 1.0 keep the same one. | `GPA000001` and following | 100% |
| `country_iso3` |  | Country, ISO 3166-1 alpha-3 code. | 20 codes | 100% |
| `district` |  | District that contains the point: second-level division, or first-level where there is no second. Assigned from the coordinates. | text | 100% |
| `district_id` |  | Identifier of the district in the boundary file. The same as in `districts.csv`. | text | 100% |
| `latitude` | decimal degrees | Latitude, WGS 84. South is negative. | -20.8283 to 35.586 | 100% |
| `longitude` | decimal degrees | Longitude, WGS 84. West is negative. | -16.926 to 40.2282 | 100% |
| `location_method` |  | How the position was obtained. "Corrected" means that the source had a clear mistake; `notes` says what was changed. | `published coordinates` (7,038), `published coordinates, corrected` (23) | 100% |
| `location_error_km` | km | Our estimate of the position error. 0.1 is the default for coordinates published with enough decimals. It is larger when the source rounds the coordinates, inferred them from a map or gives reasons for doubt. | 0.1 to 43 | 100% |
| `site_id` |  | Identifier of the water point. Rows with the same coordinates, to four decimals, share it. | country code and eight characters | 100% |
| `site_name` |  | Name of the place or water point, as in the source. Names of private owners were removed. | text; may be empty | 80% |
| `sample_id` |  | Code of the sample or water point in the source. | text; may be empty | 84% |
| `sample_date` |  | Date of sampling. Only the year when the day and month cannot be told apart. Two dates with a slash mean a period. | ISO 8601: `2016`, `2016-06`, `2016-06-15`, `2016-07-01/2017-11-01`; empty if not stated | 81% |
| `water_point_type` |  | Type of water point. | `borehole` (2,899), `dug well` (1,586), `spring` (900), `borehole with handpump` (764), `unknown` (758), `well (type not stated)` (80), `monitoring well` (55), `thermal spring` (19) | 100% |
| `depth_m` | m | Depth of the well or borehole. | 0.25 to 1545 | 32% |
| `ph` | pH units | pH of the water. When `n_readings` is above 1, the median. | 3 to 11.8 | 100% |
| `ph_measured_in` |  | Where the pH was measured. | `field` (3,485), `not stated` (2,011), `lab` (1,565) | 100% |
| `n_readings` | count | Readings behind the row. Above 1 when the source had more than four readings at that point. | 1 to 14 | 100% |
| `ph_min` | pH units | Lowest reading. Equal to `ph` when there is one. | 3 to 11.8 | 100% |
| `ph_max` | pH units | Highest reading. Equal to `ph` when there is one. | 3 to 11.8 | 100% |
| `ph_flag` |  | Mark for pH below 4 or above 10. The value was compared with the source, but it may be wrong there. | `extreme value, check source` (21) | 0% |
| `ec_us_cm` | µS/cm | Electrical conductivity. The reference temperature is the one of each source, usually 25 °C. | 10 to 25300 | 94% |
| `iron_mg_l` | mg/L | Iron. Most sources give total iron. 0 means that the source wrote 0. | 0 to 58.5 | 30% |
| `chloride_mg_l` | mg/L | Chloride. | 0 to 8210 | 67% |
| `sulfate_mg_l` | mg/L | Sulphate. | 0 to 6590 | 65% |
| `source_id` |  | Source of the row. See `sources.csv` and `SOURCES.md`. | 37 codes | 100% |
| `source_locator` |  | Exact place in the source: file, sheet, row or page. | text | 100% |
| `source_doi_or_link` |  | DOI or link of the source. | link | 100% |
| `source_licence` |  | Licence of the row. See `LICENSE.md`. | `Other (Open), UNESCO IHP-WINS` (2,682), `CC-BY-4.0` (1,954), `OGL-UK-3.0` (1,070), `IAEA Terms of Use (reuse allowed with acknowledgement of IAEA)` (947), `CC-BY-3.0` (227), `CC-BY-SA-4.0` (181) | 100% |
| `notes` |  | Remarks: corrections made here, warnings of the source, aquifer, original study. | text; may be empty | 20% |

Rules used to clean the values:

- Rows with a pH below 2.5 or above 12.5 were left out. So were rows with a position more than 5 km outside the stated country, and surface water.
- Values below the detection limit, given as negative or as "<", are empty.
- When chloride or sulphate were impossible for the stated conductivity, the three are empty and `notes` says so.
- The same measurement in two sources appears once.

## data/districts.csv

One row per district, with or without data. 5,139 rows.

| Column | Unit | Meaning | Values | Filled |
|---|---|---|---|---|
| `country_iso3` |  | Country, ISO 3166-1 alpha-3 code. | 53 codes | 100% |
| `district` |  | Name of the district. | text | 100% |
| `district_id` |  | Identifier in the boundary file. | text | 100% |
| `area_km2` | km² | Area, computed from the simplified boundary. | 0 to 578519 | 100% |
| `measurements` | count | Rows of the dataset inside the district. | 0 to 730 | 100% |
| `sites` | count | Different water points. | 0 to 702 | 100% |
| `sources` | count | Different sources. | 0 to 5 | 100% |
| `ph_median` | pH units | Median pH. | 4.3 to 9.5 | 6% |
| `ph_min` | pH units | Lowest pH. | 3 to 9.19 | 6% |
| `ph_max` | pH units | Highest pH. | 4.6 to 11.8 | 6% |
| `pct_below_6_5` | % | Share of the measurements below pH 6.5. | 0 to 100 | 6% |
| `reading` |  | Summary in words. | `no data` (4,854), `too few (<5)` (113), `rarely acid (<10%)` (61), `some acid (10-50%)` (58), `mostly acid (>=50% below 6.5)` (53) | 100% |
| `boundary_source` |  | Where the boundary of the district comes from. | `geoBoundaries gbOpen` (5,076), `Natural Earth` (63) | 100% |
| `boundary_licence` |  | Licence of that boundary. | 7 values, by country | 100% |

## data/countries.csv

One row per country. 53 rows.

| Column | Unit | Meaning | Values | Filled |
|---|---|---|---|---|
| `country_iso3` |  | Country, ISO 3166-1 alpha-3 code. | 53 codes | 100% |
| `country` |  | Name of the country. | text | 100% |
| `measurements` | count | Rows of the dataset. | 0 to 2449 | 100% |
| `sites` | count | Different water points. | 0 to 2344 | 100% |
| `sources` | count | Different sources. | 0 to 7 | 100% |
| `ph_median` | pH units | Median pH. | 6.25 to 8.4 | 38% |
| `pct_below_6_5` | % | Share of the measurements below pH 6.5. | 0 to 65 | 38% |
| `districts` | count | Districts of the country. | 7 to 774 | 100% |
| `districts_with_data` | count | Districts with at least one measurement. | 0 to 48 | 100% |
| `districts_with_5_or_more` | count | Districts with five or more. | 0 to 24 | 100% |
| `pct_area_with_data` | % | Share of the area in districts with data. | 0 to 58.1 | 100% |

## data/rwsn_corrosion_zones.csv

Areas with corroded handpumps named in Danert (2022), compared with this dataset. 63 rows. The areas are only approximate: whole regions or districts.

| Column | Unit | Meaning | Values | Filled |
|---|---|---|---|---|
| `country_iso3` |  | Country, ISO 3166-1 alpha-3 code. | 23 codes | 100% |
| `zone` |  | Area that the 2022 report names as having corroded handpumps. | 63 areas | 100% |
| `cause_given` |  | Cause, when the report gives one. | `partly saline` (11), `saline` (1), `aggressive groundwater` (1), `iron in groundwater` (1), `iron` (1); empty if none | 24% |
| `latitude` | decimal degrees | Centre of the area. | -21.405 to 19.026 | 100% |
| `longitude` | decimal degrees | Centre of the area. | -16.401 to 39.063 | 100% |
| `measurements` | count | Rows of this dataset inside the area. | 0 to 326 | 100% |
| `ph_median` | pH units | Median pH of those rows. | 5.84 to 8.31 | 38% |
| `pct_below_6_5` | % | Share of those rows below pH 6.5. | 0 to 60 | 38% |
| `pct_below_6_5_rest_of_country` | % | The same share in the rest of the country. | 0 to 59 | 78% |
| `verdict` |  | Acid: half or more of the rows below pH 6.5. Partly acid: 10 to 50%. Not acid: less than 10%. Too few data: fewer than five rows. | `no data` (39), `partly acid` (12), `acid` (6), `not acid` (4), `too few data` (2) | 100% |

## data/sources.csv

One row per source. 37 rows.

| Column | Unit | Meaning | Values | Filled |
|---|---|---|---|---|
| `source_id` |  | Code of the source. | 37 codes | 100% |
| `authors` |  | Authors or responsible body. | text | 100% |
| `year` |  | Year of publication. | 2008 to 2026 | 100% |
| `title` |  | Title. | text | 100% |
| `publisher` |  | Publisher or repository. | text | 100% |
| `doi_or_link` |  | DOI or link. | link | 100% |
| `licence` |  | Licence. | the same values as `source_licence` | 100% |
| `rows` | count | Rows that it gives to the dataset. | 20 to 931 | 100% |
| `water_points` | count | Different water points. | 16 to 911 | 100% |
| `countries` |  | Countries, ISO codes separated by a space. | text | 100% |
