#### Example layer to query
``` javascript
{
   // description value will appear in the drop-down list and sets the url used to query the map service
   description: 'Electric',
   url: 'http://ServerName/arcgis/rest/services/MapServiceName/MapServer',
   // layerIds are the intger values of each layer in the rest service of the map service you want to query   
   layerIds: [0,1,2,3,4,5,6],
   // fields in layerIds above to search upon
   searchFields: ['OWNER', 'BILLINGGROUP', 'INSTALL_NUM', 'POLENUMBER', 'STREETADDRESS', 'DEVICEID'],
   // minimum number of characters the user is required to enter before the Find widget will start the search
   minChars: 2
}
```