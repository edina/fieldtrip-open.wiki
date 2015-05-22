<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Internal Directory Structure](#internal-directory-structure)
- [Notes](#notes)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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