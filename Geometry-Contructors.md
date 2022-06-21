## ST_Point

**Description:** Returns an Point with the given `X` and `Y` coordinate values.  
**Input Argument #1:** Coordinate X value (Double)  
**Input Argument #2:** Coordinate Y value (Double)  
**Input Argument #3:** SRID (Integer)  
**Output:** A `POINT` instance matching the given `XY` coordinate values with the given SRID (WKB)

```sql
SELECT ST_AsText(
  ST_Point(
    -71.104, 
    42.315,
    4326
  )
)
```
**Result**

```geom
POINT(-71.104, 42.315)
```

## ST_Collect

### Dual geometries input variant

**Description:** Collects the two input geometries into a geometry collection.  
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Geometry (WKB)    
**Output:** Either a `MULTI*` or a `GEOMETRYCOLLECTION` containing the two input geometries (WKB)

```sql
SELECT ST_AsText(
  ST_Collect(
    ST_GeomFromText('POINT(1 2)'),
    ST_GeomFromText('POINT(-2 3)')
  )
)
```

**Result**

```geom
MULTIPOINT ((1 2), (-2 3))
```

### Aggrigating variant

**Description:** Aggregates and collects the input geometry column value into a geometry collection    
**Input Argument #1:** Geometry field/column (WKB)  
**Output:** Either a `MULTI*` or a `GEOMETRYCOLLECTION` containing all of the non-null geometries collected from the given input column (WKB)  

```sql
SELECT ST_AsText(ST_Collect(geom))
FROM(
  SELECT ST_GeomFromText(
    FLATTEN(
      CONVERT_FROM('[
        "POINT (30 10)",
        "LINESTRING (30 10, 10 30, 40 40)",
        "POLYGON ((30 10, 40 40, 20 40, 10 20, 30 10))"
      ]','json')
    )
  ) AS geom
)
```

**Result**

```geom
GEOMETRYCOLLECTION (POINT (30 10), LINESTRING (30 10, 10 30, 40 40), POLYGON ((30 10, 40 40, 20 40, 10 20, 30 10)))
```