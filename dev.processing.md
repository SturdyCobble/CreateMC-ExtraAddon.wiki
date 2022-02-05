> **NOTICE: This is a temporary wiki page for dev/processing branch. The contents of this page can be updated or deleted without notice.**

## Custom Fan Recipe
Following two tags specify the block and fluid used for the custom fan recipes.
* blocks/fan_source
* fluids/fan_source

### JSON Structure of "custom_fan_recipe"

```
{
  "type": "createrevision:custom_fan_recipe",
  "source": {
      "block" or "fluid" : <Block or fluid id used as a air current modifier.>
  },
  "ingredients": [
    {
      "tag" or "item" : <Tag or item id of the ingredient. Only one ingredient allowed here.>
    }
  ],
  "results": [
    {
      "item": <Item id of the product. Multiple products are also possible.>
      "count"(Optional) : <The number of the product item.>
      "chance"(Optional) : <The probability that the product will be produced. Allowed value range: 0.0 ~ 1.0>
    }
  ]
```

Example :

```json
{
  "type": "createrevision:custom_fan_recipe",
  "source": {
      "block": "minecraft:wither_rose"
  },
  "ingredients": [
    {
      "tag": "minecraft:saplings"
    }
  ],
  "results": [
    {
      "item": "minecraft:dead_bush"
    }
  ]
}
```

## Beacon Depot Recipe
Recipe using reinforced depot and beacon beam.
### JSON Structure of "beacon_depot_recipe"

```
{
  "type": "createrevision:beacon_depot_recipe",
  (See below section to see the color options)
  "power": <The minimum level of beacon used for the process. Allowed value: 1 ~ 4>,
  "ingredients": [
    {
      (Same rule as custom fan recipe)
    }
  ],
  "results": [
    {
      (Same rule as custom fan recipe)
    }
  ]
}
```

### Color Options

1. None: All colors are allowed. Add no additional json element about color.
2. One color : Only the specified color and its close neighborhood are allowed. Add the json element like this:

`"color" : <The color of the beacon beam used for the process. Both hex format (ex: #FFFFFF) or name of the dye color (ex: white) are allowed.>`

3. Mixed color : Similar to one color mode but the color is not specified using color name or hex code. The color used in the actual recipe is specified from the list of color using the same manner used to determine the beam color in the minecraft beacon. Add the json element like this:

`"mixed color" : [List of dye color names.]`

4. Color filter : For the complex recipe. Add one of prescribed color filters as json object.

`"color filter": <one of the following json objects>`

 a) High chroma mode. Color with chroma (saturation) value larger than or equal to 50% (Default. Can be altered from the config)
```
{
 "type" : "HIGH_CHROMA"
}
```
 b) Low chroma mode. Color with chroma (saturation) value less than or equal to 20% (Default. Can be altered from the config)
```
{
 "type" : "LOW_CHROMA"
}
```
 c) High brightness mode. Color with brightness value greater than or equal to 70% (Default. Can be altered from the config)
```
{
 "type" : "HIGH_VALUE"
}
```
 d) Low brightness mode. Color with brightness value less than or equal to 30% (Default. Can be altered from the config)
```
{
 "type" : "LOW_VALUE"
}
```
 e) "Around the color" mode. Specify the color (in hex or name) and the radius in RGB space. (Each component of a color is within the range of 0.0 to 1.0)
```
{
 "type" : "COLOR_RADIUS",
 "radius" : <float value>
}
```
 f) Range mode. Specify which component of HSB color space will be restricted and the range of the value. (Each component of HSB space is in the range of 0.0 to 1.0). If the range's start value is larger than its end value, it checks whether the value is smaller than the start or larger than the end. ("equal to" case also returns true.)
```
{
 "type" : <"HUE_RANGE" or "SAT_RANGE" or "VAL_RANGE">,
 "range" : [<start,float value>, <end,float value>] 
}
```

 g) HSB Range mode. Similar to the above but deal with the all of HSB components. Note that "ranges" used instead of "range".
```
{
 "type" : "HSB_RANGE",
 "ranges" : [<hue_start>, <hue_end>, <saturation_start>, <saturation_end>, <brightness_start>, <brightness_end>] 
}
```
 h) Random mode. Using the given seed and the world's seed, get random combination of two stained glasses.
```
{
 "type" : "RANDOM",
 "seed" : <long value>
}
```

Example :

```json
{
  "type": "createrevision:beacon_depot_recipe",
  "mixed color": ["purple", "magenta"],
  "power": 2,
  "ingredients": [
    {
      "item": "minecraft:amethyst_shard"
    }
  ],
  "results": [
    {
      "item": "createrevision:glittering_amethyst_shard"
    }
  ]
}
```