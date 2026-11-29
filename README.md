# SAR Preflight — Offline OSM Data Packs (US East)

Public static GitHub Pages data repository hosting weekly **OSM Pack v1** (`.json.gz`) files for the **28 US East regions** used by [SAR Preflight](https://github.com/TheCoderPerson/SAR-Preflight).

- **Live Manifest:** `https://thecoderperson.github.io/SAR-Preflight-OSM-East/manifest.json`
- **Browse Packs:** `https://thecoderperson.github.io/SAR-Preflight-OSM-East/`
- **Companion Repository:** [`TheCoderPerson/SAR-Preflight-OSM-West`](https://github.com/TheCoderPerson/SAR-Preflight-OSM-West)
- **License / Attribution:** Map data **© OpenStreetMap contributors (ODbL 1.0)** via [Geofabrik](https://download.geofabrik.de/north-america/us.html).

## Covered Regions (28)

- **Alabama** (`alabama`, AL)
- **Connecticut** (`connecticut`, CT)
- **Delaware** (`delaware`, DE)
- **District of Columbia** (`district-of-columbia`, DC)
- **Florida** (`florida`, FL)
- **Georgia** (`georgia`, GA)
- **Illinois** (`illinois`, IL)
- **Indiana** (`indiana`, IN)
- **Kentucky** (`kentucky`, KY)
- **Maine** (`maine`, ME)
- **Maryland** (`maryland`, MD)
- **Massachusetts** (`massachusetts`, MA)
- **Michigan** (`michigan`, MI)
- **Minnesota** (`minnesota`, MN)
- **Mississippi** (`mississippi`, MS)
- **New Hampshire** (`new-hampshire`, NH)
- **New Jersey** (`new-jersey`, NJ)
- **New York** (`new-york`, NY)
- **North Carolina** (`north-carolina`, NC)
- **Ohio** (`ohio`, OH)
- **Pennsylvania** (`pennsylvania`, PA)
- **Rhode Island** (`rhode-island`, RI)
- **South Carolina** (`south-carolina`, SC)
- **Tennessee** (`tennessee`, TN)
- **Vermont** (`vermont`, VT)
- **Virginia** (`virginia`, VA)
- **West Virginia** (`west-virginia`, WV)
- **Wisconsin** (`wisconsin`, WI)

## Automated Builds

- Runs weekly via GitHub Actions (`0 7 * * 0` UTC).
- Supports manual `workflow_dispatch` with an optional comma-separated `regions` subset (e.g. `delaware`) for rapid single-region rebuilds.
- Processes one Geofabrik `.osm.pbf` extract at a time (`download -> osmium tags-filter -> build -> rm`) and force-pushes a single-commit orphan `gh-pages` branch so git history never bloats.
