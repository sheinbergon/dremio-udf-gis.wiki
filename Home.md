## I/O Functions

Note: WKB input means either 

| Function    | Description | Usage Example | Result |
|-------------|-------------|---------------|--------|
| _ST_AsText( __WKB__ )_ | Serializes Geometry (WKB) to WKT format| `ST_AsText(ST_GeomFromText('POINT(50 100)'))` | `POINT(50 100)` | 
| _ST_AsJson( __WKB__ )_ | Serializes Geometry (WKB) to Json format| `ST_AsJson(ST_GeomFromText('POINT(50 100)'))` | `{"x":25,"y":50,"spatialReference":{"wkid":4326}}` | 
| _ST_AsGeoJson( __WKB__ )_ | Serializes Geometry (WKB) to GeoJson format| `ST_AsGeoJson(ST_GeomFromText('POINT(50 100)'))` | `{"type":"Point","coordinates":[25,50],"crs":{"type":"name","properties":{"name":"EPSG:4326"}}}` | 
| _ST_GeomFromText( __WKT__ __[,  SRID]__)_ | Deserializes WKT to Geometry (WKB)  | `ST_GeomFromText('POINT(50 100)')` | `RESULT`| 