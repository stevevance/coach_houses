# Coach houses in Chicago's 11th Ward

An interactive map of the 124 existing coach houses in Chicago's 11th Ward, overlaid on the zoning districts that determine where new accessory dwelling units (ADUs) can be built.

**View the map:** https://stevevance.github.io/coach_houses/

## What the map shows

- **Red dots** — 124 coach houses (building centroids)
- **Blue dashed line** — 11th Ward boundary (2022 ward map)
- **Yellow areas** — RS zoning districts, where building a new ADU requires the alderman to opt in
- **Green areas** — RT, RM, B1-B3, C1, and C2 zoning districts, where ADUs are allowed by right

## Coach houses by zoning category

| Zoning category | Coach houses | Share |
|---|---|---|
| RS (ADU opt-in required) | 96 | 77% |
| By right (RT/RM/B/C1-C2) | 24 | 19% |
| Other (M1-2, PD 769, PMD 8) | 4 | 3% |

Most of the ward's historic coach house stock sits in RS districts, meaning these buildings could not be newly built in most of the places they already exist unless the alderman opts the area in.

## Data sources and methodology

- **Coach houses**: Chicago Cityscape's coach house inventory for Chicago (point centroids of coach house building footprints), filtered to buildings intersecting the 11th Ward.
- **Ward boundary**: City of Chicago 2022 ward map.
- **Zoning**: City of Chicago zoning map (May 2026 vintage). Districts intersecting the ward were grouped into two categories, clipped to the ward boundary, unioned, and simplified to a 5-foot tolerance. Districts outside both categories (M, PD, PMD, POS, T) are unshaded.
- Each coach house was assigned to the zoning district containing its centroid.

## Files

- `index.html` — self-contained Leaflet map (data embedded inline; only external dependencies are the Leaflet CDN and CARTO basemap tiles)
- `data/coach_houses_ward11_points.json` — the 124 coach house points as a JSON array of `{lat, lng}` objects
- `data/ward11_boundary.json` — 11th Ward boundary (GeoJSON Polygon)
- `data/zoning_rs_ward11.geojson` — union of RS districts clipped to the ward (GeoJSON MultiPolygon)
- `data/zoning_byright_ward11.geojson` — union of RT/RM/B/C1-C2 districts clipped to the ward (GeoJSON MultiPolygon)

All coordinates are WGS 84 (EPSG:4326).

Made by [Chicago Cityscape](https://www.chicagocityscape.com) (July 2026).
