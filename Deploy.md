<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Deploy](#deploy)
  - [Android](#android)
  - [IOS](#ios)
- [Release](#release)
  - [Android](#android-1)
    - [Create a private key](#create-a-private-key)
    - [Config](#config)
    - [Perform Release](#perform-release)
      - [Options](#options)
    - [Use play store console for testers](#use-play-store-console-for-testers)
  - [IOS](#ios-1)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Deploy

The following will deploy the app onto a device plugged into the USB.

### Android

```
$ fab deploy_android
```

### IOS

```
$ fab deploy_ios
```

## Release

### Android

The following outlines the steps for releasing a Fieldtrip Open app on play store.

#### Create a private key

See [Step 1 on Signing Your App Manually](http://developer.android.com/tools/publishing/app-signing.html#signing-manually)

#### Config

Update keystore value in the release section of config.ini with location of keystore created above. E.g: [keystore configuration](https://github.com/edina/fieldtrip-open/blob/0.5.2/etc/config.example#L36)

Ensure a tag/branch is defined for core, project and each cordova and fieldtrip plugin in project.json. E.g: [example project.json](https://github.com/edina/fieldtrip-gb/blob/1.5.0/theme/project.json). Do a clean install.

#### Perform Release

```
fab release_android:beta=False
```

This creates a signed app and copies apks to machines defined by hosts value in release section of config.ini.

##### Options

* beta - to create release signed with key created above, this must be False.
* email - send email to mailing addresses in email_official in config.ini?
* overwrite - If True, apks will be overwritten on server.

#### Use play store console for testers

Create a google group that is going to be your testers and add this community to your app inside the play store console.

### IOS