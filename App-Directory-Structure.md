## Internal Directory Structure

```
editors/
       private/
              // code for coloring
              <span style="color: green"> Some green text </span>
              <name>/
                    form.edtr (json?)
                    decisiontree.json
                    help.html
                    optionimage.jpg
                    mylayer.kml
                    mylayer.mbtiles
       public/

assets/
       images/
       audio/
       tracks/

mapcache/

features/
```

## Notes
* editors - forms
* assets - should contain, where possible, synced and unsyced records
* mapcache - offline map tiles
* features - mbtiles, kml, geofences etc