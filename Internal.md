## Internal Directory Structure

```
editors/
       private/
              /* proposed for FTGB 1.6 */
              <name>/
                    form.edtr (json?)
                    decisiontree.json
                    help.html
                    optionimage.jpg
                    mylayer.kml
                    mylayer.mbtiles
              /* end */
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