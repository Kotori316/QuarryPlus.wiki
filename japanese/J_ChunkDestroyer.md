**Tips**
--
* この機械は以下のブロックをアイテム化することなく削除します。
miecraft:stone, 
minecraft:cobblestone, 
minecraft:dirt, 
minecraft:grass, 
minecraft:netherrack,
minecraft:sandstone,
minecraft:red_sandstone.

* シルクタッチがついているとき葉ブロック(treeLeaves)に対しては、はさみを使うようにふるまいます。他modの葉ブロックを壊した際に変なアイテムになることを防ぐため。
(シルクタッチのピッケルなどで黄昏の森の葉ブロックを壊すとたまに変なアイテムになります。)

**How to use**
--

0. Configの"ChunkDestroyer"をfalseにします。GUIからは変更できず、メモ帳などでのみ変更可能です。~~コンフィグのGUIから変更できます。~~
    ![s0](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/config_enable.png)

1. Chunk Destroyerを設置します。採掘範囲を示す黄色い線が表示されます。
    ![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.32.14.png)

2. Chunk Destroyerを右クリックしてGUIを開きます。
    ![s2](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.32.28.png)

3. "+"や"-"をクリックして採掘範囲を変更します。黄色い線も同時に動きます。    
   上 - 北, 下 - 南, 右 - 東, 左 - 西
   ![s3](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.33.07.png)

4. エネルギーを供給するとフレームの設置を始めます。Configの"No Energy"がtrueの時は棒かBCのレンチでクリックしてください。
    ![s4](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.36.19.png)  
    フレームの建設中
    ![s5](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.36.30.png)

5. 採掘を開始します。
    ![s6](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.37.54.png)

----
自動搬出できるパイプをつなげると液体を搬出できます。(BCのパイプ+エンジンなど)
![s8](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.42.43.png)

**Enchantment**
--
* Efficiency - 1tickあたりの受け入れエネルギー量を増やします。20000 RF/tほど消費するので、効率強化Vでないとまともに動かない。
* Unbreaking - 省エネ。IIIでないと70000 RF/tの消費
* Fortune - 採掘に幸運を適用します。焼き石などを消去するときには必要エネルギーは増えません。
* Silk touch - Silktouchを適用します。

