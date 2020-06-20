# 1.12.2

**How to use**
--

1. Place the machine. It will face you.
![s1](images/placer/2018-02-02_15.26.56.png)

2. Use wrench or stick to change to rotate and make the machine face the direction you want to "click" or place something.
![s2](images/placer/2018-02-02_15.27.15.png)

3. Right click to open GUI and move items and blocks.
![s3](images/placer/2018-02-02_15.30.48.png)

4. Send RS signal.
![s4](images/placer/2018-02-06_15.00.23.png)

5. ~~Let's summon wither as many as possible!~~
![s5](images/placer/2018-02-06_15.17.06.png)


**Tips**
--

* This machine use items following the order as below picture shows. If using item is not accepted (returned value != EnumActionResult.SUCCESS) , it uses next item. Even empty stack will be used as air block and try to open GUI.

![s6](images/placer/2018-02-06_15.07.14.png)

* This block is not enchantable.

# 1.15.2
This block will place block when RS signal turned to Active and break block when RS turned to Inactive.

Right click with Redstone Torch to change modes.
* PLUSE
* PLUSE PLACE ONLY
* PLUSE BREAK ONLY