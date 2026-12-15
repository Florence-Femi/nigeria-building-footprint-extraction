# DATA NOTES

Record of data downloaded for this project. Add a new row each time you download something.

## 1. Maxar 2020 imagery clip, Ibadan area 1

| Field | Details |
|---|---|
| File | `data/raw/ibadan_area1.tif` |
| Type | Raster, 3-band RGB imagery |
| Source | Maxar 2020 Ibadan Mosaic, via OpenAerialMap |
| OpenAerialMap image ID | `5ea22e0d411bed00056803bd` |
| Provider and sensor | Maxar satellite sensors |
| Licence | CC BY-NC 4.0 (non-commercial, attribution required) |
| Acquired | 22 January 2020 |
| Downloaded | 15 December 2026 (clipped from the online file in Google Colab, so the full mosaic was never downloaded) |
| Resolution | 0.30 m per pixel |
| CRS | EPSG:32631 (WGS 84 / UTM zone 31N) |
| Bands and type | 3 bands (red, green, blue), 8-bit |
| Clip size | 6,667 × 6,667 pixels (about 2 × 2 km) |
| Clip centre | [fill in: lon, lat] |
| Extent (lon/lat) | [fill in: west, south, east, north] |
| File size | about 93.7 MB (full mosaic: 3.18 GB) |
| Area type | Dense old-city core with closely packed rooftops |
| Notes | The imagery date (2020) is earlier than the footprint date (2023), so some labelled buildings may be newer than the image. |

---

## 2. Open Buildings footprints, Ibadan area 1

| Field | Details |
|---|---|
| File | `data/raw/ibadan_area1_open_buildings.geojson` |
| Type | Vector, building polygons |
| Source | Google Open Buildings V3, via Google Earth Engine |
| Dataset ID | `GOOGLE/Research/open-buildings/v3/polygons` |
| Provider | Google Research |
| Licence | CC BY 4.0 |
| Footprints derived | May 2023 |
| Downloaded | 15 December 2026 |
| Area | Same extent as `ibadan_area1.tif` |
| CRS | EPSG:4326 (WGS 84) |
| Selection | Confidence ≥ 0.75 |
| Features | [fill in: "Buildings found" count] |
| Fields | `area_in_meters`, `confidence`, `full_plus_code`, `longitude_latitude` |
| Processing | None yet |
| Notes | Checked in QGIS against the 2020 imagery: footprints are well aligned with the image. |

---

## Attribution

- Building footprints: Google Open Buildings V3 (CC BY 4.0).
- Imagery: Maxar 2020 Ibadan Mosaic, via OpenAerialMap (CC BY-NC 4.0).