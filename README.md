# GeoNames Cities 500+: 236,971 places worldwide

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/geonames-cities-500) ![Licence](https://img.shields.io/badge/licence-CC_BY_4.0-blue) ![Records](https://img.shields.io/badge/records-236%2C971-green)

Search 236,971 cities and settlements (population above 500 or admin seats) from GeoNames: coordinates, country, admin region, population, elevation, timezone. Data from GeoNames (CC BY 4.0). Embedded data, no scraping, pay per record.

## What you get
- **236,971 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [GeoNames Cities 500+: 236,971 places worldwide on Apify](https://apify.com/phonic_lily/geonames-cities-500).

## One record
```json
{
  "geonameid": 3039604,
  "name": "Pas de la Casa",
  "ascii_name": "Pas de la Casa",
  "lat": 42.54277,
  "lon": 1.73361,
  "feature_code": "PPL",
  "country_code": "AD",
  "country_name": "Andorra",
  "admin1_code": "03",
  "admin1_name": "Encamp",
  "admin2_code": null,
  "population": 2996
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/geonames-cities-500').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~geonames-cities-500/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `geonameid` | GeoNames identifier. |
| `name` | Place name (UTF-8). |
| `ascii_name` | Plain ASCII name. |
| `lat` | Latitude, decimal degrees WGS84. |
| `lon` | Longitude, decimal degrees WGS84. |
| `feature_code` | GeoNames feature code (PPL, PPLA...). |
| `country_code` | ISO 3166-1 alpha-2 country code. |
| `country_name` | Country name. |
| `admin1_code` | First-level admin division code. |
| `admin1_name` | First-level admin division name, null if unknown. |
| `admin2_code` | Second-level admin division code. |
| `population` | Population, null if unknown. |
| `elevation_m` | Elevation in metres, null if not given. |
| `dem_m` | Digital elevation model value in metres. |
| `timezone` | IANA timezone id. |
| `modification_date` | Last modification date in GeoNames (YYYY-MM-DD). |

## Data, licence and attribution
GeoNames gazetteer extract cities500.zip (https://download.geonames.org/export/dump/cities500.zip), downloaded 2026-11; licence stated in https://download.geonames.org/export/dump/readme.txt : Creative Commons Attribution 4.0, data provided 'as is' without warranty of accuracy, timeliness or completeness. Attribution to GeoNames is required. Country names come from GeoNames countryInfo.txt, admin region names from admin1CodesASCII.txt. In the source, population 0 and empty elevation mean unknown: both are returned as null, never 0. Alternate names are not included.

**Licence:** CC BY 4.0 (GeoNames, https://www.geonames.org)

**Attribution:** Source: GeoNames, https://www.geonames.org, licensed under Creative Commons Attribution 4.0 (https://creativecommons.org/licenses/by/4.0/). Credit 'GeoNames' when you reuse this data.

Snapshot date: 2026-11. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/geonames-cities-500.html](https://adminglobalcostdata.github.io/datasets/geonames-cities-500.html).

Same theme:
- [Natural Earth Populated Places: 7,342 cities worldwide](https://github.com/adminglobalcostdata/natural-earth-populated-places)
- [ROR Research Organizations: 146,716 institutions](https://github.com/adminglobalcostdata/ror-research-organizations)
- [OpenAlex Institutions: 143,455 universities and labs](https://github.com/adminglobalcostdata/openalex-institutions)
