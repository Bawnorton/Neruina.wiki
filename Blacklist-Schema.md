# Blacklist System

Some mods or modpacks may want items or blocks to hard crash instead of being suspended ensuring their users send them the crash reports.

## Config File

Opt-out of Neruina's handling by creating a `<modid>/neruina/blacklist.json` file in your `data` folder or in a datapack.

## Fields
| Field | Type | Description |
| --- | --- | --- |
| `namespaces` | optional | Namespaces to ignore |
| `entities` | optional | Entity ids to ignore |
| `blocks` | optional | Block ids to ignore (for random ticks) |
| `block_entities` | optional | Block entity type ids to ignore (for regular ticks) |
| `items` | optional | Item ids to ignore |

### Example:
```json5
{
    "namespaces": [
         "minecraft", // any block, item or entity belonging to the base game will cause a hard crash
         "some_mod_id"
    ],
    "block_entities": [
         "minecraft:campfire", // this would be redundant as the namespace is already included
         "some_mod_id:troublesome_machine",
         "other_mod_id:troublesome_machine"
    ],
    "items": [
         "some_mod_id:a_broken_compass"
    ]
}
```