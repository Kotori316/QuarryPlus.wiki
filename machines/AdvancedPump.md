**How to use**
--
1. Place the pump block above fluid or lake.
![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.13.png)

2. Right click to open GUI. Turning on "Frame" is useful to prevent fluid flowing by placing quarry frame on the edge of pump area.
![s2](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.19.png)

3. Click "Start" and send energy.
![s3](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.22.png)

4. Connect fluid pipe and tanks to get fluid.
![s4](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.52.png)


**Enchantment**
--
* Efficiency makes the capacity of internal fluid tank bigger.   
Capacity is given by `128 * 1000 * (efficiencyLevel + 1)`.  
In a tick, this pump try to fill up with fluid so it works as fast as capacity/1000 buckets per a tick.

* Unbreaking reduces energy to collect liquid.  

  | Level | Require energy       |
  | ----- | -------------------- |
  | 0     | 10 MJ                |
  | 1     | 8 MJ                 |
  | 2     | 6 MJ                 |
  | 3     | 4 MJ = 40 RF = 10 EU |

* Fortune expands the area to gather liquid.  

  | Level | Range     |
  | ----- | --------- |
  | 0     | 32 blocks |
  | 1     | 64        |
  | 2     | 96        |
  | 3     | 128       |

* Silktouch  
False (Range = 32)  
![s5](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.45.00.png)
True (Range = 32)  
![s6](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.49.46.png)
