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