<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Projects](#projects)
  - [Theme](#theme)
  - [Plugins](#plugins)
    - [Cordova](#cordova)
    - [Fieldtrip](#fieldtrip)
  - [Templates](#templates)
    - [Add New Button](#add-new-button)
    - [Add Header Button](#add-header-button)
    - [Add New Footer Tab](#add-new-footer-tab)
    - [Removing Elements](#removing-elements)
    - [Generate HTML](#generate-html)
  - [Examples](#examples)
- [Fieldtrip Open Plugins](#fieldtrip-open-plugins)
  - [Core Plugins](#core-plugins)
  - [Adding bespoke plugins](#adding-bespoke-plugins)
    - [javascript](#javascript)
    - [templates](#templates)
      - [settings](#settings)
    - [stylesheet](#stylesheet)
  - [Release instructions](#release-instructions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Projects

A project is instance of fieldtrip open. It contains a theme and a list of plugins it wishes to enable.

## Theme ###

A fieldtrip theme contains two stylesheets:

* A jQuery Mobile theme, preferably create by [ThemeRoller](http://themeroller.jquerymobile.com/?ver=1.3.2). The stylesheet will be found at: theme/css/jqm-style.css. It is important to use the correct version and copy the images in the download zip file to theme/css/images/.
* A stylesheet for overriding the [core stylesheet](https://github.com/edina/fieldtrip-open/blob/master/src/www/css/style.css). It will be found at: theme/css/style.css

## Plugins

The json file theme/project.json will define a list of plugins the project wishes to enable. The following is an example:

```
{
    ...
    "plugins": {
        "cordova": [
            "org.apache.cordova.camera@0.2.7",
            "org.apache.cordova.console@0.2.7",
            "org.apache.cordova.device@0.2.8",
            "org.apache.cordova.file@1.0.0",
            "org.apache.cordova.file-transfer@0.4.1",
            "org.apache.cordova.geolocation@0.3.6",
            "org.apache.cordova.inappbrowser@0.3.1",
            "org.apache.cordova.media@0.2.8",
            "org.apache.cordova.media-capture@0.2.7"
        ],
        "fieldtrip": {
            "offline-maps": "0.0.1",
            "sync", "git@github.com:edina/fieldtrip-sync.git",
            "gps-tracking": "git@github.com:edina/fieldtrip-gps-tracking.git -b mybranch"
        }
    }
}
```

### Cordova

[Cordova plugins documentation](http://cordova.apache.org/docs/en/3.3.0/guide_hybrid_plugins_index.md.html#Plugin%20Development%20Guide_native_interfaces)

### Fieldtrip

* offline-maps: will use the release tagged 0.0.1.
* sync: will use the master branch of the plugin found at the defined git repository.
* gps-tracking: will use the mybranch branch of the defined git repository.

For details on fieldtrip plugin development see [plugin development documentation](PLUGINS.md).

## Templates

All HTML in fieldtrip open is [templated](https://github.com/edina/fieldtrip-open/tree/master/src/templates) with the core providing bare bone templates and data json files as a starting point for a project. In addition, plugins can also provide templates and default data files for new pages that they wish to introduce to the app. It is the role of the project to provide the content of the main landing pages that diverge from the default layout.

### Add New Button

A project can add a new button to the _Home_ page by adding an index.json to src/templates. The following json object adds a _Saved_ button that will open saved-maps.html when clicked:

```
{
    "body": {
        "section1": {
            "items": {
                "item2": {
                    "div": {"class": "ui-block-b"},
                    "a": {"href": "saved-maps.html"},
                    "img": {"src": "css/images/saved.png", "alt": "Save Map"},
                    "title": "Saved"
                }
            }
        }
    }
}
```

* section1: refers to the _Maps_ section of the _Home_ page
* item2: is the id of the button and should be unique if the button is new or the same if replacing an existing button
* ui-block-b: places the button in the second column of the section, see [JQM Grid Layout docs](http://api.jquerymobile.com/grid-layout/#Grid%20Layout)

A project can add a new button to the _Capture_ page by adding an capture.json in src/templates.

### Add Header Button

A project or plugin can add a new button to the main header of the app by adding the following to the page json file where it should appear:

```
{
    "header": {
        "buttons" : {
            "exit": {
                "id": "home-exit",
                "data-role": "button",
                "data-inline": "true",
                "data-transition": "none",
                "value": "Exit"
            }
        }
    }
    ...
}
```

### Add New Footer Tab

A project can add a new footer new tab, and landing page for the tab, by providing a footer.json in src/templates. The following json object adds a _Download_ tab that will open download.html when clicked:

```
{
    "download": {
        "name": "Download",
        "href": "download.html",
        "class": "download-button",
        "data-icon": "custom"
    }
}
```

### Removing Elements

For overriding/getting rid of elements on the core system (e.g. the footer on index page or some of the buttons of the main body) you need to add empty objects on the index.json, for example:
```
"footer" : {},
"body": {
	"sections":
    	{"items" : {"item1" : ""}
     }
 }
```

For a fuller example see: https://github.com/edina/spatial-memories/blob/master/src/templates/index.json.

### Generate HTML

The generate_html fabric task will need to be run after a change to templates or data files:

```
fab generate_html
```

## Examples

* [Basic Example](https://github.com/edina/fieldtrip-example)
* [Botani Tours](https://github.com/edina/botanitours)
* [COBWEB](https://github.com/cobweb-eu/fieldtrip-cobweb)
* [Fieldtrip GB](https://github.com/edina/fieldtrip-gb)
* [Fieldtrip OSM](https://github.com/edina/fieldtrip-osm)
* [Spatial Memories](https://github.com/edina/spatial-memories)

# Fieldtrip Open Plugins

[Fieldtrip open](https://github.com/edina/fieldtrip-open) plugins allows projects to add functionality to the fieldtrip platform.

## Core Plugins

* [Geo Fences](https://github.com/edina/fieldtrip-geo-fences)
* [GPS Tracking](https://github.com/edina/fieldtrip-gps-tracking)
* [Map Search](https://github.com/edina/fieldtrip-map-search)
* [Offline Maps](https://github.com/edina/fieldtrip-offline-maps)
* [Sync](https://github.com/edina/fieldtrip-sync)

## Adding bespoke plugins

### javascript

Plugins can add features or change default behaviour by creating a [requirejs](http://requirejs.org/) module in src/www/js/&#60;plugin_name&#62;.js. For example:

```
define(['map', './mymodule.js'], function(map, mymodule){
    $(document).on('pageshow', '#myplugin-page', function(){
        // do something
    });
});

```

The above snippet will load a core module map and a module named mymodule.js that will be provided by the plugin.

### templates

All new pages added by a plugin should be created as templates in src/templates

#### settings

Settings widgets can be added by plugins by add creating a settings.html template in src/templates, e.g:

```
<div data-role="fieldcontain">
  <label for="settings-debug-gps">Debug GPS:</label>
    <select id="settings-debug-gps"
      data-role="slider"
      name="settings-entry">
      <option value="off">Off</option>
      <option value="on">On</option>
    </select>
</div>
```

The current value can be retrieved by calling the get method on the settings module, e.g:

```
define(['settings'], settings){
    if(settings.get('debug-gps')){
        // do something
    }
});

```

### stylesheet

Plugins can add a stylesheet by via javascript, e.g:

```
$('head').prepend('<link rel="stylesheet" href="plugins/<myplugin>/css/style.css" type="text/css" />');
```


## Release instructions

For releasing the app you need to install the packages first:
```
npm install
```
then there are 3 different versions to release: patch, minor, major. The commnad line below is using patch by default:
```
npm run release
```
For minor/major:
```
npm run release minor
npm run release major
```
After running the command line you've been asked a round of questions that you need to respond yes apart from the last one which is about publishing the repo on npm. This needs to be answered yes if it hasn't been published before otherwise no.

If you want to run the release without replying to all these answers you need to run:
```
npm run release -- -n
```

Now if you need to create a new fieldtrip plugin you need to add 2 packages in your devDependencies of your package.json either manually:
```
  "devDependencies": {
    "jshint": "2.5.3",
    "release-it": "0.0.15"
  },
```

or automatically:
```
npm install --save-dev jshint
npm install --save-dev release-it
```

and then add this part of code in your scripts object:
```
"lint": "node_modules/jshint/bin/jshint src/www/js/**.js",
"release": "npm run lint && node_modules/release-it/bin/release.js"
```

Finally a 3 more files need to be added:

- .gitignore with content:
```
bower_components
node_modules
```
- .jshintrc with content:
```
{
    "camelcase": true,
    "browser": true,
    "globalstrict": true,
    "globals": {
        "console": false,
        "define": false,
        "device": false,
        "FileTransfer": false,
        "LocalFileSystem": false,
        "localStorage": false,
        "location": false,
        "module": false,
        "navigator": false,
        "notification": false,
        "OpenLayers": false,
        "plugins": false,
        "require": false,
        "webdb": false,
        "FileTransferError": false
    },
    "multistr": true,
    "indent": "4",
    "jquery": true,
    "maxparams": "4"
}

```
- .release.json with content:
```
{
    "non-interactive": false,
    "dry-run": false,
    "verbose": false,
    "force": false,
    "pkgFiles": ["package.json","bower.json"],
    "increment": "patch",
    "commitMessage": "Release %s",
    "tagName": "%s",
    "tagAnnotation": "Release %s",
    "buildCommand": false,
    "distRepo": false,
    "distStageDir": ".stage",
    "distBase": "dist",
    "distFiles": ["**/*"],
    "private": false,
    "publish": false,
    "publishPath": "."
}
```
