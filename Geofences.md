Geofences
=========

A location, a radius and which events trigger the geofence (enter, exit or dwell) are the minimum needed to set a geofence in addition to that a custom notification (title, description and optional data) is desirable.

### Status*

Platform   | Region   | Typical Accuracy**| Maximum   | Time expiration |
-----------|----------|-----------|-----------| ------------|
Android    | Circular |   100m | unlimited | yes |
iOS        | Circular |      200m |        20*** | no |

\* April 2015  
\** Wifi and cell networks are the preferred methods to update the location passively.  
\*** 20 regions can be monitored at a time if more needed the app has to handle this limitation unloading and loading the closest 20 regions dynamically.

## Format

As the geofences are geographic features a simple way to represent them is using [geojson](http://geojson.org/) with a set of custom properties.

#### Properties:
* id: an unique identifier, [uuid](http://tools.ietf.org/html/rfc4122) format is recommended.
* radius: the radius in meters where the geofence could be triggered.
* events: an array of events what will trigger the geofence, any combination of ["ENTER", "EXIT", "DWELL"]
* notification
  * id a numeric id for the notification
  * title a title for the notification
  * text a text for the notification
  * action a rpc-like object
    * method method to call ['open', 'show', 'play']
    * params
      * type: type of the object for the action
      * name: the name of the object for the action

### Point

``` json
{
  "type": "Feature",
  "properties": {
    "id": "dc9e23be-85c2-4c82-950d-086ef4b3ed06",
    "radius": 200,
    "events": ["ENTER", "EXIT"],
    "notification": {
      "id": 1,
      "title": "Old College",
      "text": "You are near the Old College",
      "action": {
        "method": "open",
        "params": {
          "type": "editor",
          "name": "oldcollege.edtr"
        }
    }
  },
  "geometry": {
    "type": "Point",
    "coordinates": [
      -3.1871724128723145,
      55.947397569568636
    ]
  }
}
```
just wondering if we should encapsulate all these properties in a geofence wrapper property. Should id be seperate from record id?

## References
* https://developer.android.com/training/location/geofencing.html
* https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/RegionMonitoring/RegionMonitoring.html
* https://developer.android.com/reference/com/google/android/gms/location/Geofence.Builder.html
