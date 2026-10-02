This page explains how to create and customize diet suites and their effects.

## Overview

Diet suites are collections of food groups and effects. The effects get applied to a player based on the value of their food groups. Players can only have one diet suite at a time, but an instance can have as many diet suites as it needs. Suites exist on a per-player basis so players can have a different suite than another (see [Switching Suites](#switching-suites)).

Suites are divided into food groups and effects. Effects are further divided into conditions, attribute modifiers, and status effects (called potion effects in game).

## Directory

Diet suites are defined as `.json` files located in the `data/[namespace]/diet/suites/` folder of the datapack.

The file name is the suite's ID. An ID can be any lowercase string with no special characters. To customize or replace the default diet suite, name the file `builtin.json`. The default suite can be changed with the server config's `defaultSuite` option.

> [!NOTE]
> `[namespace]` should be replaced by the namespace chosen for this portion of the datapack. If this is part of a mod, the namespace is usually the mod ID. If this is part of a user-defined datapack, the namespace can be any lowercase string with no special characters.

## Fields

The suite's `.json` file includes a top-level JSON object that holds three potential fields.

| Field     | Type     | Default | Required | Description                                                                                      |
|-----------|----------|---------|----------|--------------------------------------------------------------------------------------------------|
| `replace` | boolean  | `false` | No       | If true, the file will override suites of the same ID instead of adding them together.           |
| `groups`  | string[] | `[]`    | No       | An array of food group IDs (see [Customizing Food Groups](Customizing-Food-Groups)).             |
| `effects` | object[] | `[]`    | No       | An array of effects to apply to the player (see [Customizing Effects](#customizing-effects)).    |

## Customizing Effects

Dietary effects are attribute modifiers or status effects applied to players when certain conditions are met. Each effect entry is divided into three components: conditions, attribute modifiers, and status effects. Effects can have multiple conditions, attribute modifiers, and status effects tied to a single entry.

> [!WARNING]
> Each effect needs at least one condition and at least one attribute modifier, status effect, or notification. If any effect is missing these, the whole suite file will fail to load and print an error to the log.

### Conditions

A condition is an entry defining a test that needs to pass in order to activate the corresponding effect. There can be multiple conditions for a single effect, and all conditions must pass in order to activate the effect.

```json
{
  "effects": [
    {
      "conditions": [
        {
          "groups": ["sugars", "proteins"],
          "match": "all",
          "above": 0.8,
          "below": 1.0
        }
      ]
    }
  ]
}
```

#### Fields

| Field    | Type     | Default | Required | Description                                                                                                  |
|----------|----------|---------|----------|--------------------------------------------------------------------------------------------------------------|
| `groups` | string[] | `[]`    | No       | The IDs of the food groups that this condition tests against (see [Customizing Food Groups](Customizing-Food-Groups)). |
| `above`  | decimal  | `0.0`   | No       | A decimal value between `0.0` and `1.0` that indicates the lower bound that the value must be at or above.   |
| `below`  | decimal  | `1.0`   | No       | A decimal value between `0.0` and `1.0` that indicates the upper bound that the value must be at or below.   |
| `match`  | string   | `"any"` | No       | The match method used for the condition testing.                                                             |

Possible `match` values:
- `"all"` - Condition passes if all the groups meet the threshold.
- `"any"` - Condition passes if any of the groups meet the threshold.
- `"average"` - Condition passes if the average value of the groups meets the threshold.
- `"none"` - Condition passes if none of the groups meet the threshold.
- `"every"` - Condition passes if at least one group meets the threshold. In addition, each group past the first that meets the threshold adds the `increment` of every attribute modifier and status effect in the entry.
  - Example: If three groups pass an `"every"` test, then a Strength I status effect (`power` of `0`, default `increment` of `1`) becomes Strength III.

### Attribute Modifiers

An attribute modifier represents a direct modifier to an entity attribute. For more information on attributes, see [the attributes page](https://minecraft.wiki/w/Attribute) on the Minecraft Wiki.

```json
{
  "effects": [
    {
      "attributes": [
        {
          "name": "minecraft:generic.movement_speed",
          "operation": "multiply_base",
          "amount": 0.25
        }
      ]
    }
  ]
}
```

#### Fields

| Field       | Type    | Default          | Required | Description                                                                                                     |
|-------------|---------|------------------|----------|-----------------------------------------------------------------------------------------------------------------|
| `name`      | string  | —                | Yes      | The namespaced registry name of the entity attribute to apply this entry on.                                    |
| `operation` | string  | `"add"`          | No       | The type of operation to perform on the entity attribute.                                                       |
| `amount`    | decimal | `1.0`            | No       | The amount to use for the operation on the attribute modifier.                                                  |
| `increment` | decimal | Same as `amount` | No       | The amount added for each additional group that passes an [`"every"` condition](#conditions) beyond the first.  |

Possible `operation` values:
- `"multiply_total"` - Increment the attribute by (value * amount)
- `"multiply_base"` - Increment the attribute by (base * amount)
- `"add"` - Increment the attribute by the amount

List of vanilla Minecraft entity attribute names:
- Max Health - `"minecraft:generic.max_health"`
- Knockback Resistance - `"minecraft:generic.knockback_resistance"`
- Movement Speed - `"minecraft:generic.movement_speed"`
- Attack Damage - `"minecraft:generic.attack_damage"`
- Attack Knockback - `"minecraft:generic.attack_knockback"`
- Attack Speed - `"minecraft:generic.attack_speed"`
- Armor - `"minecraft:generic.armor"`
- Armor Toughness - `"minecraft:generic.armor_toughness"`
- Luck - `"minecraft:generic.luck"`

### Status Effects

A status effect represents a status effect applied to an entity.

```json
{
  "effects": [
    {
      "status_effects": [
        {
          "name": "minecraft:hunger",
          "power": 2
        }
      ]
    }
  ]
}
```

#### Fields

| Field       | Type    | Default | Required | Description                                                                                                    |
|-------------|---------|---------|----------|----------------------------------------------------------------------------------------------------------------|
| `name`      | string  | —       | Yes      | The namespaced registry name of the status effect to apply.                                                    |
| `power`     | integer | `0`     | No       | The strength of the status effect, where `0` is level I, `1` is level II, and so on.                           |
| `increment` | integer | `1`     | No       | The power added for each additional group that passes an [`"every"` condition](#conditions) beyond the first.  |

## Example

```json
{
  "replace": false,
  "groups": [
    "fruits",
    "grains",
    "proteins",
    "sugars",
    "vegetables"
  ],
  "effects": [
    {
      "attributes": [
        {
          "name": "minecraft:generic.max_health",
          "operation": "add",
          "amount": 2.0
        }
      ],
      "conditions": [
        {
          "groups": ["proteins", "fruits", "vegetables", "grains"],
          "match": "all",
          "above": 0.8,
          "below": 1.0
        }
      ]
    },
    {
      "status_effects": [
        {
          "name": "minecraft:hunger",
          "power": 2
        }
      ],
      "conditions": [
        {
          "groups": ["sugars"],
          "match": "all",
          "above": 0.8,
          "below": 1.0
        }
      ]
    }
  ]
}
```

This file specifies these effects for the diet suite:
- `2.0` additional `max_health` when `all` the `proteins`, `vegetables`, `grains`, and `fruits` food groups are above 80% (`0.8`) and below or equal to 100% (`1.0`)
- `hunger` at power `2` (Hunger III) when `sugars` is above 80% (`0.8`) and below or equal to 100% (`1.0`)

## Built-in Diet Suite

This is the built-in diet suite that is configured by default, aptly named `builtin`.

<details>
<summary>builtin.json</summary>

```json
{
  "replace": false,
  "groups": [
    "fruits",
    "grains",
    "proteins",
    "sugars",
    "vegetables"
  ],
  "effects": [
    {
      "attributes": [
        {
          "name": "minecraft:generic.max_health",
          "operation": "add",
          "amount": 2.0
        },
        {
          "name": "minecraft:generic.attack_damage",
          "operation": "add",
          "amount": 2.0
        },
        {
          "name": "minecraft:generic.attack_speed",
          "operation": "multiply_total",
          "amount": 0.1
        }
      ],
      "notification": {
        "notification_id": "all_80_100",
        "notification_sets": ["all_positive", "positive"],
        "message": "notification.diet.all_80_100",
        "trigger": "enter",
        "default_frequency": "once"
      },
      "conditions": [
        {
          "groups": ["proteins", "fruits", "vegetables", "grains"],
          "match": "all",
          "above": 0.8,
          "below": 1.0
        }
      ]
    },
    {
      "attributes": [
        {
          "name": "minecraft:generic.max_health",
          "operation": "add",
          "amount": 2.0
        },
        {
          "name": "minecraft:generic.knockback_resistance",
          "operation": "add",
          "amount": 0.10
        },
        {
          "name": "minecraft:generic.armor_toughness",
          "operation": "add",
          "amount": 1.0
        }
      ],
      "conditions": [
        {
          "groups": ["proteins", "fruits", "vegetables", "grains"],
          "match": "every",
          "above": 0.8,
          "below": 1.0
        }
      ],
      "notification": {
        "notification_id": "any_80_100",
        "notification_sets": ["any_positive", "positive"],
        "message": "notification.diet.any_80_100",
        "trigger": "enter",
        "default_frequency": "once"
      },
      "quality": "#00FF00"
    },
    {
      "attributes": [
        {
          "name": "minecraft:generic.movement_speed",
          "operation": "multiply_base",
          "amount": 0.25
        }
      ],
      "status_effects": [
        {
          "name": "minecraft:hunger",
          "power": 3
        }
      ],
      "conditions": [
        {
          "groups": ["sugars"],
          "match": "all",
          "above": 0.8,
          "below": 1.0
        }
      ],
      "notification": {
        "notification_id": "sugars_80_100",
        "notification_sets": ["sugars_negative", "negative"],
        "message": "notification.diet.sugars_80_100",
        "trigger": "enter",
        "default_frequency": "always"
      },
      "quality": "#FF0000"
    }
  ]
}
```

</details>
