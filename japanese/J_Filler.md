# 使用する前に

1.12.2版と1.18.1版のみに実装。
この機械はBuildCraftのフィラーを参考にして作られたものです。しかし、細かな動作やアニメーションは実装していません。

# 1.12.2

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

# 1.18.1

## How to use

1. フィラーを設置してください。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.47.29.png)
2. 設置したいブロックを入れてください。右クリックでGUIが開きます。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.56.57.png)
3. マーカーを設置して範囲を決めてください。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.57.22.png)
4. GUIの`FillAll`か`FillBox`を押すと動作を開始します。  
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.57.32.png)
   ![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.57.39.png)

# Modes

現在，2つのモードがあります。

## Fill All

![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.58.53.png)
範囲内すべてにブロックを設置するモードです。

## Fill Box

![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/filler/2022-02-07_15.59.50.png)
枠を作るようにブロックを設置するモードです。

# Tips

* エンチャントできません。
* 15 FE/tで動きます。内部のエネルギー容量は1000 FEです。
* 1 tickに1回動作します。
* ブロックが設置できない場所には設置しません。
  * モブがいる場所には設置しません。
    * モブが移動すると設置しようとします。
* クラッシュ防止のためいくつかの種類のブロックは設置できません。
  * 松明やコンパレータなどのデコレーション用ブロック
  * ブロックエンティティが設定されているチェストやかまどなどのブロック
