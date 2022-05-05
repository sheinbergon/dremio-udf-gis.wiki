## I/O Functions

### FROM_HEX

**Description:** Decode WKB/EWKB HEX Strings (such as those returned when querying geometry columns from PostGIS) to geometry format  
**Input Argument #1:** Hex encoded WKB/EWKB (WKB)  
**Output:** Geometry (WKB)  

```sql
SELECT ST_AsText(
  FROM_HEX(
    '0101000020E610000054E57B4622E828408B074AC09EF34440'
  )
)
```
**Result**

```geom
POINT (12.4533865 41.9032822)
```

_**Note #1:**  
This is a Dremio built in function._  
_**Note #2:**  
PostGIS<->Dremio bindings map the PostGIS geometry type as a string, this it serialized as as a HEX encoded bytestring._       
_**Note #3:**  
A more concrete usage example (when querying from PostGIS, for example), would be:_  
```sql
SELECT FROM_HEX(<geom_column_name>) AS geometry_wkt 
FROM "<postgis_data_source>"."<schema>"."<table>" 
WHERE ...
```


### ST_GeomFromText

**Description:** Deserialize WKT to geometry format
**Input Argument #1:** Text (WKT)  
**Output:** Geometry (WKB)  

```sql
SELECT ST_GeomFromText(
  'LINESTRING (100.0 92.5, 100.0 8.2, 26.0 8.2)'
)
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
SELECT ST_AsText(
  ST_GeomFromText(
    'POINT (121.0 22.5)'
  )
)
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
SELECT ST_AsGeoJson(
  ST_GeomFromText(
    'LINESTRING (121.0 22.5, 90.0 -10.2)'
  )
)
```

**Result**

```json
{"type":"LineString","coordinates":[[121,22.5],[90,-10.2]],"crs":{"type":"name","properties":{"name":"EPSG:4326"}}}
```

## Introspection Functions

### ST_X

**Description:** Extract the X coordinate value for the given Point Geometry
**Input Argument #1:** Point Geometry (WKB)  
**Output:** Double (X Coordinate value)

```sql
SELECT ST_X(
  ST_GeomFromText(
    'POINT (100.0 92.5)'
  )
)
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
**Output:** Double (Y Coordinate value)

```sql
SELECT ST_Y(
  ST_GeomFromText(
    'POINT (100.0 92.5)'
  )
)
```
**Result**

```json
92.5
```
_**Note:**    
Using other geometry types as input is not supported.  
Failing to follow this guideline will result in a not-well defined output_

### ST_XMax

**Description:** Extract the X maxima of a Geometry  
**Input Argument #1:** Geometry (WKB)  
**Output:** X maxima

```sql
SELECT ST_XMax(
  ST_GeomFromText(
    'POLYGON((0.5 0.5,5 0,5 5,0 5,0.5 0.5), (1.5 1,4 3,4 1,1.5 1))'
  )
)
```
**Result**

```json
5.0
```

### ST_XMin

**Description:** Extract the X minima of a Geometry  
**Input Argument #1:** Geometry (WKB)  
**Output:** X minima

```sql
SELECT ST_XMin(
  ST_GeomFromText(
    'POLYGON((0.5 0.5,5 0,5 5,0 5,0.5 0.5), (1.5 1,4 3,4 1,1.5 1))'
  )
)
```
**Result**

```json
0.0
```

### ST_YMax

**Description:** Extract the Y maxima of a Geometry  
**Input Argument #1:** Geometry (WKB)  
**Output:** Y maxima

```sql
SELECT ST_YMax(
  ST_GeomFromText(
    'LINESTRING(1.5 2.45,3.21 4)'
  )
)
```
**Result**

```json
4.0
```

### ST_YMin

**Description:** Extract the Y minima of a Geometry  
**Input Argument #1:** Geometry (WKB)  
**Output:** Y minima

```sql
SELECT ST_YMin(
  ST_GeomFromText(
    'LINESTRING(1.5 2.45,3.21 4)'
  )
)
```
**Result**

```json
2.45
```
