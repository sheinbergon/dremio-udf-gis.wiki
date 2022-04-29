## I/O Functions

### ST_AsText

**Description:** Serialize geometry data to WKT format  
**Input Argument #1:** Geometry (WKB)  
**Output:** Text (WKT)  

```sql
SELECT ST_AsText(ST_GeomFromText('POINT (121.0 22.5)'))
```

**Result**

```geom
POINT (121.0 22.5)
```

### ST_AsGeoJson

**Description:** Serialize geometry data to GeoJson format  
**Input Argument #1:** Geometry (WKB)  
**Output:** Text (GeoJson)  

```sql
SELECT ST_AsGeoJson(ST_GeomFromText('LINESTRING (121.0 22.5, 90.0 -10.2)'))
```

**Result**

```json
{"type":"LineString","coordinates":[[121,22.5],[90,-10.2]],"crs":{"type":"name","properties":{"name":"EPSG:4326"}}}
```

### ST_AsJson

**Description:** Serialize geometry data to Json format  
**Input Argument #1:** Geometry (WKB)  
**Output:** Text (Json)  

```sql
SELECT ST_AsJson(ST_GeomFromText('LINESTRING (121.0 22.5, 90.0 -10.2)'))
```

**Result**

```json
{"paths":[[[121,22.5],[90,-10.2]]],"spatialReference":{"wkid":4326}}
```
