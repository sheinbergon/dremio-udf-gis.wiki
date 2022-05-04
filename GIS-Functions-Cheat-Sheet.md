## I/O Functions

### ST_GeomFromText

**Description:** Deserialize WKT to geometry format
**Input Argument #1:** Text (WKT)  
**Output:** Geometry (WKB)  

```sql
SELECT ST_GeomFromText('LINESTRING (100.0 92.5, 100.0 8.2, 26.0 8.2)')
```

**Result (UI)**

```
AQIAAAADAAAAAAAAAAAAWUAAAAAAACBXQAAAAAAAAFlAZmZmZmZmIEAAAAAAAAA6QGZmZmZmZiBA
```
_**Note:**  
The actual result is a binary bytestring that may contain non printable characters.  
Dremio Base64 encodes the data in order to propely display it in the UI._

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

## Introspection Functions

### ST_X

**Description:** Extract the X coordinate value for the given Point Geometry
**Input Argument #1:** Point Geometry (WKB)  
**Output:** Double (Coordinate X value)

```sql
SELECT ST_X('POINT (100.0 92.5)')
```
**Result**

```json
100.0
```
_**Note:**    
Using other geometry types as input is not supported.  
Failing to follow this guideline will result in a not-well defined output_

### ST_Y

**Description:** Extract the Y coordinate value for the given Point Geometry
**Input Argument #1:** Point Geometry (WKB)  
**Output:** Double (Coordinate Y value)

```sql
SELECT ST_Y('POINT (100.0 92.5)')
```
**Result**

```json
92.5
```
_**Note:**    
Using other geometry types as input is not supported.  
Failing to follow this guideline will result in a not-well defined output_
