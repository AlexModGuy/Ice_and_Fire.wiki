# Spawn configs
There are two different ways to restrict the area a structure/mob can generate/spawn in.
One is easier to setup but only works for dimensions while the other is a bit more complicated but allows for far more complexity.

Both of them apply at the same time meaning if you specify that one dimension shouldn't be applicable for a certain mob to spawn in via the simple setup process, allowing the mob to spawn in with the more complex setup will still make the mob not spawn and vise-versa.
# Simple setup
Navigate to your minecraft config folder and open `iceandfire-common.toml`.
In the section `[Generation.Dimensions]` one can then specify the dimensions they want things to generate in.
Keep in mind that the biome configs still apply. Meaning that even though you might enable Dragons to generate in the end dimension they still might not since it doesn't contain a biome that is e.g warm.

# Complex setup
Navigate to your minecraft config folder and open the sub-folder `iceandfire` (./minecraft/config/iceandfire/).
In here you will find various `.json` files each of which control the spawn settings for a different feature/structure/mob.\
Inside the files we basically have an outer bracket with multiple inner brackets. The values inside the outer brackets are 'OR-ed' while the values in the inner ones are 'AND-ed' e.g this:
```json
{
  "biomes": [
    [
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "overworld"
      },
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "jungle"
      }
    ],
    [
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "overworld"
      },
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "mesa"
      }
    ]
  ]
}
```
Translates to: We only want **x** to spawn/generate in a biome that meets the following conditions:\
(Is in the `overworld` AND a `jungle`) OR (Is in the `overworld` AND a `mesa`)\
So let's say we only want things to spawn in the biomes `minecraft:basalt_deltas`,`minecraft:nether_wastes` and `hot` climates in the `overworld` that aren't `jungles`. 
For this we would create the following file:
```json
{
  "biomes": [
    [
      {
        "type": "REGISTRY_NAME",
        "negate": false,
        "value": "minecraft:basalt_deltas"
      }
    ],
    [
      {
        "type": "REGISTRY_NAME",
        "negate": false,
        "value": "minecraft:nether_wastes"
      }
    ],
    [
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "overworld"
      },
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "hot"
      },
      {
        "type": "BIOME_DICT",
        "negate": true,
        "value": "jungle"
      }
    ]
  ]
}
```

### Verifying your updated file
To make sure what you've created is properly formatted check the contents of the file you've edited with a json formatter/validater. You can find plenty of them online e.g. [this one](https://jsonformatter.curiousconcept.com/) works quite nicely.

## The various types available
* BIOME_CATEGORY: refers to the category a biome is in (e.g ocean, taiga, jungle, extreme_hills,...)
* REGISTRY_NAME: refers to the actual name of the biome e.g `minecraft:warped_forest`
* BIOME_DICT: is a bit more complicated... Basically each biome has multiple dictionaries attached to it. E.g the biome `minecraft:gravelly_mountains` has the dictionary values: [`sparse`, `mountain`, `rare`, `overworld`] attached to it.
