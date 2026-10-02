This page explains how to assign foods to food groups using item tags.

## Overview

Food classification into groups is done through item tags. Each food group has an item tag named `diet:[group-name]`, and any item in that tag belongs to that food group. For a general overview of the tag system, see [the tags page](https://minecraft.wiki/w/Tag) on the Minecraft Wiki.

> [!NOTE]
> If the `enableDataFoodValues` option is enabled in the server config, per-food values take priority over tags. Tags are still used as a fallback for any food that doesn't have a value.

## Special Tags

### `diet:ingredients`

Adding items to this tag prevents the item from contributing its food groups as a crafting component of other items. This is useful for adding foods that may have food groups themselves but should not contribute to any other item's food groups, such as condiments or seasoning that conceptually do not add enough to a food item to also add its food groups.

Note that this tag is only relevant if A Balanced Diet's default value generator is turned on with the `generateGroupsForEmptyItems` option in the server config (enabled by default). Otherwise, food groups rely solely on the item's tagging information rather than its crafting components.

### `diet:special_food`

Adding items to this tag forcibly adds food groups to the item regardless of whether it is considered edible or not. This is useful for items like cakes that are essentially blocks that proxy food items only when placed and interacted with. The cake itself is not edible but it should still provide information about its food groups, so it should be placed in this tag in addition to its food group tags in order to provide that information. The tooltip for such foods will only display its food groups and not the value provided (since such information cannot be obtained directly from the item itself).

## Example

To change tags, you'll need to create a datapack see [Creating a Data Pack](Home#creating-a-data-pack) for the steps on how to do that. Once that's complete, you'll need to create a few nested folders. Inside your `data` folder, create a folder called `diet`, then another folder in `diet` called `tags`, then another in `tags` called `items`.

Inside this folder, which should be at `[datapack-root]/data/diet/tags/items`, you'll need to create a tag file. Create a new file named after your group's name. If you're adding to a group called `fruits`, name it `fruits.json`

In that file, copy this text:

```json
{
  "replace": false,
  "values": []
}
```

This is the tag file. `replace` dictates whether you're just adding tags or completely overriding them. I recommend leaving this `false` unless you know what you're doing. `values` is where you list all of the items that you want to add to the group. For example, if you'd like to add an item called `"examplemod:pizza"`:

```json
{
  "replace": false,
  "values": ["examplemod:pizza"]
}
```

You can put as many values as you want here, but they must all be comma separated inside the brackets. Like so:

```json
{
  "replace": false,
  "values": ["examplemod:pizza", "examplemod:cheese"]
}
```

To check the registry name of an item, toggle advanced tooltips in-game using F3+H and hover over the item.

If you want to **remove** items from a tag, Forge provides an additional `remove` array:

```json
{
  "replace": false,
  "values": ["examplemod:pizza", "examplemod:cheese"],
  "remove": ["examplemod:fish"]
}
```

You can verify that you've properly added the item to the group by looking at the item's tooltip, where it will list the food groups it belongs to.
