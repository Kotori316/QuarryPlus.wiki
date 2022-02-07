A machine to place blocks in a specific area.

# How to use

1. Place the machine into the world.  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.47.29.png)
2. Put blocks to the inventory. You can open GUI by right click.  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.56.57.png)
3. Place a marker to select area. I recommend to use Flex Marker.  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.57.22.png)
4. Push `FillAll` or `FillBox` in GUI to start work.  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.57.32.png)
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.57.39.png)

# Modes

Currently, there are 2 modes of filler work.

## Fill All

![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.58.53.png)

## Fill Box

![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.59.50.png)

# Tips

* You can't enchant this machine.
* Uses 15 FE/t in default. Internal capacity is 1000 FE.
* Places 1 block per a tick.
* Filler doesn't place block where the block can't be placed due to some reason.
  * If there is a mob, block will not be placed.
    * After the mob moved, filler tries to place the block again.
* This filler can't place some kind of blocks.
  * Decoration blocks like Torch, Comparator.
  * Blocks which have Block Entity like Chest, Furnace.
