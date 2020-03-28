# Black List for machines

Mining machines **ignore** blocks registered in blacklist.

## How to modify blacklist

The blacklist is loaded from a json file.

| Minecraft | Json Location                                                |
| --------- | ------------------------------------------------------------ |
| 1.12.2    | `config/quarryplus/blacklist.json`                           |
| 1.15.2    | `(datapack id)/quarryplus/blacklist/blacklist.json` in data pack |

The json must be an array of objects or a single object. In each object, there must be a string value, `id` and other specific data.

This table shows allowed values of `id` .

| id                           | Description                 | Specific data                  |
| ---------------------------- | --------------------------- | ------------------------------ |
| `quarryplus:blacklist_air`   | Air block                   | None                           |
| `quarryplus:blacklist_name`  | A block                     | `name`: Registry name of block |
| `quarryplus:blacklist_modid` | All block added by the mod  | `modID`: id of the mod.        |
| `quarryplus:blacklist_ores`  | All ores                    | None                           |
| `quarryplus:blacklist_tag`   | (1.15.2 only) blocks in tag | `tag`: tag name                |

## Example

```json
[
  {
    "id": "quarryplus:blacklist_air"
  },
  {
    "id": "quarryplus:blacklist_name",
    "name": "minecraft:white_wool"
  },
  {
    "id": "quarryplus:blacklist_modid",
    "modID": "ic2"
  },
  {
    "id": "quarryplus:blacklist_ores"
  },
  {
    "id": "quarryplus:blacklist_tag",
    "tag": "forge:stone"
  }
]

```

