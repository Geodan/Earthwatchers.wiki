Welcome to the Earthwatchers wiki!

# Conversion tools

## TopoJSON

TopoJSON - conversion from shape to TopoJSON

https://github.com/mbostock/topojson/wiki/Command-Line-Reference

topojson -o output.topojson input.shp -p


## GDAL

ogr2ogr - conversion from shape to GeoJSON

ogr2ogr -f GeoJSON satelliteimages.geojson satelliteimages.shp
