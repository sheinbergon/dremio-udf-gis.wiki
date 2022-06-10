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