## ST_X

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

## ST_Y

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

## ST_IsCollection

**Description:** Returns `true` if this Geometry is a geometry collection, otherwise `false`  
**Input Argument #1:** Geometry (WKB)  
**Output:** Whether the input geometry is a geometry collection or not (Boolean)  

```sql
SELECT ST_IsCollection(
  ST_GeomFromText(
    'LINESTRING(0 0, 1 1)'
  )
)
```

**Result**

```json
false
```

## ST_IsEmpty

**Description:** Returns `true` if this Geometry is an empty geometry, otherwise `false`  
**Input Argument #1:** Geometry (WKB)  
**Output:** Whether the input geometry is empty or not (Boolean)  

```sql
SELECT ST_IsEmpty(
  ST_GeomFromText(
    'GEOMETRYCOLLECTION EMPTY'
  )
);
```

**Result**

```json
true
```

## ST_IsClosed

**Description:** Returns `true` if the LINESTRING's start and end points are coincident, otherwise `false`  
**Input Argument #1:** LineString (WKB)  
**Output:** Whether the input geometry is closed or not (Boolean)  

```sql
SELECT ST_IsClosed(
  ST_GeomFromText(
    'LINESTRING(0 0, 0 1, 1 1, 0 0)'
  )
);
```

**Result**

```json
true
```

_**Note #1**    
Returns `NULL` on null input_

_**Note #2**    
Returns `true` for `POINT` input_

_**Note #3**    
Much like PostGis, this function cannot be used to check invalid `POLYGON`/`LINEARRING` instances, as they will not compile to valid geometries to begin with_

## ST_Envelope

**Description:** Returns the double-precision (float8) minimum bounding box for the supplied geometry, as a geometry  
**Input Argument #1:** Geometry (WKB)  
**Output:** Geometry (WKB)  

```sql
SELECT ST_AsText(
  ST_Envelope(
    ST_GeomFromText(
      'LINESTRING(0 0, 1 3)'
    )
  )
);
```

**Result**

```geom
POLYGON ((0 0, 0 3, 1 3, 1 0, 0 0))
```
_**Note**    
The envelope of a `POINT` type returns the `POINT` instance itself_

## ST_GeometryN

**Description:** Return the 1-based Nth element geometry of an input geometry collection  
**Input Argument #1:** Geometry collection (WKB)  
**Input Argument #2:** 1-based geometry index (Integer)  
**Output:** Geometry (WKB)  

```sql
SELECT 
  ST_AsText(ST_GeometryN(ST_Collect(geom),1))
FROM(
  SELECT ST_GeomFromText(
    FLATTEN(
      CONVERT_FROM(
        '[
          "POINT (30 10)",
          "LINESTRING (30 10, 10 30, 40 40)",
          "POLYGON ((30 10, 40 40, 20 40, 10 20, 30 10))"
         ]',
        'json'
      )
    )
  ) AS geom
)
```

**Result**

```geom
POINT (30 10)
```
_**Note**    
Specifying an out-of-bounds index will return `NULL`_