# Map data of Shufflebee

The map in Shufflebee contains information from OpenStreetMap. This folder is the adapted data as the game uses it, offered under the same license.

© OpenStreetMap contributors. Available under the Open Database License (ODbL) 1.0:
https://opendatacommons.org/licenses/odbl/1-0/ and https://www.openstreetmap.org/copyright

| File | What it holds | Format |
| --- | --- | --- |
| `rivers.geojson` | Rivers, simplified, joined into connected lines and given a width | GeoJSON, longitude and latitude (WGS 84) |
| `lakes.geojson` | Lakes drawn as outlines (the western prairies and mountains) | GeoJSON, WGS 84 |
| `roads.geojson` | Roads, simplified. Many come from public domain sources: U.S. Census TIGER/Line and Natural Earth | GeoJSON, WGS 84 |
| `water.tif` | Lakes and coasts as cells of 1/250 degree. 1 is water; 0 is land, or open sea far from any shore | GeoTIFF, EPSG:4326 |

What was changed: only Canada, the United States and Mexico were kept; small waters were left out; lines were simplified and joined; coasts and lakes were turned into cells.

Sources: OpenStreetMap extracts by Geofabrik (https://download.geofabrik.de), and geo-maps 0.6.0 by Simone Primarosa for the coasts and lakes of the far north (https://github.com/simonepri/geo-maps).

Nothing else in the game is covered by this license.
