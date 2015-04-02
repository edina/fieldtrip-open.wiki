Geofences
=========

A location, a radius and which events trigger the geofence (enter, exit or dwell) are the minimum needed to set a geofence in addition to that a custom notification (title, description and optional data) is desirable.

## Format

### Point and radius

``` json
{
  "type": "Feature",
  "properties": {
    "id": "dc9e23be-85c2-4c82-950d-086ef4b3ed06",
    "radius": 200,
    "events": ["enter", "exit"],
    "notification": {
      "id": "landmark-1",
      "title": "Old College",
      "text": "You are close to the Old College"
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

### Polygon



