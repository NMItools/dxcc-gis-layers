# DXCC GIS Layers

Open GIS layers of the **ARRL DXCC entities**, **CQ zones**, **ITU zones** and **IARU regions**, ready to use in QGIS, ArcGIS, Google Earth, web maps or your own software.

The polygons were not drawn by hand. They were generated from public sources (ARRL DXCC List, AD1C Contest Country Files, IV3TMM zone boundaries, ITU Radio Regulations and Natural Earth) with Python scripts, so every border can be traced back to its source. See [SOURCES.md](SOURCES.md).

- **Release:** 2026.12.3 (ARRL DXCC List January 2026, AD1C CTY-3638)
- **Coordinate system:** WGS 84 (EPSG:4326), longitude/latitude
- **Base geometry:** Natural Earth 1:10 million (Admin 0 – Scale Ranks with Minor Islands)

## Layers

| Layer | Geometry | Features | Attributes |
| --- | --- | --- | --- |
| `map_dxcc` | polygons | 333 | `DXCC`, `prefix`, `name`, `arrl_pfx`, `cont`, `cq`, `itu` |
| `map_dxcc_points` | points | 7 | same as `map_dxcc` |
| `map_dxcc_deleted` | polygons | 44 | same, plus `valid_from`, `valid_to`, `approx` |
| `map_dxcc_deleted_points` | points | 18 | same, plus `valid_from`, `valid_to` |
| `map_cq` | polygons | 40 | `cq_zone` |
| `map_itu` | polygons | 76 | `itu_zone` |
| `map_iaru` | polygons | 3 | `iaru_reg` |

`map_dxcc` and `map_dxcc_points` together contain all **340 current DXCC entities**, each exactly once.
`map_dxcc_deleted` and `map_dxcc_deleted_points` together contain all **62 deleted entities**, each exactly once.

### Attributes

| Attribute | Meaning |
| --- | --- |
| `DXCC` | DXCC entity number (the same as the ADIF `DXCC` field) |
| `prefix` | main prefix of the entity, unique for each entity (e.g. `YU`, `VK9M`, `4U1I`); a label, not a rule for matching callsigns |
| `name` | entity name as written in the ARRL DXCC List |
| `arrl_pfx` | prefix as written in the ARRL DXCC List (e.g. `VA-VG,VO,VY`, `VK9`, `4U_ITU`); not unique, several entities can share it |
| `cont` | continent(s) of the entity from the ARRL list (`EU`, `AS`, ... or `EU,AS`) |
| `cq` | CQ zone(s) of the entity from the ARRL list, comma separated (e.g. `1,2,3,4,5`) |
| `itu` | ITU zone(s) of the entity from the ARRL list, comma separated (e.g. `2,3,4,5,9,75`) |
| `valid_from`, `valid_to` | deleted entities: contacts made in this period count for the entity (`YYYY-MM-DD`; empty `valid_from` = no start date in the ARRL list) |
| `approx` | deleted entities: `Y` where today's boundaries only roughly follow the historical ones |
| `cq_zone` | CQ (WAZ) zone, 1–40 |
| `itu_zone` | ITU zone, 1–90 (only zones that contain land) |
| `iaru_reg` | IARU region, 1–3 |

Attribute names are 10 characters or shorter, so they are the same in every format, Shapefile included.

### Entities without a polygon

Seven entities have no usable polygon and are in `map_dxcc_points` instead:

| Prefix | Entity | Reason |
| --- | --- | --- |
| 1A | Sovereign Military Order of Malta | a building in Rome |
| 4U1I | ITU HQ | a building in Geneva |
| 4U1U | United Nations HQ | a building in New York |
| BV9P | Pratas I. | not in Natural Earth 1:10m |
| KP5 | Desecheo I. | not in Natural Earth 1:10m |
| OJ0 | Market Reef | not in Natural Earth 1:10m |
| VK9M | Mellish Reef | not in Natural Earth 1:10m |

Point coordinates are taken from AD1C cty (the entity location used by logging software).

### Deleted entities

Historical borders are not available as open data, so the deleted entities are put together from today's units:

- current DXCC polygons, e.g. Czechoslovakia = Czech Republic + Slovak Republic, French West Africa = eight
  current entities, Bonaire, Curacao = Bonaire + Curacao;
- Natural Earth admin-1 regions, e.g. Saar = Saarland, Sikkim, Goa, Okinawa, Zanzibar, Java, Sumatra, Malaya.

