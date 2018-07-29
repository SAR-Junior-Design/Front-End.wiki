# Front-End Map Migration


## Mapping software options for front-end

|Name|Language|Polygons|Browser or Mobile|Satellite|Compatible Data Source|Vue Compatible|
|---|---|---|---|---|---|---|
|Leaflet|Javascript|Leaflet draw|B/M|Yes|<ul><li>OpenStreetMap</li><li>MapBox</li><li>Bing</li><li>Esri ArcGIS</li><li>MapQuest</li><li>HereMaps</li><li>DigitalGlobe Maps</li></ul>|Vue2Leaflet|
|Polymaps|Javascript|Features.element|B|Yes|<ul><li>OpenStreetMap</li><li>Bing</li></ul>|Unknown|
|ModestMaps|Javascript|HTML Canvas|B/M|Yes|<ul><li>OpenStreetMap</li><li>MapBox</li></ul>|Unknown|
|OpenLayers|Javascript|Draw feature|B/M|Yes|<ul><li>DigitalGlobe Maps</li><li>Bing</li><li>ArcGIS MapService</li><li>OpenStreetMap</li><li>MapGuide</li><li>MapServer</li><li>OpenGIS WMS</li></ul>|Unknown|
|Cesium|Javascript|Cesium.GeometryInstance|B|Yes|<ul><li>Bing</li><li>ArcGIS MapService</li><li>Cesium Terrain</li><li>Mapbox</li></ul>|Unknown|
|CartoWeb|PHP5|Polygon|B|Yes|MapServer|Unknown|
|ArcGIS API|JavaScript|GraphicsLayer|B|Yes|DigitalGlobe Maps|Unknown|
|Collective.geo|<ul><li>JavaScript</li><li>Python</li></ul>|IGeoFeatureStyle|B|Yes|<ul><li>MapServer</li><li>Plone CMS</li></ul>|Unknown|
|Dbox|<ul><li>JavaScript</li><li>DHTML</li></ul>|MapServer has Polygons|B|Yes|MapServer|Unknown|
|Mapbox.js|JavaScript|Features|B/M|Yes|Mapbox|(See Leaflet)|
|Dracones|<ul><li>PHP</li><li>Python</li></ul>|DLayer|B|Yes|<ul><li>OpenGIS WMS</li><li>MapServer</li></ul>|Unknown|
|Fusion|PHP|MapServer has Polygons|B|Yes|<ul><li>MapServer</li><li>MapGuide</li></ul>|Unknown|
|GeoExt|JavaScript|FeatureRenderer|B|Yes|(See OpenLayers)|Unknown|
|GeoMOOSE|<ul><li>JavaScript</li><li>PHP</li></ul>|Polygon|B|Yes|(See OpenLayers)|Unknown|
|TileMill|CSS|Styling Polygon|B|Yes|Mapnik|Unknown|
|Heron MC|Javascript|Vector Styler Layer|B|Yes|(see GeoExt)|Unknown|
|HSLayers|Javascript|Polygon|B|Yes|(See OpenLayers)|Unknown|
|i3geo (BR)|<ul><li>Javascript</li><li>PHP</li></ul>|MapServer has Polygons|B|Yes|MapServer|Unknown|
|MapFish|<ul><li>Javascript</li><li>Python</li></ul>|VectorStyles|B|Yes|OpenGIS WMS|Unknown|
|p.mapper|<ul><li>Javascript</li><li>PHP</li></ul>|Polygon Plugin|B|Yes|<ul><li>Bing</li><li>OpenStreetMap</li></ul>|Unknown|

## Data providers

|Data Providers|Price Plans|What you get|License|
|---|---|---|---|
|OpenStreetMap|Free|API Access|Attribute and Share-alike|
|MapBox|<ul><li>Free</li><li>$500 per month</li></ul>|<ul><li>50,000 views/mo + $0.50 per 1,000 views/mo</li><li>web app is private or paid for</li></ul>|   |
|Bing|Request a quote|   |   |
|Esri ArcGIS|<ul><li>$100 per year/user</li><li>Request a quote for 100+ users</li><li>$100 per year/user</li></ul>|   |   |
|MapQuest|<ul><li>Free</li><li>$200</li><li>$400</li><li>$800</li><li>Request a quote if Enterprise</li></ul>|<ul><li>15,000 per mo</li><li>75,000 per mo</li><li>200,000 per mo</li><li>500,000 per mo</li><li>500,000+ per mo</li></ul>|   |
|HereMaps|<ul><li>$200</li><li>$350</li><li>$500</li><li>Request quote</li></ul>|<ul><li>50,000 per mo</li><li>100,000 per mo</li><li>150,000 per mo</li><li>150,000+ per mo</li></ul>|   |
|FourSquare|<ul><li>$600 Startup</li><li>Request a quote if Enterprise</li></ul>|   |   |
|DigitalGlobe Maps|<ul><li>$79</li><li>$600</li><li>Request a quote if Enterprise</li></ul>|<ul><li>100,000 per mo public app</li><li>250,000 per mo commercial app</li><li>250,000+ per mo commercial app</li></ul>|   |
|MapServer|Free|   |MIT|
|ArcGIS MapService|<ul><li>$0</li><li>$1,500 - $4,300 per year</li></ul>|<ul><li>Basic (access to api)</li><li>additional tools</li><ul>|   |
|Cesium|<ul><li>$149</li><li>$500</li><li>Request a quote if Enterprise</li></ul>|<ul><li>Storage (GB) 50, World Imagery Sessions / month 5,000, Data Streaming (GB / month) 150, Geocodes / month 50,000"</li><li>Storage (GB) 250, World Imagery Sessions / month 10,000, Data Streaming (GB / month) 500, Geocodes / month 50,000</li><li>Unlimited</li></ul>|   |
|Open GIS WMS|   |   |Open source|
|MapGuide|   |   |LGPL|
 
# Conclusion
We should narrow done our options before testing for Vue.js compatibility.