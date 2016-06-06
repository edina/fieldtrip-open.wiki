The Fieldtrip Open ini configuration file contains build time variables that each instance can modify to adapt the app to their needs. An example can be found [here](https://github.com/edina/fieldtrip-open/blob/master/etc/config.example).

The following documents the sections in the file.

### install

This option controls how the app is installed.

Name | Notes |
-----------|----------|
name | The project name
location| The source of the configuration file.  If the config file is to be shared among developers this value can contain the remote SSH location of the file.  This can be in the form `name@machine.domain` or a git location, e.g: `git@git.domain:group/rep.git HEAD /path/to/config.ini`.
location_port | If `location` requires a non default SSH port, this can be provided here.
project | The git repository of FTOpen project/theme
runtime_dir | The directory of the FTOpen app runtime, e.g it will installed at `$HOME/local/<runtime_dir>`. To specify the full path, define the `target` in the install_project task, e.g: `fab install_project:/path/to/app`
author_email | Defines  the `author email` in [cordova config.xml](https://cordova.apache.org/docs/en/4.0.0/config_ref)/index.html) file.
url | Defines the `access href` in cordova config.xml file.
access_urls | Defines the `access origin` in cordova config.xml file.

### app

### settings

### pcapi

### release
