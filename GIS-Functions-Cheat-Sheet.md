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