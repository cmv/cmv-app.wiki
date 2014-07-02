##Overview 
This application has been designed with the the goal of allowing users to configure widgets without having to write code. Programmers can add new configurable widgets, by following the rules required to fit in to the viewer framework. Knowledge of ESRI's JavaScript API and dojo are required. 
###Summary of Steps 
1. Add widget definition to `config.cs`
2. Create new widget `/gis/dijit/MyWidget.js`
3. Create any dependent widget folders (optional) in `/gis/dijit/MyWidget` (templates, css and images)

##Widget Configuration
All widgets are configured in config.js. The widget includes [inherited properties](https://github.com/DavidSpriggs/ConfigurableViewerJSAPI/wiki/The-config.js-file#widget-section) as well as your widget specific properties. 

##Widget Definition
Create your widget in the folder `/gis/dijit` as _MyWidget.js_

Refer to existing widgets to help you build your new widget. The minimum code required is as follows.

    define([
        "dojo/_base/declare",
        "dijit/_WidgetBase",
        "dijit/_TemplatedMixin",
        "dojo/text!./templates/MyWidget.html"
	], function(declare, _WidgetBase, _TemplatedMixin, template) {
	 
        return declare([_WidgetBase, _TemplatedMixin], {
            templateString: template
        });
    });

##Useful Resources
These links are helpful for those unfamiliar with dijits.
* [Creating Custom Widgets](http://dojotoolkit.org/documentation/tutorials/1.8/recipes/custom_widget/)
* [Creating templated widgets](http://dojotoolkit.org/documentation/tutorials/1.8/templated/)