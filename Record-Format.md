The FTOpen will follow now a new record format. It will follow the geojson schema. Here's an example of it:

```

{
   “type”: “Feature”,
    “name”: “<some name>”,
     “id”: “<some unique id>”,
     “geometry”: {
         “type”: “Point”,
         “coordinates”: []
     },
     “properties”: {
           “form”: “<form name>”,
           “fields”: [],
           “timestamp”: “timestamp”
      }
}

```