To set up the development environment on GNU Linux or MAC, see [dependency notes](#dependencies). Alternatively, there is a Ubuntu VM preconfigured for Fieldtrip Open development, see [vagrant notes](#vagrant).

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Dependencies](#dependencies)
  - [Python and NodeJS](#python-and-nodejs)
  - [GNU Linux](#gnu-linux)
    - [Debian / Ubuntu](#debian--ubuntu)
  - [OSX](#osx)
    - [Macports](#macports)
    - [Brew](#brew)
  - [Nodejs (preferably installed locally)](#nodejs-preferably-installed-locally)
  - [Python modules](#python-modules)
  - [Target Platforms](#target-platforms)
    - [Android](#android)
    - [iOS](#ios)
    - [Desktop](#desktop)
- [Vagrant](#vagrant)
  - [Install VirtualBox (with USB support)](#install-virtualbox-with-usb-support)
  - [Install Vagrant](#install-vagrant)
  - [Setup VM](#setup-vm)
  - [Configure VM for device](#configure-vm-for-device)
    - [USB support](#usb-support)
    - [Apache](#apache)
  - [Login to VM](#login-to-vm)
  - [Setup git](#setup-git)
- [Install](#install)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Dependencies

Use your favorite package manager to install:

- [Python 2.7](https://www.python.org/download/releases/2.7)
- [Pip](https://pypi.python.org/pypi/pip)
- [Apache Ant](http://ant.apache.org/) (for android only)
- [wget](https://www.gnu.org/software/wget/)
- [nodejs](https://github.com/nodejs/node/wiki)
- [npm](https://www.npmjs.com/)

### GNU Linux

#### Debian / Ubuntu
```
sudo apt-get install ant python-setuptools python2.7-dev nodejs wget
```

### OSX

#### Macports

```
sudo port install apache-ant python27 py27-pip nodejs npm-devel wget
```

#### Brew
Add OSX and iOS sections to the dependencies doc
```
brew install ant python node wget
```

### Python modules

Install some libraries used for the deploy:

```
sudo easy_install pip
sudo pip install beautifulsoup4 configparser fabric html5lib jinja2 lxml requests
```

### Target Platforms

#### Android
Add OSX and iOS sections to the dependencies doc

[Android install](http://developer.android.com/sdk/index.html)

Ensure the sdk tools and platforms-tools directories are in your path.

#### iOS

- [Xcode 6](https://developer.apple.com/downloads/)

  As of today (May-2016) Fieldtrip Open uses Cordova 4.3.1 which relies in Xcode 6.4 libraries, if you have a more updated version of Xcode both versions can co-exist, just download the ```.dmg```, and rename it to ```Xcode6``` before moving it into the ```Applications``` directory.  To avoid errors, if you already have another version of Xcode on your machine, you may have to first open it and then close down any open projects you have, then close that version of Xcode.  Now you should be able to open XCode6.
- Command-line utilities for the iOS Simulator.

  ```
  sudo npm install -g ios-sim ios-deploy
  ```

#### Desktop

To run fieldtrip on a desktop browser the runtime www directory should be served from the root of the web server. On apache this can be achieved by setting up a virtualhost, e.g (for apache 2.2):

```
<VirtualHost *:1234>
    ServerAdmin me@ed.ac.uk
    DocumentRoot /home/me/local/<runtime_dir>/www
    ErrorLog /var/log/apache2/error.log
    LogLevel info
    CustomLog /var/log/apache2/access.log combined
</VirtualHost>
```

Ensure apache is listening on the port:

```
Listen 1234
```

## Vagrant

The following outlines the steps for getting Fieldtrip Open development environment setup using [Vagrant](http://www.vagrantup.com/).

### Install VirtualBox (with USB support)

[https://www.virtualbox.org/manual/ch02.html](https://www.virtualbox.org/manual/ch02.html)

### Install Vagrant

[http://docs.vagrantup.com/v2/installation/index.html](http://docs.vagrantup.com/v2/installation/index.html)


### Setup VM

```
$ vagrant init ftopen/ubuntu32
$ vagrant up
```

### Configure VM for device

Add the following to your Vagrantfile

#### USB support

    config.vm.provider :virtualbox do |vb|
      vb.customize ['modifyvm', :id, '--usb', 'on']
      vb.customize ['usbfilter', 'add', '0', '--target', :id, '--name', 'android', '--vendorid', '<vid>', '--productid', '<pid>']
    end

Where `vid` is the vendor id and `pid` os the product id of the device (run `VBoxManage list usbhost` to determine).

#### Apache

    config.vm.network "forwarded_port", guest: 3232, host: <port>

Where `port` is the port you wish to assign the Fieldtrip desktop app.

### Login to VM

```
$ vagrant ssh
```

### Setup git

[https://help.github.com/articles/set-up-git#set-up-git](https://help.github.com/articles/set-up-git#set-up-git)

```
$ git clone https://github.com/edina/fieldtrip-open.git
```

or with write access:

```
$ git clone git@github.com:edina/fieldtrip-open.git
```

## Configure

The Fieldtrip Open build process requires an INI configuration file as an input. The options are documented [here](https://github.com/edina/fieldtrip-open/wiki/Configuration) and an example can be found [here](https://github.com/edina/fieldtrip-open/blob/master/etc/config.example).

## Install

```
$ fab install_project:{platform}
$ Provide location of config file > etc/config.example
```