Where the old border does not follow a present-day boundary, the polygon is an approximation and `approx` is `Y`:
German Democratic Republic (includes all of Berlin), the two Yemens, Papua Territory and Territory of New Guinea,
Manchuria, Tibet, Karelo-Finnish Republic, Trieste, French India, Celebe & Molucca Is.

Reefs, small islands, enclaves and neutral zones (e.g. Blenheim Reef, Minerva Reef, Tangier, Ifni, Walvis Bay,
the two Neutral Zones) are points in `map_dxcc_deleted_points`. The point marks the place; it is not a boundary.

Use `valid_from` / `valid_to` to pick the right entity for a QSO date, e.g. a 1980 QSO from Y2 counts for
the German Democratic Republic, a 1970 QSO from DL for Germany (DA-DM).

### How the polygons were made

- An entity that is a whole country or territory uses the Natural Earth polygon.
- Where an entity is only part of a country (Asiatic and European Russia, Crete, the Dodecanese, Mount Athos), the polygons were cut along Natural Earth admin-1 boundaries.
- CQ and ITU zones follow national borders where the ARRL list puts the whole entity in one zone. Entities that span several zones were cut along the IV3TMM zone lines.
- IARU regions are assigned per entity, following the regions defined in Article 5 of the ITU Radio Regulations.

Zones cover land only. The sea areas of the zones and regions are not included.

## Files

| Folder | Format | Contents |
| --- | --- | --- |
| `gpkg/` | GeoPackage | `dxcc_layers.gpkg`, all seven layers in one file |
| `geojson/` | GeoJSON (RFC 7946) | one file per layer |
| `kml/` | KML | one file per layer, for Google Earth |
| `shp/` | Shapefile (zip) | one zip per layer (`.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`, UTF-8) |

`RELEASE.json` lists the source versions, feature counts and file sizes of this release.

Every file also carries its release number and sources, so you can tell which release you have even if you
downloaded a single file:

| Format | Where |
| --- | --- |
| GeoPackage | table `release_info`, and the description of each layer |
| GeoJSON | `metadata` member at the top of the file |
| KML | `<description>` of the document |
| Shapefile | `RELEASE.txt` inside each zip |

## Updates

A new release is made when the ARRL publishes a new DXCC List or an entity changes (a new or deleted entity,
a change of zones or prefix in the ARRL list or AD1C cty). The layers are generated by scripts, so an update
does not mean redrawing anything.

Releases are numbered `YYYY.MM` (with `.N` for later releases in the same month) and listed in
[CHANGELOG.md](CHANGELOG.md). To be notified, use **Watch → Custom → Releases** on GitHub.

For callsign → entity lookup in software, use AD1C [cty.dat](https://www.country-files.com) or
[Club Log](https://clublog.org); these layers answer the other question: which entity or zone a place on
the map belongs to.

## Example

Typical use: find the DXCC entity, CQ zone or ITU zone for a station location, for example in a logger, a contest analysis tool or a map of your QSOs.

QGIS: drag `gpkg/dxcc_layers.gpkg` into the Layers panel and pick the layers.

Python (GeoPandas), the DXCC entity for a point:

```python
import geopandas as gpd
from shapely.geometry import Point

dxcc = gpd.read_file("gpkg/dxcc_layers.gpkg", layer="map_dxcc")
hit = dxcc[dxcc.contains(Point(21.90, 43.32))]   # lon, lat
print(hit[["DXCC", "prefix", "name"]])           # 296  YU  Serbia
```

## Limitations

- Resolution is 1:10 million. Very small islands and reefs may be missing or simplified, and borders are generalized.
- Zone boundaries at sea are not part of these layers.
- These layers are a cartographic aid. For award purposes the official ARRL DXCC List and CQ/ITU rules always prevail.

## License

Data in this repository: [CC BY 4.0](LICENSE). Please credit
"DXCC GIS Layers by YU4NEP (github.com/nmitools/dxcc-gis-layers)" and the original sources listed in [SOURCES.md](SOURCES.md).

DXCC® is a registered trademark of the American Radio Relay League (ARRL). This project is not affiliated with or endorsed by the ARRL.

## Author

YU4NEP, Radio Club YU1DGH "Nikola Tesla", Niš, Serbia. These layers were first made for the club's DXCC wall map.

![DXCC 2026 wall map of Radio Club YU1DGH, made with these layers](images/dxcc_wall_map.png)

Corrections and suggestions are welcome as GitHub issues.

73!
