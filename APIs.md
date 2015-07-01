<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [PCAPI](#pcapi)
- [Record Format](#record-format)
  - [Record](#record)
    - [Example](#example)
  - [Geometry](#geometry)
    - [Example](#example-1)
  - [Properties](#properties)
    - [Example](#example-2)
  - [Field](#field)
    - [Example](#example-3)
  - [Full Example](#full-example)
  - [Old Format](#old-format)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## PCAPI

* [1.4](pcapi-1.4)
* [1.3](https://github.com/edina/pcapi/blob/master/docs/PCAPI_reference.odt?raw=true)

## Record Format

This is the FT Open format used by COBWEB and FTGB >=1.5.  For the record format before FTGB 1.5 see [old format](#old-format).

### Record
| Name | Type | Mandatory | Notes |
| :---- | :------| :-----|:----|
| name | string | true | Taken from the title of the form |
| type | string | true | Will always be "Feature" |
| [geometry](#user-content-geometry) | object | true | |
| [properties](#user-content-properties) | object | true | |

#### Example
```
{
    "name": "my record",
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
| editor | string | true | Name of the form that created this record |
| timestamp | date | true | Record creation time in UTC, e.g: YYYY-MM-ddTHH:mm:ss.SSSZ |
| [fields](#user-content-field) | array of objects | false |  |

#### Example
```
{
    "editor": "audio.edtr",
    "timestamp": "2015-02-19T10:19:23.176Z",
    "fields": [<field>]
}
```

### Field
| Name | Type | Mandatory | Notes |
| :---- |:------|:-----|:----|
| id | string | true | Unique identifier of field in the form of fieldcontain-**TYPE**-**NUM** |
| val | string | true | If field has no value this should be set to null. |
| label | string | true |  |

#### Example
```
{
    "id": "fieldcontain-textarea-1",
    "val": "Talk is cheap",
    "label": "Description"
}
```

The **label** and **val** are the label and value of each field as they will be presented to (and answered by) the user of the FTopen app. In the above example the user was prompted with a label "Description" and the user's response was "Talk is cheap".

The **id** uniquely identifies the field element by concatenating its data type with a serial number. It currently follows the pattern fieldcontain-**TYPE**-**NUM**. The type of the field will also specify the type of **val** e.g. if the type is *multiimage* its value will be array instead of a string.

### Full Example
```
{
    "name": "my record",
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [-3.186693670396864, 55.93634725525547, 100]
    },
    "properties": {
        "editor": "myform.edtr",
        "timestamp": "2015-02-17T09:57:46.157Z",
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
```

### Old Format

The following is an example of the record format of Fieldtrip GB before 1.5:

```
{
    "<record name>": {
        "fields": [
            {
                "id": "<id>",
                "val": "<value>",
                "label": "<label>"
             }
        ],
        "name": "<record name>",
        "editor": "<editor>",
        "timestamp": "<timestamp>",
        "point": {
            "lat": <latitude>,
            "alt": <altitude>,
            "lon": <longitude>
        }
    }
}
```