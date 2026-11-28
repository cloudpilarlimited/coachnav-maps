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
| `NOTICE.txt`, `SHA256SUMS` | attribution and checksums |

## Licence and attribution

Contains OpenStreetMap data © OpenStreetMap contributors, available under the
[Open Database Licence (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
See <https://www.openstreetmap.org/copyright>.

The files in each release are derived databases of OpenStreetMap and are published
whole under the ODbL 1.0 (see `LICENSE`).

## Safety

Road restriction values (height, width, weight, length, access) are taken from
OpenStreetMap as mapped. A missing value means **unknown**, never suitable for a coach.
Drivers must follow road signs.

Publisher: CloudPilar Limited.
