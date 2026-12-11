---
layout: default
title: Phase 2 — Geospatial engineering
---

# Phase 2 — Geospatial engineering and offline mapping

**Weeks 3–4 · Spatial foundations**

## Why you need this phase

Field studies, public health surveillance, environmental research, and development programs need to select locations, assign field teams, validate GPS observations, and aggregate measurements by administrative geography. Geospatial literacy lets you build these workflows instead of treating coordinates as ordinary numeric columns.

## Learning objectives

### QGIS

Learn layers, attribute tables, vector/raster concepts, joins, clipping, buffers, geometry validity, symbology, layouts, and processing models. Understand coordinate reference systems (CRS), datum transformations, WGS84, and appropriate projected CRS choices such as local UTM zones.

### Programmatic geospatial Python

- GeoPandas: read, transform, join, filter, and write vector data.
- Shapely: geometry operations and validity checks.
- pyproj: coordinate reference system transformation.
- Folium/Leaflet: interactive map presentation.
- PostGIS: spatial storage, indexing, joins, and queries at database scale.

### Offline mapping

Understand GeoJSON and MBTiles. Distinguish offline reference maps from navigation. ODK Collect can use MBTiles as map layers in supported location workflows; this does not automatically provide turn-by-turn guidance.

## Project example: enumerator catchment and spatial QA

Create synthetic fieldwork geography for several fictional Central Java villages. Load licensed administrative boundaries, inspect CRS and geometry validity, generate synthetic household candidate locations, assign candidates to polygons, create enumerator catchments, flag points outside assigned areas, export GeoJSON and an offline map package, and inspect results in QGIS.

## Sampling is a research design decision

A building footprint is not necessarily a household. One building can contain multiple households, and a household may occupy multiple structures. OpenStreetMap coverage may also be incomplete. Treat footprints as proxy candidate structures unless a researcher validates them as a suitable sampling frame.

The software should implement a researcher-approved procedure and record the sampling frame, strata, random seed, selection probabilities, replacements, exclusions, and unit of selection. Do not claim a probability household sample from random building selection alone.

## Tools and why they matter

| Tool/topic | Why learn it |
|---|---|
| QGIS | Standard desktop environment for spatial inspection and analysis |
| GeoPandas | Reusable, testable geospatial transformations in Python |
| Shapely | Geometry operations and validation |
| pyproj | Correct coordinate transformations and CRS handling |
| PostGIS | Spatial operations close to the data, with indexes |
| GeoJSON | Interchange format for web maps and services |
| MBTiles | Portable offline tile packaging for supported clients |

## Action plan

- [ ] Obtain administrative boundaries from a documented source and license.
- [ ] Inspect metadata, CRS, validity, and geometry types.
- [ ] Write a Python loader and validator.
- [ ] Build point-in-polygon and spatial join operations.
- [ ] Generate synthetic field locations with a reproducible seed.
- [ ] Implement a documented assignment/sampling method.
- [ ] Export GeoJSON and create an offline map package.
- [ ] Test the map in the target mobile workflow, where supported.
- [ ] Test CRS mismatch, invalid geometry, boundary points, and missing coordinates.

## Acceptance criteria

- CRS is explicit and transformed correctly.
- Geometry errors are reported, not silently ignored.
- Spatial joins match known test fixtures.
- Sampling is reproducible from recorded parameters.
- Output explains sampling assumptions and limitations.
- Offline map files open in the intended client.

## References

- [QGIS documentation](https://docs.qgis.org/)
- [GeoPandas](https://geopandas.org/en/stable/)
- [Shapely](https://shapely.readthedocs.io/)
- [pyproj](https://pyproj4.github.io/pyproj/stable/)
- [PostGIS](https://postgis.net/documentation/)
- [ODK offline map layers](https://docs.getodk.org/collect-map-layer/)
