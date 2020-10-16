# FieldSize

We measured our Green field:

![Field image](https://github.com/humanoid-robotics-htl-leonding/robo-ducks-documentation/blob/develop/images/fieldSize_1.png)
Source: https://spl.robocup.org/wp-content/uploads/downloads/Rules2017.pdf - Chapter 1.4

Field
* length: 5.24
* width: 3.38
* lineWidth: 0.061
* penaltyMarkerSize: 0.06
* penaltyMarkerDistance: 0.73
* penaltyAreaLength: 0.39
* penaltyAreaWidth: 1.0
* centerCircleDiameter: 0.81
* borderStripWith: 0.28
BORDER STRIP WIDTHS ARE NOT EQUAL ON EVERY SIDE
* throwInLineLength: 4.0, was 7.0
* throwInLineSpacing: 0.26, was 0.4
THOSE TWO ARE NOT MEASUREMENTS

Goal
* postDiameter: 0.1
* height: 0.8
* innerWidth: 1.45,
* depth: 0.5

Ball
* diameter: 0.1

## Configuring Field Types

The Field Size can be configured under `/home/configuration/{SimRobot, default}/map.json`.

```json
{
  "fieldType": "{field-2020, field-small}"
}
```

For reference look at the configuration direcotry. For every Field Type is a Json File.

### Creating custom FieldType

Just create a new json file in the configuration file and insert the data you want. FieldType Json files have the following format.

```json
{
    "field": {
        "length": 9,
        "width": 6,
        "lineWidth": 0.05,
        "penaltyMarkerSize": 0.1,
        "goalBoxLength": 0.6,
        "goalBoxWidth": 2.2,
        "penaltyAreaLength": 1.65,
        "penaltyAreaWidth": 4,
        "penaltyMarkerDistance": 1.3,
        "centerCircleDiameter": 1.5,
        "borderStripWidth": 0.7,
        "throwInLineLength": 7.0,
        "throwInLineSpacing": 0.4
    },
    "goal": {
        "postDiameter": 0.1,
        "height": 0.8,
        "innerWidth": 1.5,
        "depth": 0.5
    },
    "ball": {
        "diameter": 0.1
    }
}

```

This is the field JSON file for the 2020 SPL. After creating the json file you can change the name of the fieldType in the map.json file to the name of the JSON File you created.

```json
{
  "fieldType": "your-json-file-name"
}
```

## Default JSON-Configurations

### Official

```json
{
    "field": {
        "length": 9,
        "width": 6,
        "lineWidth": 0.05,
        "penaltyMarkerSize": 0.1,
        "penaltyMarkerDistance": 1.3,
        "penaltyAreaLength": 0.6,
        "penaltyAreaWidth": 2.2,
        "centerCircleDiameter": 1.5,
        "borderStripWidth": 0.7,
        "throwInLineLength": 7.0,
        "throwInLineSpacing": 0.4
    },
    "goal": {
        "postDiameter": 0.1,
        "height": 0.8,
        "innerWidth": 1.5,
        "depth": 0.5
    },
    "ball": {
        "diameter": 0.1
    }
}
```
### Ours

```json 
{
    "field": {
        "length": 5.24,
        "width": 3.38,
        "lineWidth": 0.06,
        "penaltyMarkerSize": 0.06,
        "penaltyMarkerDistance": 0.73,
        "penaltyAreaLength": 0.39,
        "penaltyAreaWidth": 1.0,
        "centerCircleDiameter": 0.81,
        "borderStripWidth": 0.28,
        "throwInLineLength": 4.0,
        "throwInLineSpacing": 0.26
    },
    "goal": {
        "postDiameter": 0.1,
        "height": 0.8,
        "innerWidth": 1.45,
        "depth": 0.5
    },
    "ball": {
        "diameter": 0.1
    }
}
```