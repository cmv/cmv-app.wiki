# Viewer configuration file

## esriConfig Section
Set esri config options you may need such as proxy.

## Map Click Mode and Map Options
### Default Map Click Mode
### Map Options
* set initial basemap, initial map center, zoom level, and sliderStyle. See [Map Constructor](https://developers.arcgis.com/javascript/jsapi/map-amd.html#map1) parameters for more information
``` javascript
mapOptions: {
   basemap: 'streets',
   center: [-98, 40],
   zoom: 5,
   sliderStyle: 'small'
}
```


## Operational layers Section

## Widget section
Widgets can have the following properties:
```javascript
{
	include: true, //load this widget definition
	typeype: 'titlePane', //can be: floating, titlePane, map, domNode, invisible
	path: 'gis/dijit/Print', //class file path
	id: 'print', //id for widget must be unique
	title: 'Print', //title for widget, will be used in titlePane and floating types
	open: false, //if titlePane, will be open or closed by default
	position: 5, //if titlePane, the order in the sidebar
	srcNodeRef: 'nodeId', //the dom node id to place the widget in for type domNode
	options: { //options object will be passed into the widget class on creation
		map: true, //if you need a map reference true, if not false
		mapClickMode: true, // if you need the map click mode object
		legendLayerInfos: true, // if you need the legend layer array
		tocLayerInfos: true, // if you need the toc layer array
		editorLayerInfos: true, // if you need the edit layer array
		property: 'value' // any other property:value to pass into widget that you may need
	}
}
```
## Widgets:
### growler
### geocoder
### identify
### basemaps
* mode: set to 'agol' to use [ArcGIS Online Basemaps](http://www.esri.com/software/arcgis/arcgisonline/maps/maps-and-map-layers). set to 'custom' to use non-agol basemaps. If using 'custom' define customBasemaps Object in [Basemaps.js](https://github.com/DavidSpriggs/ConfigurableViewerJSAPI/blob/master/viewer/js/gis/dijit/Basemaps.js)
* basemapsToShow: string name must match id: in customBasemaps Object [Basemaps.js](https://github.com/DavidSpriggs/ConfigurableViewerJSAPI/blob/master/viewer/js/gis/dijit/Basemaps.js)
``` javascript
basemaps: {
   include: true,
   id: 'basemaps',
   type: 'domNode',
   path: 'gis/dijit/Basemaps',
   srcNodeRef: 'basemapsDijit',
   options: {
	map: true,
	mode: 'agol', //must be either 'agol' or 'custom'
	title: 'Basemaps',
	mapStartBasemap: null, //valid options for 'agol' mode: null, 'streets', 'satellite', 'hybrid', 'topo', 'gray', 'oceans', 'national-geographic', 'osm'
	basemapsToShow: ['streets', 'satellite', 'hybrid', 'topo', 'gray', 'oceans', 'national-geographic', 'osm'] //basemaps to show in menu. If 'agol' mode use valid values from above, if 'custom' mode then define in basmaps dijit and refrence by name here
   }
},
```
### scalebar
### locateButton
### overviewMap
### homeButton
### legend
### TOC
### bookmarks
### draw
### measure
### print
### directions
### editor
### streetview