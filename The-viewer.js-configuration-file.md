# Viewer configuration file

## esriConfig Section
Set esri config options you may need such as proxy.

## Map Click Mode and Map Options
### Default Map Click Mode
---

### Map Options
* set initial basemap, initial map center, zoom level, and sliderStyle. See [Map Constructor](https://developers.arcgis.com/javascript/jsapi/map-amd.html#map1) parameters for more information. 

#### Example mapOptions using a basemap from ArcGIS Online:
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
        id: 'basemap1',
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
Layers to load on top of the basemap. See [Class: Layer] (https://developers.arcgis.com/javascript/jsapi/layer-amd.html) for more information on types of layers and [Layer options] (https://developers.arcgis.com/javascript/jsapi/layer-amd.html#layer1).

---
## Widget section
Widgets can have the following properties:
```javascript
{
    //load this widget definition
	include: true,
	
	//can be: floating, titlePane, map, domNode, invisible
	type: 'titlePane',
       // titlePane type can undock from sidebar allowing user to position widget within browser 
        canFloat: true

	//class file path to the widget
	path: 'gis/dijit/Print',
	
	//id for widget must be unique
	id: 'print',
	
	//title for widget, will be used in titlePane and floating 
	title: 'Print',
	
	//if titlePane, will be open or closed by default
	open: false,
	
	//if titlePane type, the order in the sidebar when application is first opened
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
    'esri/layers/osm'
], function (Basemap, BasemapLayer, osm) {
    return {
        map: true,
        mode: 'custom', //must be either 'agol' or 'custom'
        title: 'Basemaps',
        // use this as the start basemap when application first opens
        mapStartBasemap: 'BaseMap1',
        //this is the list of basemaps to show in the BaseMap Gallery.
        basemapsToShow: ['BaseMap1', 'BaseMap2','BaseMap3'],  
        basemaps: {
            BaseMap1: {
                title: 'My First Basemap', //appears as basemap title in Gallery
                basemap: new Basemap({
                    id: 'basemap1',
                    layers: [new BasemapLayer({
                        url: 'http://ServerName/arcgis/rest/services/BaseMapName/MapServer'
                    })]
                })
            },
            BaseMap2: {
                title: 'My Second Basemap', //appears as basemap title in Gallery
                basemap: new Basemap({
                    id: 'basemap2',
                    layers: [new BasemapLayer({
                        url: 'http://ServerName/arcgis/rest/services/BaseMapName/MapServer'
                    })]
                })
            },
            BaseMap3: {
                title: 'My Third Basemap', //appears as basemap title in Gallery
                basemap: new Basemap({
                    id: 'basemap3',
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
Predefined list can of bookmarks can appear in the widget or user can add own bookmarks.
Modify `\config\bookmark.js` to create predefined list for user.
---
### directions
Optimize order checkbox appears for end user after 4 or more stops are created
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
                        routeTaskUrl: http://sampleserver3.arcgisonline.com/ArcGIS/rest/services/Network/USA/NAServer/Route',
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
The search can be conducted on:
* a single field of a single layer
* many fields of a layer
* or on many fields of many layers

Modify `\config\find.js` to query layers.
#### Example layer to query
``` javascript
{
   // description value will appear in the drop-down list and sets the url used to query the map service
   description: 'Electric',
   url: 'http://ServerName/arcgis/rest/services/MapServiceName/MapServer',
   // layerIds are the layers in the map service you want to query   
   layerIds: [0,1,2,3,4,5,6],
   // fields in layerIds to search upon
   searchFields: ['OWNER', 'BILLINGGROUP', 'INSTALL_NUM', 'POLENUMBER', 'STREETADDRESS', 'DEVICEID'],
   // minimum number of characters the user is required to enter before Find widget will search
   minChars: 2
}
```
---
### geocoder
You can use the default ArcGIS [Class : Geocoder] (https://developers.arcgis.com/javascript/jsapi/geocoder-amd.html) or a custom geocoder
#### Example Config Object for default Geocoder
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
#### Example Config Object for custom Geocoder
``` javascript
geocoder: {
   include: true,
   id: 'geocoder',
   type: 'domNode',
   path: 'esri/dijit/Geocoder',
   srcNodeRef: 'geocodeDijit',
   options: {
      map: true,
      arcgisGeocoder: false,
      autoComplete: true,
      zoomScale: 1000,
      geocoders: [{ 
        url: 'http://ServerName/arcgis/rest/services/GeocoderName/GeocodeServer',
        name: 'GeocoderName'
      }]
   }
}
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
Modify `\config\identify.js' if you want a utilize [PopupTemplate] (https://developers.arcgis.com/javascript/jsapi/popuptemplate-amd.html)
#### Example Config Object
``` javascript
identify: {
   include: true,
   id: 'identify',
   type: 'invisible',
   path: 'gis/dijit/Identify',
   options: 'config/identify'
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
Centers map to user's location. Can suppress GPS data that can appear in a [InfoTemplate] (https://developers.arcgis.com/javascript/jsapi/infotemplate-amd.html)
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
      // show GPS data in a InfoTemplate
      publishGPSPosition: true,
      highlightLocation: true,
      // move map when new GPS location is obtained
      useTracking: true,
      geolocationOptions: {
         maximumAge: 0,
         timeout: 15000,
         enableHighAccuracy: true
      }
   }
}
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
               // location overview map will appear on Map object 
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
See [Class : Scalebar] (https://developers.arcgis.com/javascript/jsapi/scalebar-amd.html) for parameters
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