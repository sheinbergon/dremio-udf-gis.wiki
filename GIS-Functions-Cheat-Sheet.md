## Geometry Input

### ST_GeomFromText

**Description:** Deserialize WKT to geometry format  
**Input Argument #1:** Text (WKT)  
**Input Argument #2 (Optional):** Int (SRID)  
**Output:** Geometry (WKB)  

```sql
SELECT ST_GeomFromText(
  'LINESTRING (100.0 92.5, 100.0 8.2, 26.0 8.2)'
)
```

**Result**

```
AQIAAAADAAAAAAAAAAAAWUAAAAAAACBXQAAAAAAAAFlAZmZmZmZmIEAAAAAAAAA6QGZmZmZmZiBA
```
_**Note**  
The actual result is a binary bytestring that may contain non printable characters.  
Dremio Base64 encodes the data in order to properly display it in the UI._

### ST_GeomFromWKB

**Description:** Deserialize WKB to geometry format  
**Input Argument #1:** Binary (WKB)  
**Input Argument #2 (Optional):** Int (SRID)  
**Output:** Geometry (WKB)  

```sql
SELECT ST_AsGeoJson(
  ST_GeomFromWKB(
    FROM_HEX(
      '01020000000300000000000000000059400000000000205740000000000000594066666666666620400000000000003A406666666666662040'
    ),
    3857
  )
)
```

**Result**
```json  
{"type":"LineString","coordinates":[[100,92.5],[100,8.2],[26,8.2]],"crs":{"type":"name","properties":{"name":"EPSG:3857"}}}
```

_**Note**  
There no need to use this function unless you're setting SRID, as the GIS functions already de/serialize data as EWKB.  
Only FROM_HEX is mandatory when the input is a HEX encoded WKB. Calling without SRID,  
will simply output the binary data for the enclosing functions_  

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

## Geometry Output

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

## Geometry Processing

### ST_Buffer

**Description:** Computes a a POLYGON or MULTIPOLYGON that represents all points whose distance from a geometry is less than or equal to a given distance.  
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Buffer Distance (double)  
**Output:** Geometry (WKB)  

```sql
SELECT ST_AsText(
    ST_Buffer(
        ST_GeomFromText(
            'POINT(100 90)'
        ),1
    )
)
```

**Result**
```json
POLYGON ((101 90, 100.98078528040323 89.80490967798387, 100.9238795325113 89.61731656763492, 100.83146961230254 89.44442976698039, 100.70710678118655 89.29289321881345, 100.55557023301961 89.16853038769746, 100.38268343236508 89.0761204674887, 100.19509032201613 89.01921471959677, 100 89, 99.80490967798387 89.01921471959677, 99.61731656763492 89.0761204674887, 99.44442976698039 89.16853038769746, 99.29289321881345 89.29289321881345, 99.16853038769746 89.44442976698039, 99.0761204674887 89.61731656763492, 99.01921471959677 89.80490967798387, 99 90, 99.01921471959677 90.19509032201613, 99.0761204674887 90.38268343236508, 99.16853038769746 90.55557023301961, 99.29289321881345 90.70710678118655, 99.44442976698039 90.83146961230254, 99.61731656763492 90.9238795325113, 99.80490967798387 90.98078528040323, 100 91, 100.19509032201613 90.98078528040323, 100.38268343236508 90.9238795325113, 100.55557023301961 90.83146961230254, 100.70710678118655 90.70710678118655, 100.83146961230254 90.55557023301961, 100.9238795325113 90.38268343236508, 100.98078528040323 90.19509032201613, 101 90))
```
_**Note #1**    
PostGIS like buffering parameterization is not yet supported_  

_**Note #2**  
A negative distance shrinks the geometry rather than expanding it.  
A negative distance may shrink a polygon completely, in which case POLYGON EMPTY is returned.  
For points and lines negative distances always return empty results._

## Spatial Relationships


### ST_Equals

**Description:** returns `true` if the two input geometries are "spatially equal", otherwise `false` 
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Geometry (WKB)  
**Output:** Boolean (Geometric equality)

```sql
SELECT ST_Equals(
  ST_GeomFromText(
    'LINESTRING(0 0, 10 10)'
  ),
  FROM_HEX(
    '0102000000020000000000000000000000000000000000000000000000000024400000000000002440'
  )
)
```
**Result**

```json
true
```
_**Note**    
Using this inside the `WHERE` clause of the query will probably make more sense_


### ST_Within

**Description:** returns `true` if the the first input geometry is "spatially within" the second one, otherwise `false`  
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Geometry (WKB)  
**Output:** Boolean ( is Geometry #1 is "spatially within" Geometry #2 )  

```sql
SELECT ST_Within(
  ST_GeomFromText(
    'Point(0 0)'
  ),
  ST_GeomFromText(
    'LINESTRING(0 0, 10 10)'
  )
)
```
**Result**

```json
false
```
_**Note #1**    
For "Spatially within" to be true, both geometries have the same SRID.  
Also note that a geometry's boundary is not considered "within" it.  
Thus, `Point(0 0)` is **NOT** within `LINESTRING(0 0, 10 10)`_   

_**Note #2**    
Using this inside the `WHERE` clause of the query will probably make more sense_

### ST_Touches

**Description:** returns `true` if the the first input geometry is intersects with the second one but their interior _**DO NOT**_. Otherwise , it returns `false`  
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Geometry (WKB)  
**Output:** Boolean ( is Geometry #1 "touches" Geometry #2 )  

```sql
SELECT ST_Touches(
    ST_GeomFromText(
       'LINESTRING(0 0, 1 1, 0 2)'
    ), 
    ST_GeomFromText(
       'POINT(0 2)'
    )
)

```
**Result**

```json
true
```
_**Note**    
For Point/Point inputs, the relationship is always FALSE, as points do not have a boundary_   

### ST_Overlaps

**Description:** returns `true` if two geometries intersect, have the same dimension, and are not completely contained by each other.  
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Geometry (WKB)  
**Output:** Boolean ( is Geometry #1 "spatially overlaps" with Geometry #2 ) 

```sql
SELECT ST_Overlaps(a,b)
FROM (
    SELECT 
        ST_Buffer(
            ST_GeomFromText(
                'POINT(1 0.5)'
            ), 3
        ) AS a,
        ST_Buffer(
            ST_GeomFromText(
                'LINESTRING(1 0, 1 1, 3 5)'
            ),0.5
        ) AS b
)
```

**Result**

```json
true
```

## Spatial Reference System Functions

## ST_Transform

## Measurement Functions

### ST_Area

### ST_Length

## Geometry Accessors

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
_**Note**    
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
_**Note**    
Using other geometry types as input is not supported.  
Failing to follow this guideline will result in a not-well defined output_

## Bounding Box Functions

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