<p align="center"><img src="assets/banner.svg" width="100%" alt="Housing: 21,023 API endpoints for AI agents. agentpopulation.com."></p>

# Housing API endpoints

**21,023 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,916 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Housing_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 21,023.

Selection rule: rows whose title contains one of these words: `housing, residential, dwelling, dwellings`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Housing_API_Endpoints_AgentPopulation_part01.csv.gz` | 21,023 |
| `data/Housing_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Housing_API_Services_AgentPopulation.csv` | 2,916 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 690 |
| Georgia Association of Regional Commissions (ArcGIS Online) | services1.arcgis.com | 608 |
| data.ssb.no | data.ssb.no | 529 |
| baltegis.baltimorecity.gov | baltegis.baltimorecity.gov | 390 |
| data.gov.sg | data.gov.sg | 361 |
| api.scb.se | api.scb.se | 329 |
| maps.birmingham.gov.uk | maps.birmingham.gov.uk | 319 |
| malegislature.gov | malegislature.gov | 259 |
| pxweb.stat.si | pxweb.stat.si | 238 |
| statfin.stat.fi | statfin.stat.fi | 236 |

## Examples

- [Residential, Commercial and Site Road Permits (May 2023 to Present)](https://data.princegeorgescountymd.gov/resource/245r-4wz8.json?$limit=5) · data.princegeorgescountymd.gov · 2026-12-16
- [Residential and enclosed/open land](https://maps.birmingham.gov.uk/server/rest/services/Internet_HLC_Records/MapServer/310/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.birmingham.gov.uk · 2026-12-17
- [ACS 2022 Housing Affordability NPU](https://services1.arcgis.com/Ug5xGQbHsD8zuZzM/arcgis/rest/services/ACS%202022%20Housing%20Affordability%20GeoSplitJoined/FeatureServer/14/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Georgia Association of Regional Commissions (ArcGIS Online) · 2026-12-19
- [Non-Residential Mask](https://services2.arcgis.com/N2H1hkiSMdT1qWYn/arcgis/rest/services/Final___Tract_Total_WFL1/FeatureServer/17/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization N2H1hkiSMdT1qWYn · 2026-12-20
- [Planning/Retail\_Cannabis\_Dispensaries\_Planning\_Resource / Combined Residential &](https://maps.cityofpetaluma.net/mapping/rest/services/Planning/Retail_Cannabis_Dispensaries_Planning_Resource/FeatureServer/51/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.cityofpetaluma.net · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 20,164, xml 364, csv 318, geojson 177.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
