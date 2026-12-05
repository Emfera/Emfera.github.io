# Rondel Atlas – research preview v0.3

Interactive map: https://emfera.github.io/rondel-atlas/

## Data attribution
Vondrovský, V., Bartík, J., Furholt, K., Furmanek, M., Kalafatić, H., Lieskovský, T., Mellnerová Šuteková, J., Pechtl, J., Ruß, D., Řídký, J., Stäuble, H., Šiljeg, B., and Šošić Klindžić, R. (2026). Neolithic (4850–4500 BCE) Rondel Enclosures in Central Europe: A Curated Geospatial and Structural Dataset. Journal of Open Archaeology Data 14:28. https://doi.org/10.5334/joad.218

Dataset version 1.1.0, published 2026-10-28. Original data, full dataset creator credits and documentation: https://doi.org/10.5281/zenodo.23738404. Data licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Changes: CSV converted to WGS84 GeoJSON point features; numeric fields typed; blanks represented as null; category and technical source_key added. Interactive visualization. No archaeological reclassification. Original NRE IDs retained; technical keys for the other categories are based on source row numbers. 261 NRE, 75 potential/NRE-like, 31 non-NRE. Only NRE displayed initially; other categories can be enabled. Locations represent centres, not surveyed boundaries. Symbol sizes schematic; qualifiers remain in attributes. Do not equate catalogue density with prehistoric population density. Comparison records may date outside the NRE time span. Research preview, not an official publication by the data authors.

Leaflet and background maps require internet. Filtered GeoJSON can be exported from the application.

## Landscape layers (v0.3)
- SoilGrids / ISRIC, CC BY 4.0, https://doi.org/10.5194/soil-7-217-2021 and https://maps.isric.org/soilgrids.html. WRB most probable class (legacy WRB classification); clay, silt, sand mean predictions in g/kg at 0–5, 5–15, 15–30, 30–60, 60–100, 100–200 cm. Nominal 250 m grid; predictions, not site measurements. WMS legend and opacity control. WMS is for display, not numeric extraction.
- Esri World Imagery and World Hillshade: external tile services, attribution in map; imagery is not redistributed.
- Loess: local polygon GeoJSON import, EPSG:4326. Recommended dataset Lehmkuhl et al. (2020), Geodata of European loess, sandy loess and aeolian sand, https://doi.org/10.5880/SFB806.56 (CC BY-NC). The source data are not bundled; use QGIS to export the chosen source polygon layer as GeoJSON. No uploads to the server.
- Site points and source data unchanged. The original catalogue categories remain separate. Soil layers are external dependencies. Numeric sampling has not been performed: no verified source rasters were available in the execution environment. ISRIC reports its REST API is temporarily paused; use original GeoTIFF/WCS data instead. Do not infer loess from silt alone.
- WMS names checked against ISRIC documentation; live tile delivery and GitHub Pages deployment not verified in the execution environment.
