## Fieldtrip Open Record Format
This is the FT Open format used buy COBWEB and FTGB >=1.5.  For the record format before FTGB < 1.5 see [pacpi docs](https://github.com/edina/pcapi/blob/master/docs/PC_design_1_3.odt).

### Record
| Name | Type | Mandatory | Notes |
| :---- | :------| :-----|:----|
| type | string | true | Will always be "Feature" |
| [geometry](#user-content-geometry) | object | true | |
| [properties](#user-content-properties) | object | true | |

#### Example
```
{
    "type": "Feature",
    "geometry": <geometry>,
    "properties": <properties>
}
```

### Geometry
| Name | Type | Mandatory | Notes |
| :---- |:------|:-----|:----|
| type | string | true | Will always be "Point" |
| coordinates | array of floats | true | First element is longitute, second latitude and, optionally, the third altitude |

#### Example
```
{
    "type": "Point",
    "coordinates": [-3.186693670396864, 55.93634725525547, 100.0]
}
```

### Properties
| Name | Type | Mandatory | Notes |
| :---- |:------|:-----|:----|
| name | string | true | Taken from the title of the form |
| editor | string | true | Name of the form that created this record |
| timestamp | date | true | Record creation time in UTC, e.g: YYYY-MM-ddTHH:mm:ss.SSSZ |
| fields | array of [fields](#user-content-field) | false |  |

#### Example
```
{
    "name": "my record",
    "editor": "audio.edtr",
    "timestamp": "2015-02-19T10:19:23.176Z",
    "fields": [
        {
            "id": "fieldcontain-audio-1",
            "val": "audio67.m4a",
            "label": "Audio"
        },
        {
            "id": "fieldcontain-textarea-1",
            "val": "blah",
            "label": "Description"
        }
    ]
}
```

### Field
| Name | Type | Mandatory | Notes |
| :---- |:------|:-----|:----|
| id | string | true |  |
| val | string | true |  |
| label | string | true |  |

#### Example
```
{
    "id": <string>,
    "val": <string>,
    "label": <string>
}
```

### Full Example
```
{
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [-3.186693670396864, 55.93634725525547, 100]
    },
    "properties": {
        "name": "my record"
        "editor": "myform.edtr",
        "timestamp": "2015-02-17T09:57:46.157Z",
        "properties": {
            "editor": "audio.edtr",
            "timestamp": "2015-02-19T10:19:23.176Z",
            "fields": [
                {
                    "id": "fieldcontain-audio-1",
                    "val": "audio67.m4a",
                    "label": "Audio"
                },
                {
                    "id": "fieldcontain-textarea-1",
                    "val": "blah",
                    "label": "Description"
                }
            ]
        }
    }
}
```