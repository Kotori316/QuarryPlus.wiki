**How to use**
--
1. 回収したい液体や溶岩の上に機械を設置します。
![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.13.png)

2. 右クリックでGUIを開きます。"Frame"をonにするとフレームを設置することで範囲外の液体が流れないようになります。
![s2](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.19.png)

3. "Start"をクリックして、エネルギーを供給します。
![s3](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.22.png)

4. 液体パイプをつなげたりタンクを隣接させることで搬出ができます。
![s4](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.41.52.png)


**Enchantment**
--
* Efficiencyは内部タンクの容量を増やします。1tickあたりの最大回収量も増えます。   
容量は`128 * 1000 * (efficiencyLevel + 1)`の式で計算されます。  
1tickに最大`Capacity / 1000`バケツ(ブロック)回収します。

* Unbreakingは液体回収に必要なエネルギーを少なくします。1バケツあたりに必要なエネルギーは下の表の通りです。  

  | Level | Require energy       |
  | ----- | -------------------- |
  | 0     | 10 MJ                |
  | 1     | 8 MJ                 |
  | 2     | 6 MJ                 |
  | 3     | 4 MJ = 40 RF = 10 EU |

* Fortuneで範囲を広げることができます。下の表は半径を表します。  

  | Level | Range     |
  | ----- | --------- |
  | 0     | 32 blocks |
  | 1     | 64        |
  | 2     | 96        |
  | 3     | 128       |

* Silktouch  
Falseでは球状、Trueでは円柱状に液体がなくなる深さまで回収を続けます。  
False (Range = 32)  
![s5](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.45.00.png)
True (Range = 32)  
![s6](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advpump/2018-05-27_18.49.46.png)
