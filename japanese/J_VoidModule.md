This module remove items mined by Quarry.
For Chunk Destroyer, a config option `removeCommonMaterialsByCD` exists, but it can't be edited in server world.
So, player may deal with a large amount of materials such as Cobblestone, Stone, Deepslate, etc.
Register items you don't want to get, then this module remove these items when quarry gets them.

# How to Use

## Craft

This item can be crafted in WorkbenchPlus in default.
See JEI or REI to get the recipe.

## Register Items

Right click a block with this item in your hand to open GUI.
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/void_module/2023-01-31_19.14.27.png)

There are 18 slots to register items.
To register items, put the item into the slot.
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/void_module/2023-01-31_19.15.25.png)

The slots work as inventory whose max stack size is 1, so the items are not consumed.
After closing GUI, the tooltip of this item shows current registered items.
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/void_module/2023-01-31_19.15.34.png)

## Insert to Machine

Open GUI of machine and add this item into the module slot.
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/void_module/2023-01-31_19.15.57.png)

Machines can accept multiple void modules.
Then, the settings are combined.
All items registered to the module are removed.

## Effect of this Module

Run Quarry with this module, and get the output.
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/void_module/2023-01-31_19.17.05.png)

This screenshot shows the output items of quarry with Void Module, which contains Stone, Cobblestone, Dirt and Grass Block.
These registered items are removed before they are transferred to adjacent inventory.
