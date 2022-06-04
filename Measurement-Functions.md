## ST_Area

**Description:** returns `true` if the the first input geometry is "spatially within" the second one, otherwise `false`  
**Input Argument #1:** Geometry (WKB)  
**Output:** Double ( The calculated area )  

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



```sql
```

## ST_Length

**Description:** returns `true` if the the first input geometry is "spatially within" the second one, otherwise `false`  
**Input Argument #1:** Geometry (WKB)  
**Output:** Double ( The calculated area )  

```sql
SELECT ST_Length(
    ST_Transform(
        ST_GeomFromText(
            'LineString (-102.37139138506360325 35.87124792259123041, -101.99697242983519629 35.85439029202107974, -101.7265587399479756 36.0059798203529553)',
            4326
        ),32614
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