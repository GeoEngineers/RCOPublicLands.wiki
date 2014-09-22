There are several overlay layers used in the application such as:

* Congressional Districts
* WIRA Boundaries
* Leg Districts
* Counties

All overlay layers are .geojson files.

| Geojson File  | Label Field   |
|---|---|
| [WIRA](https://github.com/GeoEngineers/RCOPublicLands/blob/master/scripts/appClient/src/extensions/wrias.geojson)  |  WRIA_NR |
| [Counties](https://github.com/GeoEngineers/RCOPublicLands/blob/master/scripts/appClient/src/extensions/counties.geojson)  |  COUNTY_NM |
| [Leg Districts](https://github.com/GeoEngineers/RCOPublicLands/blob/master/scripts/appClient/src/extensions/legislative_districts.geojson)  |  District_N |
| [Congressional Districts](https://github.com/GeoEngineers/RCOPublicLands/blob/master/scripts/appClient/src/extensions/congressional_districts.geojson)  |  District_N |
|   |   |

Please refer to the [Feature Conversion](http://resources.arcgis.com/en/help/main/10.2/index.html#//001200000058000000) Toolbox via ArcGIS Desktop to convert a Featureclass to a .geojson file.