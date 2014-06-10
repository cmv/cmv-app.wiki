# Viewer configuration file

## esriConfig Section
Set and esri confog options you may need such as proxy.

## Map click mode and map options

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