新しいQuarryにはモジュールを入れるためのインベントリがあります。今まではアタッチメントの機械を隣に設置して機能を増やしていましたが、モジュールを入れるだけで同じことができるようになりました。各モジュールはアタッチメントの機械を単体クラフトで入手できます。

## How to use

1. マーカーで採掘する範囲を決めます。  
![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-15_23.57.41.png)
2. Quarryを設置します。  
![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-15_23.57.51.png)
3. モジュールを入れます。  
    モジュールは入れなくても動作します。アタッチメントの機械はここで設置しましょう。
    ![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-15_23.58.12.png)
4. 動作開始します。  
    Quarryはエネルギーを供給すると動作を開始します。 FE, RF, MJ, EUを受け取ることができます。  
    ![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-15_23.58.50.png)
    ![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-15_23.59.20.png)
5. アイテムは隣のチェストに移されます。  
     ![2019-09-16_00.15.12](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-16_00.15.12.png)
6. Pump Moduleなどで回収した液体は隣のタンクなどに移されます。  
     ![2019-09-16_00.18.13](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-16_00.18.13.png)

## Tips

### Y-Setter

Y-Setterで採掘の深さを設定することができます。
![2019-09-16_00.00.18](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-16_00.00.18.png)

深さはインベントリのGUIに表示されます。
![2019-09-16_00.00.23](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-16_00.00.23.png)

### Torch Module

Torch Moduleはモジュールの一つで、採掘した範囲に自動的に松明を設置していきます。
![2019-09-16_00.19.09](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-16_00.19.09.png)

### Fuel Module

Fuel Moduleには2つの種類があり、普通のものとクリエイティブ専用のものがあります。前者は40 RF/tを供給します。クリエイティブ用のものは2,000,000,000 RF/tです。

### Bedrock Module

コンフィグの`RemoveBedrock`が有効な時に岩盤を破壊します。(1 <= y <= 5の範囲) 岩盤の破壊には通常よりも多くのエネルギーが必要になります。`CollectBedrock`が有効でシルクタッチのエンチャントがついているときは岩盤をアイテムとして回収できます。