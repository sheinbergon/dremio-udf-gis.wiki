**Dremio UDF GIS Extensions**

Here you can find the ongoing effort to document this library's supported GIS functionality.  
In the sidebar (or down below), you can find different functions organized under sections/topics,  
similar to those found in PostGIS' [reference](https://postgis.net/docs/reference.html) documentation.  

- [Bounding Box Functions](https://github.com/sheinbergon/dremio-udf-gis/wiki/Bounding-Box-Functions)  
  - [ST_XMax](https://github.com/sheinbergon/dremio-udf-gis/wiki/Bounding-Box-Functions#st_xmax)  
  - [ST_XMin](https://github.com/sheinbergon/dremio-udf-gis/wiki/Bounding-Box-Functions#st_xmin)  
  - [ST_YMax](https://github.com/sheinbergon/dremio-udf-gis/wiki/Bounding-Box-Functions#st_ymax)  
  - [ST_YMin](https://github.com/sheinbergon/dremio-udf-gis/wiki/Bounding-Box-Functions#st_ymin)  

- [Geometry Accessors](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors)  
  - [ST_X](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_x)  
  - [ST_Y](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_y)  
  - [ST_IsSimple](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_issimple)  
  - [ST_IsClosed](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_isclosed)  
  - [ST_IsCollection](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_iscollection)  
  - [ST_IsEmpty](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_isempty)  
  - [ST_Envelope](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_envelope)  
  - [ST_GeometryN](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_geometryn) 
  - [ST_NumGeometries](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Accessors#st_numgeometries)   

- [Geometry Validation](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Validation)  
  - [ST_IsValid](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Validation#st_isvalid)  
  - [ST_IsValidReason](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Validation#st_isvalidreason)  
  - [ST_MakeValid](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Validation#st_makevalid)  

- [Geometry Contructors](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Contructors)
  - [ST_Point](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Contructors#st_point)
  - [ST_Collect](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Contructors#st_collect)

- [Geometry Input](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Input)  
  - [ST_GeomFromText](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Input#st_geomfromtext) 
  - [ST_GeomFromEWKT](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Input#st_geomfromewkt)   
  - [ST_GeomFromWKB](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Input#st_geomfromwkb)  
  - [ST_GeomFromEWKB](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Input#st_geomfromewkb)   
  - [FROM_HEX](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Input#from_hex)  

- [Geometry Output](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Output)  
  - [ST_AsText](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Output#st_astext) 
  - [ST_AsEWKT](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Output#st_asewkt)  
  - [ST_AsBinary](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Output#st_asbinary)  
  - [ST_AsEWKB](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Output#st_asewkb)   
  - [ST_AsGeoJson](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Output#st_asgeojson)  

- [Geometry Processing](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Processing)  
  - [ST_Buffer](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Processing#st_buffer)  
  - [ST_Simplify](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Processing#st_simplify)  
  - [ST_Centroid](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Processing#st_centroid)  
  - [ST_ConvexHull](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Processing#st_convexhull)
  - [ST_ConcaveHull](https://github.com/sheinbergon/dremio-udf-gis/wiki/Geometry-Processing#st_concavehull)    

- [Measurement Functions](https://github.com/sheinbergon/dremio-udf-gis/wiki/Measurement-Functions)  
  - [ST_Area](https://github.com/sheinbergon/dremio-udf-gis/wiki/Measurement-Functions#st_area)  
  - [ST_Length](https://github.com/sheinbergon/dremio-udf-gis/wiki/Measurement-Functions#st_length)  
  - [ST_Perimeter](https://github.com/sheinbergon/dremio-udf-gis/wiki/Measurement-Functions#st_perimeter)  
  - [ST_Angle](https://github.com/sheinbergon/dremio-udf-gis/wiki/Measurement-Functions#st_angle)  
  - [ST_Azimuth](https://github.com/sheinbergon/dremio-udf-gis/wiki/Measurement-Functions#st_azimuth)  

- [Overlay Functions](https://github.com/sheinbergon/dremio-udf-gis/wiki/Overlay-Functions)  
  - [ST_Union](https://github.com/sheinbergon/dremio-udf-gis/wiki/Overlay-Functions#st_union) 
  - [ST_Difference](https://github.com/sheinbergon/dremio-udf-gis/wiki/Overlay-Functions#st_difference)
  - [ST_SymDifference](https://github.com/sheinbergon/dremio-udf-gis/wiki/Overlay-Functions#st_symdifference)
  - [ST_Intersection](https://github.com/sheinbergon/dremio-udf-gis/wiki/Overlay-Functions#st_intersection)      

- [Spatial Reference System Functions](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Reference-System-Functions)  
  - [ST_Transform](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Reference-System-Functions#st_transform)  

- [Spatial Relationship](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship)  
  - [ST_Equals](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_equals)  
  - [ST_Within](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_within)  
  - [ST_Touches](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_touches)  
  - [ST_Overlaps](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_overlaps)
  - [ST_Intersects](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_intersects)  
  - [ST_Crosses](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_crosses)  
  - [ST_DWithin](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_dwithin)  
  - [ST_Disjoint](https://github.com/sheinbergon/dremio-udf-gis/wiki/Spatial-Relationship#st_disjoint)  


_**Note**_:  

Not all of the supported functions are currently documented.  
If you don't find your desired GIS function(s), it's best to also look inside the source code.  

(the `main` branch will always hold the fullest, most recent functionality) 

**_Contributions/corrections are welcomed!_**