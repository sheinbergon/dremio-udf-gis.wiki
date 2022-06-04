## ST_Area

```sql
SELECT ST_Area(
    ST_Transform(
        ST_GeomFromText(
            'POLYGON((743238 2967416,743238 2967450,743265 2967450,743265.625 2967416,743238 2967416))',
            2249
        ),3857
    )
)
```

## ST_Length