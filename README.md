# CoachNav road maps

Offline UK road map data downloaded by the CoachNav app. Map data only: this repository contains no application source code.

Each release (`maps-<data version>`) holds:

| File | What it is |
|---|---|
| `manifest.json` | list of road tiles with size and SHA-256 |
| `networks.json` | road-network index |
| `uk-*.ctile`, `uk-backbone.ctile` | road tiles (binary) |
| `uk-place-index.pindex` | place-name index |
| `uk-coach-poi.ukmaps` | coach parking, services and rest areas as recorded in OpenStreetMap |
| `uk-turn-lanes.ukmaps` | lane arrows (OSM `turn:lanes`) by way id, for lane guidance |
| `uk-point-restrictions.ukmaps` | barriers and limits mapped on road points (OSM `barrier`, `maxheight` etc. on nodes) by way id and node position |
| `uk-bus-routes.ukmaps` | roads on bus routes and bus-only streets, by OSM way id |
| `uk-traffic-signals.ukmaps` | traffic signal positions |
| `uk-mini-roundabouts.ukmaps` | mini-roundabout positions |
| `uk-speed-cameras.ukmaps` | reported camera positions: OpenStreetMap outside London, TfL Open Data in London |
| `uk-authority-restrictions.ukmaps` | Transport for London height limits, matched to OSM way ids |
| `uk-*.cgeo`, `uk-overview.cgeo`, `geo-manifest.json` | map background (water, woodland, parks) by area, a whole-UK overview, and their list |
| `corridor-place-index.pindex`, `height-watch.json` | place index and mapped height limits of the first corridor maps |
| `NOTICE.txt`, `SHA256SUMS` | attribution and checksums |

## Licence and attribution

Contains OpenStreetMap data © OpenStreetMap contributors, available under the
[Open Database Licence (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
See <https://www.openstreetmap.org/copyright>.

The files in each release are derived databases of OpenStreetMap and are published
whole under the ODbL 1.0 (see `LICENSE`).

`uk-speed-cameras.ukmaps` and `uk-authority-restrictions.ukmaps` also contain Transport for London data:
Powered by TfL Open Data. Contains OS data © Crown copyright and database rights 2016.

The map background files were made from the OpenStreetMap extract of 2026-12-09; the dates of the
other files are given in `NOTICE.txt`.

## Safety

Road restriction values (height, width, weight, length, access) are taken from
OpenStreetMap as mapped. A missing value means **unknown**, never suitable for a coach.
Drivers must follow road signs.

Publisher: CloudPilar Limited.
