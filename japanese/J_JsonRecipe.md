# How to write Json to add WorkbenchPlus recipe.

これは一例です。最新の例は毎回の起動時に自動的に`config/quarryplus/defaultrecipes`に作成されます。
```json
{
  "id": "quarryplus:nd",
  "type": "quarryplus:workbench_recipe",
  "ingredients": [
    [
      {
        "type": "forge:ore_dict",
        "ore": "plankWood",
        "count": 64
      },
      {
        "item": "minecraft:gold_ingot",
        "data": 0,
        "count": 1
      }
    ],
    {
      "item": "minecraft:redstone",
      "data": 0,
      "count": 8
    }
  ],
  "energy": 400.0,
  "showInJEI": true,
  "result": {
    "item": "minecraft:diamond",
    "data": 0,
    "count": 1
  },
  "conditions": [
    {
      "type": "forge:mod_loaded",
      "modid": "quarryplus"
    }
  ]
}

```

ファイルのほとんどは不定形レシピのものと同じです。`count`タグをすべてのingredientにつける必要があることに注意してください。
各部分の説明は[このページ](https://kotori316.blog.fc2.com/blog-entry-24.html)を参照してください。
