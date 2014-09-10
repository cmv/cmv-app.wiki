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
### Modify Default "Find Exact Matches Only" Checkbox Value
If you do not want the box checked by default to find exact matches then edit the file located in `viewer/js/gis/dijit/Find/templates/Find.html` 
from

``` html
<input type="checkbox" checked data-dojo-attach-point="containsSearchText" data-dojo-type="dijit.form.CheckBox" data-dojo-props="class:'containsCheck'"/>
```
to
``` html
<input type="checkbox" data-dojo-attach-point="containsSearchText" data-dojo-type="dijit.form.CheckBox" data-dojo-props="class:'containsCheck'"/>
```

Notice the value `checked` was removed in the template following `<input type="checkbox"`.