## ST_Point

**Description:** Returns an Point with the given `X` and `Y` coordinate values.  
**Input Argument #1:** Coordinate X value (Double)  
**Input Argument #2:** Coordinate Y value (Double)  
**Output:** A `POINT` instance matching the given `XY` coordinate values (WKB)  

```sql
SELECT ST_AsText(ST_Point(-71.104, 42.315))

```
**Result**

```geom
POINT(-71.104, 42.315)
```