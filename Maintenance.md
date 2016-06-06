## Upgrading Cordova and Plugins

### Cordova

To ensure the compatibility of cordova core and cordova plugin versions always upgrade to the latest stable versions of all.

The latest version of cordova can be determined by inspecting the `versions` property of the output run by:

```
$ npm info cordova
```

Update the `CORDOVA_VERSION` variable at the top of the fabric file.

### Plugins

Run the following to determine which plugins are out of date and the latest available version:

```
$ fab check_plugins
```

The versions can then be updated in the [project.json](https://github.com/edina/fieldtrip-open/wiki/develop#plugins) file

### Re-build

```
$ fab clean
$ fab install_project
```