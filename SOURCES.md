# Sources

All layers in this repository are derived from the sources below. Versions are those used for release 2026.12.

## DXCC entities

- **ARRL DXCC List**, January 2026 edition
  - <https://www.arrl.org/country-lists-prefixes>
  - file: <https://www.arrl.org/files/file/DXCC/Current_Deleted.txt>
  - used for: the list of current entities, DXCC (ADIF) numbers, entity names, zones per entity
  - DXCC® is a registered trademark of the American Radio Relay League (ARRL).

## Prefixes and coordinates

- **AD1C Contest Country Files**, CTY-3638 (VER20261126), released 26 November 2026
  - <https://www.country-files.com>
  - used for: main prefixes, point coordinates in `map_dxcc_points`, zones of multi-zone entities
  - license: MIT (Copyright © 1994– Jim Reisert AD1C)

## CQ zones

- **Definition:** CQ Amateur Radio, Worked All Zones (WAZ)
  - <https://cqww.com/cq_waz_list.htm>
- **Boundaries:** IV3TMM, CQ (WAZ) zones KMZ, v1.2
  - <https://g7vjr.org/?p=1733>

## ITU zones

- **Boundaries:** IV3TMM, ITU zones KMZ, v1.1
  - <https://g7vjr.org/?p=1733>

## IARU regions 1, 2 and 3

- **ITU Radio Regulations**, Article 5 (Nos. 5.2–5.9, lines A, B and C)
  - <https://www.itu.int/pub/R-REG-RR>

## Country borders and coastlines

- **Natural Earth 5.1.1**, free vector and raster map data, public domain
  - <https://www.naturalearthdata.com>
  - Admin 0 – Scale Ranks with Minor Islands (1:10m): base polygons
  - Admin 1 – States, Provinces (1:10m): cutting Russia (UA/UA9) and Greece (SV9, SV5, SV/A)

## Software

Processing: Python with PyQGIS, GDAL 3.13, PROJ 9.8 and GEOS 3.15. Cartography: QGIS 4.4.
