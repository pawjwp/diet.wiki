This page explains how to set food group values of individual foods.

## Overview

By default, A Balanced Diet determines how much each food provides based on the its hunger/saturation values and the food groups it is a part of. The food values system lets you set exactly how much each food increases each food group.

This is useful to override the behavior where all groups are treated equally for determining a food's values. This means, for example, that a fruit salad made with mostly fruits and 1 slice of pumpkin would be considered equal parts fruits and vegetables.

The food values system requires manually setting values for each food, which is a long and detailed process. Because of this, it's disabled by default and must be turned on by enabling the `enableDataFoodValues` option in the server config. Any food with configured food value uses it in place of the calculated value, and foods without one fall back on the item tag system.

Food values can also be given to drinks and other edible items that don't restore hunger. Any item with the eating or drinking animation is a valid target. These items can only increase food groups if food values are added to them.

> [!NOTE]
> Food values are added directly to the food group and are not affected by the food group's `gain_multiplier`.

## Directory

Food values are defined as `.json` files located in the `data/[namespace]/diet/food_values/` folder of the datapack. See [Using Datapacks](Home#using-datapacks) for information about how to create and activate datapacks.

The file name for a food value file can be anything, but the built-in files are split up by mod namespace (like `minecraft.json` or `farmersdelight.json`). Each food value file can hold any number of foods.

> [!NOTE]
> `[namespace]` should be replaced by the namespace chosen for this portion of the datapack. If this is part of a mod, the namespace is usually the mod ID. If this is part of a user-defined datapack, the namespace can be any lowercase string with no special characters.

## Fields

The food values `.json` file includes a top-level JSON object which holds two potential fields.

| Field     | Type    | Default | Required | Description                                                                                            |
|-----------|---------|---------|----------|--------------------------------------------------------------------------------------------------------|
| `replace` | boolean | `false` | No       | If true, food values from all files loaded before this one are removed. See [Load Order](#load-order). |
| `values`  | object  | `{}`    | No       | The foods to set values for (see below).                                                               |

The keys in `values` can be either an item's name (like `"minecraft:apple"`) or an item tag (like `"#examplemod:legumes"`). The value of each food object in `values` is a list of food group IDs and the amount that group increases.

## Example

```json
{
  "replace": false,
  "values": {
    "minecraft:apple": {
      "fruits": 0.03
    },
    "minecraft:pumpkin_pie": {
      "proteins": 0.03,
      "sugars": 0.16,
      "vegetables": 0.08
    },
    "minecraft:milk_bucket": {
      "proteins": 0.12
    }
  }
}
```

This file defines these food values:
- Eating an apple increases `fruits` by 3%
- Eating pumpkin pie increases `proteins` by 3%, `sugars` by 16%, and `vegetables` by 8%
- Drinking a milk bucket increases `proteins` by 12%

## Load Order

Food value files in the `diet` namespace (including all built-in files) load first. All other namespaces load after them, sorted by file path. If the same food is listed in multiple files, the value from the file that loads last is used.

This means datapacks can change the values of any built-in foods by listing those foods in a file in its own namespace. Alternatively, all of the built-in food values can be removed by setting `replace` to `true` in the first file of a different namespace so only its own values are used.

## Built-in Food Values

A Balanced Diet includes food values for vanilla Minecraft as well as about 20 mods. These values assume a decreased drain rate for fruits and vegetables, and greatly increased drain rates for sugars. The full list of built-in files can be viewed in the mod's [default datapack](https://github.com/pawjwp/diet/tree/1.20.x/common/src/main/resources/data/diet/diet/food_values).
