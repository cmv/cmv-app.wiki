# Viewer configuration file

## esriConfig Section
Set esri config options you may need such as proxy.

## Map Click Mode and Map Options
### Default Map Click Mode
---

### Map Options
* set initial basemap, initial map center, zoom level, and sliderStyle. See [Map Constructor](https://developers.arcgis.com/javascript/jsapi/map-amd.html#map1) parameters for more information

#### Example mapOptions using a basemap from AcgGIS On-line:
``` javascript
mapOptions: {
   basemap: 'streets',
   center: [-98, 40],
   zoom: 5,
   sliderStyle: 'small'
}
```
#### Example mapOptions using a custom basemap:
``` javascript
mapOptions: {
   basemap: new Basemap({
        id: 'BaseMap1',
        layers: [new BasemapLayer({
	    url: 'http://ServerName/arcgis/rest/services/BaseMapName/MapServer'
        })]
    }),
    center: new Point({
        x: 6356023.515330248,
        y: 1917313.443425702,
        spatialReference: {
            wkid: 102642
        }
    }),
    zoom: 5,
    sliderStyle: 'small'
}
```

---
## Operational layers Section


---
## Widget section
Widgets can have the following properties:
```javascript
{
    //load this widget definition
	include: true,
	
	//can be: floating, titlePane, map, domNode, invisible
	type: 'titlePane', 

	//class file path
	path: 'gis/dijit/Print',
	
	//id for widget must be unique
	id: 'print',
	
	//title for widget, will be used in titlePane and floating 
	title: 'Print',
	
	//if titlePane, will be open or closed by default
	open: false,
	
	//if titlePane, the order in the sidebar
	position: 5,
	
	//the dom node id to place the widget in for type domNode
	srcNodeRef: 'nodeId',
	
	//options object will be passed into the widget class on creation
	options: {
	
		//if you need a map reference true, if not false
		map: true,
		
		// if you need the map click mode object
		mapClickMode: true,
		
		// if you need the legend layer array
		legendLayerInfos: true,
		
		// if you need the toc layer array
		tocLayerInfos: true, 

		// if you need the edit layer array
		editorLayerInfos: true,
		
		// any other property:value to pass into widget that you may need
		property: 'value'
	}
}
```
## Widgets:

### basemaps
#### Example Config Object to use custom basemaps displayed in the Basemap Gallery

`config/basemap.js`
``` javascript
define([
    'esri/dijit/Basemap',
    'esri/dijit/BasemapLayer'
], function (Basemap, BasemapLayer) {
    return {
        map: true,
        mode: 'custom', //must be either 'agol' or 'custom'
        title: 'Basemaps',
        mapStartBasemap: 'BaseMap1',
        basemapsToShow: ['BaseMap1', 'BaseMap2','BaseMap3'],  //this is the list basemaps to show in the BaseMap Gallery and is defined in basemaps dijit. Reference by name here and must match names in the basemaps dijit
        basemaps: {
            BaseMap1: {
                title: 'My First Basemap', //appears as basemap title in Gallery
                basemap: new Basemap({
                    id: 'BaseMap1',
                    layers: [new BasemapLayer({
                        url: 'http://ServerName/arcgis/rest/services/BaseMapName/MapServer'
                    })]
                })
            },
            BaseMap2: {
                title: 'My Second Basemap', //appears as basemap title in Gallery
                basemap: new Basemap({
                    id: 'BaseMap2',
                    layers: [new BasemapLayer({
                        url: 'http://ServerName/arcgis/rest/services/BaseMapName/MapServer'
                    })]
                })
            },
            BaseMap3: {
                title: 'My Third Basemap', //appears as basemap title in Gallery
                basemap: new Basemap({
                    id: 'BaseMap3',
                    layers: [new BasemapLayer({
                        url: 'http://ServerName/arcgis/rest/services/BaseMapName/MapServer'
                    })]
                })
            }
        }
    };
});
```

---
### bookmarks
#### Example Config Object
``` javascript
bookmarks: {
	include: true,
	id: 'bookmarks',
	type: 'titlePane',
	path: 'gis/dijit/Bookmarks',
	title: 'Bookmarks',
	open: false,
	position: 2,
	options: {
		map: true,
		editable: true
	}
},
```

---
### directions
#### Example Config Object
``` javascript
directions: {
	include: true,
	id: 'directions',
	type: 'titlePane',
	path: 'gis/dijit/Directions',
	title: 'Directions',
	open: false,
	position: 7,
	options: {
		map: true,
		options: {
                        // optimize order checkbox appears for end user after 4 or more stops are created
			routeTaskUrl: 'http://sampleserver3.arcgisonline.com/ArcGIS/rest/services/Network/USA/NAServer/Route',
			routeParams: {
				directionsLanguage: 'en-US',
				directionsLengthUnits: units.MILES
			}
		}
	}
},
```

---
### draw
#### Example Config Object
``` javascript
draw: {
	include: true,
	id: 'draw',
	type: 'titlePane',
	path: 'gis/dijit/Draw',
	title: 'Draw',
	open: false,
	position: 4,
	options: {
		map: true,
		mapClickMode: true
	}
},
```

---
### editor
#### Example Config Object
``` javascript
editor: {
	include: true,
	id: 'editor',
	type: 'titlePane',
	path: 'gis/dijit/Editor',
	title: 'Editor',
	open: false,
	position: 8,
	options: {
		map: true,
		mapClickMode: true,
		editorLayerInfos: true,
		settings: {
			toolbarVisible: true,
			showAttributesOnClick: true,
			enableUndoRedo: true,
			createOptions: {
				polygonDrawTools: ['freehandpolygon', 'autocomplete']
			},
			toolbarOptions: {
				reshapeVisible: true,
				cutVisible: true,
				mergeVisible: true
			}
		}
	}
},
```

---
### find
The Find widget uses the [FindTask] (https://developers.arcgis.com/javascript/jsapi/findtask-amd.html) to search multiple layers in a Map Service.

The search can be conducted on:
* a single field of a single layer
* many fields of a layer
* or on many fields of many layers

#### Example Config Object
``` javascript
find: {
    include: true,
    id: 'find',
    type: 'titlePane',
    path: 'gis/dijit/Find',
    title: 'Search',
    open: false,
    position: 0,
    options: {
        map: true,
        queries: [
            {
                description: 'Find A Public Safety Location By Name',
                url: 'http://sampleserver1.arcgisonline.com/ArcGIS/rest/services/PublicSafety/PublicSafetyOperationalLayers/MapServer',
                layerIds: [1,2,3,4,5,6,7],
                searchFields: ['FDNAME, PDNAME', 'NAME', 'RESNAME'],
                minChars: 2
           },
           {
                description: 'Find Incident By Code/Description',
                url: 'http://sampleserver1.arcgisonline.com/ArcGIS/rest/services/PublicSafety/PublicSafetyOperationalLayers/MapServer',
                layerIds: [15,17,18],
                searchFields: ['FCODE','DESCRIPTION'],
                minChars: 4
            }
        ]
    }
},
```
#### Config Options
The following options can be passed to the widget:
* queries _(required)_ - an array of search queries that the widget will display . If only one query is in the array, no drop-down list of queries will be displayed. Each query has the following
``` javascript
{
    // A description for the query that would appear in the drop-down list of available queries
    description: 'Find A Public Safety Location By Name',
    
    // URL to the ArcGIS Server REST resource that represents a map service. _(required)_
    url: 'http://sampleserver1.arcgisonline.com/ArcGIS/rest/services/PublicSafety/PublicSafetyOperationalLayers/MapServer',
    
    //The layers to perform the find operation on. _(required)_
    layerIds: [1,2,3,4,5,6,7],
    
    // The names of the fields of a layer to search. _(required)_
    searchFields: ['FDNAME, PDNAME', 'NAME', 'RESNAME'],
    
    // minimum number of characters that the user must enter before the search is performed _(optional)_
    minChars: 2,

    // Whether to show the resulting features in a grid in the sidebar. _(optional)_ default is true
    hideGrid: true
},
```

* outputSpatialReference _(optional)_ - the Spatial Reference WKID that your application is expecting the features to be returned in. default is 4326
``` javascript
outputSpatialReference: 4326,
```
* symbols _(optional)_ - the symbology used to render the features on the map. If no symbololgy is provided in the configuration, the default symbology for that feature type is used. The default symbology for points, polylines and polygons is:
``` javascript
symbols: {
    point: {
        type: 'esriSMS',
        style: 'esriSMSCircle',
        size: 25,
        color: [0, 255, 255, 255],
        angle: 0,
        xoffset: 0,
        yoffset: 0,
        outline: {
            type: 'esriSLS',
            style: 'esriSLSSolid',
            color: [0, 0, 0, 255],
            width: 2
        }
    },
    polyline: {
        type: 'esriSLS',
        style: 'esriSLSSolid',
        color: [0, 0, 255, 255],
        width: 3
    },
    polygon: {
        type: 'esriSFS',
        style: 'esriSFSSolid',
        color: [0, 255, 255, 32],
        outline: {
            type: 'esriSLS',
            style: 'esriSLSSolid',
            color: [0, 255, 255, 255],
            width: 3
        }
    }
},
```

---
### geocoder
#### Example Config Object
``` javascript
geocoder: {
	include: true,
	id: 'geocoder',
	type: 'domNode',
	path: 'esri/dijit/Geocoder',
	srcNodeRef: 'geocodeDijit',
	options: {
		map: true,
		autoComplete: true
	}
},
```

---
### growler
#### Example Config Object
``` javascript
growler: {
	include: true,
	id: 'growler',
	type: 'domNode',
	path: 'gis/dijit/Growler',
	srcNodeRef: 'growlerDijit',
	options: {}
},
```

---
### homeButton
#### Example Config Object
``` javascript
homeButton: {
	include: true,
	id: 'homeButton',
	type: 'domNode',
	path: 'esri/dijit/HomeButton',
	srcNodeRef: 'homeButton',
	options: {
		map: true,
		extent: new Extent({
			xmin: -180,
			ymin: -85,
			xmax: 180,
			ymax: 85,
			spatialReference: {
				wkid: 4326
			}
		})
	}
},
```

---
### identify
#### Example Config Object
``` javascript
identify: {
	include: true,
	id: 'identify',
	type: 'invisible',
	path: 'gis/dijit/identify',
	options: {
		map: true,
		mapClickMode: true,
		identifyTolerance: 5
	}
},
```

---
### legend
#### Example Config Object
``` javascript
legend: {
	include: true,
	id: 'legend',
	type: 'titlePane',
	path: 'esri/dijit/Legend',
	title: 'Legend',
	open: false,
	position: 0,
	options: {
		map: true,
		legendLayerInfos: true
	}
},
```

---
### locateButton
#### Example Config Object
``` javascript
locateButton: {
	include: true,
	id: 'locateButton',
	type: 'domNode',
	path: 'gis/dijit/LocateButton',
	srcNodeRef: 'locateButton',
	options: {
		map: true,
		highlightLocation: true,
		useTracking: true,
		geolocationOptions: {
			maximumAge: 0,
			timeout: 15000,
			enableHighAccuracy: true
		}
	}
},
```

---
### measure
#### Example Config Object
``` javascript
measure: {
	include: true,
	id: 'measurement',
	type: 'titlePane',
	path: 'gis/dijit/Measurement',
	title: 'Measurement',
	open: false,
	position: 5,
	options: {
		map: true,
		mapClickMode: true,
		defaultAreaUnit: units.SQUARE_MILES,
		defaultLengthUnit: units.MILES
	}
},
```

---
### overviewMap
#### Example Config Object
``` javascript
overviewMap: {
	include: true,
	id: 'overviewMap',
	type: 'map',
	path: 'esri/dijit/OverviewMap',
	options: {
		map: true,
		attachTo: 'bottom-right',
		color: '#0000CC',
		height: 100,
		width: 125,
		opacity: 0.30,
		visible: false
	}
},
```

---
### print
#### Example Config Object
``` javascript
print: {
	include: true,
	id: 'print',
	type: 'titlePane',
	path: 'gis/dijit/Print',
	title: 'Print',
	open: false,
	position: 6,
	options: {
		map: true,
		printTaskURL: 'http://sampleserver6.arcgisonline.com/arcgis/rest/services/Utilities/PrintingTools/GPServer/Export%20Web%20Map%20Task',
		copyrightText: 'Copyright 2014',
		authorText: 'Me',
		defaultTitle: 'Viewer Map',
		defaultFormat: 'PDF',
		defaultLayout: 'Letter ANSI A Landscape'
	}
},
```

---
### scalebar
#### Example Config Object
``` javascript
scalebar: {
	include: true,
	id: 'scalebar',
	type: 'map',
	path: 'esri/dijit/Scalebar',
	options: {
		map: true,
		attachTo: 'bottom-left',
		scalebarStyle: 'line',
		scalebarUnit: 'dual'
	}
},
```

---
### streetview
#### Example Config Object
``` javascript
streetview: {
	include: true,
	id: 'streetview',
	type: 'floating',
	path: 'gis/dijit/StreetView',
	title: 'Google Street View',
	options: {
		map: true,
		mapClickMode: true,
		openOnStartup: true
	}
}
```

---
### TOC
#### Example Config Object
``` javascript
TOC: {
	include: true,
	id: 'toc',
	type: 'titlePane',
	path: 'gis/dijit/TOC',
	title: 'Layers',
	open: false,
	position: 1,
	options: {
		map: true,
		tocLayerInfos: true
	}
},
```
---