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