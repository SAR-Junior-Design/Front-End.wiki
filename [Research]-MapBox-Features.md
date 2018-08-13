# MapBox Features

## Add polygons

With vue2leaflet, LPolygon, LPolyLine, and LCircleMarker components exist and by passing an array or coordinates in a component's v-for, we can dynamically alter coordinates (deleting vertices and polygons), which update on map nicely.

![](https://github.com/adeliyianni3/poc_leaflet_map/blob/master/images/polygonExample.png)

## Add Button Overlay

Vuetify components can overlay map with no problem

![](https://github.com/adeliyianni3/poc_leaflet_map/blob/master/images/buttonExample.png)

## Loading in GeoJSON

Polygons can be loaded in from a GeoJSON with vue2Leaflet geojson component, or by replacing coordinates given to component with the coordinates in the json.

![](https://github.com/adeliyianni3/poc_leaflet_map/blob/master/images/geoJsonExample.png)

`Note: In the above image, on a button click a polygon was generated from a GeoJSON`

## Missing Features

Can't drag any paths (only markers). Will look into plugin leaflet-path-drag and see if I can get something to work

### Example Repo

https://github.com/adeliyianni3/poc_leaflet_map