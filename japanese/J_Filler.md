## 使用する前に

1.12.2版のみに実装。
この機械はBuildCraftのフィラーを参考にして作られたものです。しかし、細かな動作やアニメーションは実装していません。

## How to use

1. Configで`DisableFiller`を`false`にしましょう。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2020-02-25_23.35.05.png)
2. 作成しましょう。レシピは以下の写真の通りです。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2020-02-25_23.38.36.png)
3. 設置しましょう。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2020-02-25_23.36.46.png)
4. マーカーで範囲を決めましょう。範囲の大きさには特に制限はありません。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2020-02-25_23.37.01.png)
5. 右クリックでGUIを開き、右上からモードを決めましょう。現在は範囲内をすべて埋める`FillAll`モードと箱状にブロックを設置する`FillBox`モードがあります。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2020-02-25_23.37.12.png)
6. フィラーのインベントリに設置できるアイテムを入れると設置をはじめます。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2020-02-25_23.37.46.png)  
   この例では設置するブロックがQuarryPlusのフレーム、`FillBox`モードです。

## Specifications
* エンチャントはできません。
* 初期設定ではブロックを設置するのに400 RF必要です。コンフィグで変えられます。
* 最大速度は1 block / 1 tick
* モジュール用のインベントリがありますが、Fuel Moduleのみ入れられます。
* 設置場所にMobなどが存在するとブロックを設置しません。
* **設置できないブロックを設置しようとした場合クラッシュする可能性があります。十分注意してください。**
* エネルギーは容量が50000 RF、受け入れ量が50000 RF/tです。
