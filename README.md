<p align="center"><img src="assets/banner.svg" width="100%" alt="Norway: 84,897 API endpoints for AI agents. agentpopulation.com."></p>

# Norway API endpoints

**84,897 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 190 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Norway_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 84,897.

Selection rule: rows where `country` is `NO` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Norway_API_Endpoints_AgentPopulation_part01.csv.gz` | 84,897 |
| `data/Norway_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Norway_API_Services_AgentPopulation.csv` | 190 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| NTNU (ArcGIS Online) | services1.arcgis.com | 18,562 |
| data.ssb.no | data.ssb.no | 17,678 |
| Grimstad kommune (ArcGIS Online) | services-eu1.arcgis.com | 3,954 |
| Arendal kommune (ArcGIS Online) | services-eu1.arcgis.com | 3,783 |
| Asplan Viak AS (ArcGIS Online) | services.arcgis.com | 2,846 |
| Analyse ABØ (ArcGIS Online) | services-eu1.arcgis.com | 1,810 |
| Sweco Norge AS (ArcGIS Online) | services6.arcgis.com | 1,588 |
| Vestland Fylkeskommune (ArcGIS Online) | services2.arcgis.com | 1,566 |
| Agder fylkeskommune (ArcGIS Online) | services7.arcgis.com | 1,054 |
| Venus kommune (ArcGIS Online) | services-eu1.arcgis.com | 1,039 |

## Examples

- [Eventdata Linticket](https://www.linticket.no/api/index.php3?action=events?) · www.linticket.no · 2026-12-16
- [RpPaskrift](https://services-eu1.arcgis.com/rI7nSE2Abv69WCpC/arcgis/rest/services/Reguleringsplan_UA_VN2/FeatureServer/15/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Nord-Odal kommune (ArcGIS Online) · 2026-12-19
- [RpBestemmelseGrense](https://services-eu1.arcgis.com/cIEUHcfLCCL6rLg8/arcgis/rest/services/Plankart_17.12.25b5a4c1/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Grimstad kommune (ArcGIS Online) · 2026-12-19
- [Volum på lenke - Scenario 6](https://services1.arcgis.com/6Zl7StNfHYXR0QK8/arcgis/rest/services/volum_pa_lenke_alle_scenarier/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Bymiljøetaten (ArcGIS Online) · 2026-12-20
- [08660: Cost index for maintenance of roads (4th quarter 2024=100) 2000 - 2025](https://data.ssb.no/api/v0/en/table/tr/tr01/bkianl/BkiAnlDriftAar) · data.ssb.no · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 84,419, csv 343, xml 107, gbfs 28.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
