This file comes with the standard Esri basemaps already configured to work with the application. Should you want to use your own custom basemaps or mash them up with Esri basemaps there are a couple of ways to do this.

### Getting Started with custom basemaps
1. At line 9 change mode from 'agol' to 'custom' `mode: 'custom',`

2. At line 21 add ``` /* ``` just before streets should look like this ``` /*streets: { ```

3. At line 44 add ``` */ ``` just after the curly brace, should look like this ``` }*/ ```

4. Everything between streets should now appear as a comment block.

###  Implementing your custom basemaps
1. Uncomment the section of code for custom basemaps

 a) At line 47 delete ``` /* ```

 b) At line 95 delete ``` */ ```

2. Now you can simply replace url's and begin testing. Although before you begin deleting anything look over the examples that come with the template.

 a) **streets** - This example uses a single url. Also notice this name matches a string in the      **basemapToShow** array on line 15. This is important because the name given to the function must correspond to a name in the array. For example;

```javascript
streets: {
                title: 'Streets',
                basemap: new Basemap({
                    id: 'streets',
                    layers: [new BasemapLayer({
                        url: 'http://services.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer'
                    })]
                })
            },
```

**Note:** If you were to change the function name from **streets** to **streetscustom** then you would also need to add or change the name in the **basemapsToShow** array to match the name of your function.

### What Options Do You Have?
1. In an effort to not duplicate documentation it is strongly recommended you become familiar with the ArcGIS API for Javascript.

2. To understand the different parameters or options available to you, for further customizing your basemaps please refer to  the [ArcGIS API for Javascript -- BasemapLayer](https://developers.arcgis.com/javascript/jsapi/basemaplayer-amd.html).