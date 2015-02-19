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
    "coordinates": [-3.186693670396864, 55.93634725525547]
}
```
### Properties

| Name | Type | Mandatory | Notes |
| :---- |:------|:-----|:----|
| editor | string | true | Name of the form that created this record |
| timestamp | date | true | In UTC YYYY-MM-ddTHH:mm:ss.SSSZ |
| fields | array of [fields](#user-content-field) | false |  |

#### Example
```
{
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
The way the application is built you can extend the record or add fields that have to do with a decision tree. Here's an example of it where you can see that the record was extended with an id, a name, some extra properties and a decision tree schema:

```
{
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [
            -4.050070700000027,
            52.527896999999925
        ]
    },
    "properties": {
        "editor": "Land Cover Wales.edtr",
        "fields": [
            {
                "id": "fieldcontain-image-1",
                "val": "1424166980538.jpg",
                "label": "Take"
            },
            {
                "id": "fieldcontain-dtree-1",
                "label": "Decision tree",
                "dtree": [
                    {
                        "id": "root",
                        "answer": {
                            "value": "2.0.0",
                            "id": "2.0.0"
                        }
                    },
                    {
                        "id": "2.0.0",
                        "answer": {
                            "value": "2.2.0",
                            "id": "2.2.0"
                        }
                    },
                    {
                        "id": "2.2.0",
                        "answer": {
                            "value": "2.2.2",
                            "id": "2.2.2"
                        }
                    },
                    {
                        "id": "2.2.2",
                        "answer": {
                            "value": "2.2.2.3",
                            "id": "__end__"
                        }
                    }
                ],
                "val": "2.0.0, 2.2.0, 2.2.2, 2.2.2.3"
            }
        ],
        "title": "Land Cover Wales",
        "pos_sat": "",
        "pos_acc": 10,
        "pos_tech": "",
        "dev_os": "",
        "cam_hoz": "",
        "cam_vert": "",
        "comp_bar": "",
        "temp": "",
        "press": "",
        "timestamp": "2015-02-17T09:57:46.157Z"
    },
    "name": "CL1 - sandy estuary",
    "id": "_7m80i5gia"
}
```