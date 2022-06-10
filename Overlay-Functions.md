## ST_Union
**Description:** Unions the input geometries, merging geometry to produce a result geometry with no overlaps    
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Geometry (WKB)    
**Output:** The spatial union of the two input geometries  

```sql
SELECT ST_AsText(
  ST_Union(
    ST_GeomFromText(
      'POINT(1 2)'
    ), 
    ST_GeomFromText(
      'POINT(-2 3)'
    )
  )
)
```

**Result**
```geom
MULTIPOINT ((-2 3), (1 2))
```

_**Note**    
PostGIS like `ST_Union` aggregating variant is not yet supported_  


## ST_Difference
**Description:** Returns a geometry representing the part of geometry #1 that does not intersect geometry #2     
**Input Argument #1:** Geometry (WKB)  
**Input Argument #2:** Geometry (WKB)    
**Output:** The spatial (non-symmetric) difference between the 2 input geometries 

```sql
SELECT ST_AsText(
  ST_Difference(
    ST_GeomFromText(
      'LINESTRING(50 100, 50 200)'
    ),
    ST_GeomFromText(
      'LINESTRING(50 50, 50 150)'
    )
  )
)
```

**Result**
```geom
LINESTRING (50 150, 50 200)
```
