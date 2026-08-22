This mod adds two new datapack folders to store custom information for the mod. The first one is the `payment_items_range` folder, and the second one is the `base_blocks_amplifier` folder.


| Id                    | Path                                        | Description
| ---------------       | -----------------------                     | -----------
|`payment_items_range`  | `data/better_beacons/payment_items_range`   | The JSON files in this folder are used to determine the range each payment will increase when used to activate the beacon. There is no specific JSON file to add; any JSON file in this folder will be considered.|
|`base_blocks_amplifier`| `data/better_beacons/base_blocks_amplifier` | The JSON files in this folder are used to determine the strength of the beacon's primary effects when it is constructed with the block specified here. There is no specific JSON file to add; any JSON file in this folder will be considered.

For organizational purposes, it is recommended that when adding a file to one of these folders, the file's name should be the mod ID of the mod for which you are setting custom ranges or amplifiers.

If you want to override a specific file, create a datapack and inside the folder, use the same filename as the JSON file you want to override the values for.

## Payment Items Range JSON Syntax

```json
{
  "values": [
    {
      "item": "minecraft:copper_ingot",
      "range": 0
    },
    {
      "item": "minecraft:iron_ingot",
      "range": 10
    },
    {
      "item": "minecraft:gold_ingot",
      "range": 20
    },
    {
      "item": "minecraft:emerald",
      "range": 25
    },
    {
      "item": "minecraft:diamond",
      "range": 40
    },
    {
      "item": "minecraft:netherite_ingot",
      "range": 60
    }
  ]
}
```

## Base Blocks Amplifier JSON Syntax

```json 
{
  "values": [
    {
      "block": "minecraft:copper_block",
      "amplifier": 0
    },
    {
      "block": "minecraft:iron_block",
      "amplifier": 0
    },
    {
      "block": "minecraft:gold_block",
      "amplifier": 0
    },
    {
      "block": "minecraft:emerald_block",
      "amplifier": 1
    },
    {
      "block": "minecraft:diamond_block",
      "amplifier": 2
    },
    {
      "block": "minecraft:netherite_block",
      "amplifier": 3
    }
  ]
}
```

## Example Datapack
[Better_Beacons_Datapack.zip](https://github.com/user-attachments/files/31325342/Better_Beacons_Datapack.zip)

