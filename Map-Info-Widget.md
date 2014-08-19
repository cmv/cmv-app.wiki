Map Info is a simple widget for displaying mouse coordinates. Optionally map scale and zoom level can also be displayed.

Note: currently only supports geographic and web mercator.

###HTML
CMV includes a dom node for the widget in `mapOverlay.html`:
```html
<div style="position:absolute;bottom:0;left:0;z-index:40;">
    <div id="mapInfoDijit">
    </div>
</div>
```

###Config
In `viewer/config.js`:
```javascript
mapInfo: {
	include: true,
	id: 'mapInfo',
	type: 'domNode',
	path: 'gis/dijit/MapInfo',
	srcNodeRef: 'mapInfoDijit',
	options: {
		map: true, //required
		coordFormat: 'dms', //'map', 'dec' or 'dms'
		unitScale: 6, //coord decimal places (2)(affects seconds in 'dms' format)
		showScale: true, //show map scale (false)
		showZoom: false, //show zoom level (false)
		zoomLabel: 'Z', //label for zoom level ('Z')
		minWidth: 286 //minimum width in pixels of widget (0)(when 0 widget fits content)
	}
}
```

###CSS
