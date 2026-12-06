# Changelog

## 2026.12.3

- Release number, date and source versions are now written into every file: GeoPackage table `release_info`
  and layer descriptions, GeoJSON `metadata` member, KML document description, `RELEASE.txt` in each Shapefile zip.
  `RELEASE.json` also has the release number.
- README: new section *Updates* (when new releases are made, how to be notified).

## 2026.12.2

- New layers with the 62 **deleted DXCC entities**: `map_dxcc_deleted` (44 polygons) and
  `map_dxcc_deleted_points` (18 points), with `valid_from` / `valid_to` dates from the ARRL list.
- New attributes `cont`, `cq` and `itu` in `map_dxcc` and `map_dxcc_points`: continent, CQ zones and ITU zones
  of each entity as listed by the ARRL, written out in full (`2,3,4,5,9,75`).

## 2026.12.1

- New attribute `arrl_pfx` in `map_dxcc` and `map_dxcc_points`: the prefix exactly as written in the ARRL DXCC List.
  `prefix` stays the unique main prefix of each entity.

## 2026.12

First public release.

- Layers: `map_dxcc` (333 polygons), `map_dxcc_points` (7 points), `map_cq` (40), `map_itu` (76), `map_iaru` (3).
- All 340 current DXCC entities (ARRL DXCC List, January 2026).
- Sources: AD1C CTY-3638 (VER20261126), IV3TMM CQ zones v1.2 and ITU zones v1.1, Natural Earth 5.1.1.
- Formats: GeoPackage, GeoJSON, KML, Shapefile.
