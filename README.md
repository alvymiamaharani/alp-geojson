# Indonesia GeoJSON (Provinsi and Kabupaten)

Lightweight GeoJSON datasets for Indonesian administrative boundaries, prepared for smooth usage in Metabase map visualizations.

## Contents

- `provinsi.json`
	- Level: Province (`Provinsi`)
	- Features: 38
	- Geometry: `Polygon` and `MultiPolygon`

- `kabupaten.json`
	- Level: Village boundary records with district and regency labels
	- Features: 507
	- Geometry: `Polygon` (415), `MultiPolygon` (92)
	- Optimized for Metabase compatibility

## Kabupaten Property Schema

Each feature in `kabupaten.json` contains only these properties:

- `OBJECTID`
- `PROVINSI`
- `KABUPATEN`
- `KECAMATAN`
- `DESA`

## Why this dataset works better in Metabase

This repository has been cleaned to avoid common GeoJSON parser issues in Metabase:

- Removed invalid features where geometry was missing or null.
- Kept only required properties to reduce payload size.
- Standardized property names in uppercase for easier mapping.

## Quick Validation

Run these checks before importing to Metabase:

```bash
jq -e . kabupaten.json
jq -e . provinsi.json
```

Check geometry type distribution in `kabupaten.json`:

```bash
jq -r '[.features[] | .geometry.type] | group_by(.) | map({type: .[0], count: length})' kabupaten.json
```

Expected result:

- `Polygon`: 415
- `MultiPolygon`: 92

## Usage Notes

- Use `provinsi.json` for province-level map visuals.
- Use `kabupaten.json` when you need region labels by `PROVINSI`, `KABUPATEN`, `KECAMATAN`, and `DESA`.
- If Metabase still feels slow, simplify geometry further (topology-preserving simplification) before upload.

