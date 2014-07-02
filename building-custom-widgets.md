##Overview 
This application has been designed with the the goal of allowing users to configure widgets without having to write code. Programmers can add new configurable widgets, by following the rules required to fit in to the viewer framework. Knowledge of ESRI's JavaScript API and dojo are required. 
###Summary of Steps 
1. Add widget definition to `config.cs`
2. Add initialization to `controller.js` (widget loader)
3. Create new widget `/gis/dijit/MyWidget.js`
4. Create any dependent widget folders (optional) in `/gis/dijit/MyWidget` (templates, css and images)
##Widget Configuration
All widgets are configured in config.js. The widget includes inherited parameters as well as your widget specific 'options'.  