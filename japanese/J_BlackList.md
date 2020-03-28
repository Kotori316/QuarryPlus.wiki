# Black List for machines

QuarryPlusなどの採掘機械はブラックリストに登録されたものを無視します。

## How to modify blacklist

ブラックリストはJsonファイルから読み込まれます。Jsonの場所は次の表の通りです。

| Minecraft | Json Location                                                |
| --------- | ------------------------------------------------------------ |
| 1.12.2    | `config/quarryplus/blacklist.json`                           |
| 1.15.2    | `(データパックのid)/quarryplus/blacklist/blacklist.json` in data pack |

Jsonファイルはオブジェクトの配列であるか、1つのオブジェクトである必要があります。(一番下の例を参照)
各オブジェクトは`id`メンバーが必要で、`id`固有の設定値があります。

`id`は下の表にあるものが使用できます。

| id                           | 説明                 | 固有の設定値                  |
| ---------------------------- | --------------------------- | ------------------------------ |
| `quarryplus:blacklist_air`   | 空気                   | なし                           |
| `quarryplus:blacklist_name`  | ブロック | `name`: ブロックのRegistry name |
| `quarryplus:blacklist_modid` | modで追加されるすべてのブロック | `modID`: そのModのid |
| `quarryplus:blacklist_ores`  | すべての鉱石            | なし                           |
| `quarryplus:blacklist_tag`   | (1.15.2のみ) タグに含まれるブロック | `tag`: タグの名前              |

## 例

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

