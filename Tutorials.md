This is a list of tutorials for developers that they'd like to contribute on/develop with Fieldtrip Open framework.

List of tutorials:

* Fire up a basic Fieldtrip Open app


## Tutorials

### Fire up a basic FOpen app

The Fieldtrip Open framework is being defined by the diagram below:

[[https://docs.google.com/drawings/d/1j4RQ4oAaNQhRn2nGWfwGXIsO4itcaAAKgTyXWP9MsiA/edit?usp=sharing]]

As you can see from the image the project is the one that defines the theme and the plugins that will be included on the final apk. Let's go and create our own project.

* Create my own project:

```
git init
git add README.md
git commit -m "first commit"
git remote add origin git@github.com:panterz/fieldtrip-panos-example.git
git push -u origin master
```

* Create the fieldtrip project structure

```
.
├── platforms
│   └── android
│       └── res
├── src
└── theme
```

* Add my own theme
The Fieldtrip Open is based on jquery mobile. The way to add my own theme is to go and [customize](https://themeroller.jquerymobile.com/) jquery mobile. Here's an example of a [theme](https://themeroller.jquerymobile.com:443/?ver=1.4.5&style_id=20160509-9) I just built, which I need to download and put it inside my project. The file structure now is:

```
.
├── platforms
│   └── android
│       └── res
├── src
└── theme
    └── css
        ├── fieldtrip-panos-example.min.css
        └── images
            └── ajax-loader.gif

```

* Next step is to add the icons that will be used as the icons that will be used from Android on the app list. I've added the [opal](https://github.com/edina/fieldtrip-opal/tree/master/platforms/android/res) example ones and here's our new file structure:

```
.
├── platforms
│   └── android
│       └── res
│           ├── drawable
│           │   └── icon.png
│           ├── drawable-hdpi
│           │   └── icon.png
│           ├── drawable-ldpi
│           │   └── icon.png
│           ├── drawable-mdpi
│           │   └── icon.png
│           └── drawable-xhdpi
│               └── icon.png
├── src
└── theme
    └── css
        ├── fieldtrip-panos-example.min.css
        └── images
            └── ajax-loader.gif

```

* Next step is to add which branch of Fieldtrip-Open will be used, which cordova plugins need to be included. The file will be saved inside the theme folder as project.json:

```
{
    "versions":{
        "core": "cobweb",
        "project": "0.0.1"
    },
    "plugins":{
        "cordova": [
            "https://github.com/apache/cordova-plugin-camera.git#2.2.0",
            "https://github.com/apache/cordova-plugin-console.git@1.0.3",
            "https://github.com/apache/cordova-plugin-device.git@1.1.2",
            "https://github.com/apache/cordova-plugin-file.git@1.1.0",
            "https://github.com/apache/cordova-plugin-media-capture.git@1.3.0",
            "https://github.com/apache/cordova-plugin-media.git@2.3.0"
        ],
        "fieldtrip": {
        }
    }
}
```

* Finally we need to overwrite the header of the app from "Fieldtrip Open" to "Panos". We need to create a header.json inside the src/templates folder:
```
{
    "title": "PANOS"
}
```

Here's our final directory structure:

```
.
├── platforms
│   └── android
│       └── res
│           ├── drawable
│           │   └── icon.png
│           ├── drawable-hdpi
│           │   └── icon.png
│           ├── drawable-ldpi
│           │   └── icon.png
│           ├── drawable-mdpi
│           │   └── icon.png
│           └── drawable-xhdpi
│               └── icon.png
├── src
│   └── templates
│       └── header.json
└── theme
    ├── css
    │   ├── fieldtrip-panos-example.min.css
    │   └── images
    │       └── ajax-loader.gif
    └── project.json

```

* Next step is to clone fieldtrip-open project on your local machine:

```
git clone git@github.com:edina/fieldtrip-open.git
cd fieldtrip-open
```

* You need to add a configuration file that will define different variables such as pcapi url, name of the app etc. There's an example inside the etc folder of Fieldtrip Open.

