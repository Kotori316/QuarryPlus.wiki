# QuarryPlus Tutorials

## 1 初めのQuarry

まず初めにSolid Fuel Quarryを作成することから始めましょう。この機械は石炭や木炭といった燃料で動きます。この段階での目標は9つのダイアモンドや金などのWorkbenchPlusを作成するのに必要な資材を集めることです。Quarryが採掘した資源は隣のチェストなどに排出されます。
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/solid_quarry/2020-03-19_15.11.50.png)


## 2 QuarryPlusのアイテム作成

WorkbenchPlusではQuarryPlusで追加される様々なアイテムを作成できます。追加されたレシピはJEIで確認できます。
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/workbench/2018-01-10_20.08.32.png)

まずは3つMarker Plusを作成することをお勧めします。これはQuarryの採掘範囲を決めるためのアイテムです。このマーカーでは最大256x256ブロックの範囲を指定できます。

次はより高性能なQuarryPlusを作りましょう。Solid quarryは低速で，エンチャントも機能追加も出来ません。QuarryPlusでは資源をFortuneやSilktouch付きで回収できます。作成するにはたくさんのダイアモンドやエンダーパールがいくつか必要になります。Solid quarryがダイアモンドを集めてくれるはずなので，あとはエンダーパールを集めるだけです。

## 3 QuarryPlus

![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/new_quarry/2019-09-15_23.57.51.png)
次の世代の採掘器のQuarryPlusが使えるようになりました。燃料の代わりにこの機械はFE (or RF, EU, MJ...)のエネルギーを消費し動作します。Quarryが採掘したアイテムは隣のチェストなどに送られます。

Quarryの稼働中に液体ブロック(水や溶岩)が残ったままになっているのには気づいていますか。Pump Moduleは液体を除去できます。Quarryを右クリックするとGUIが開くので，モジュールを入れてください。モジュールでQuarryの機能が拡張されます。Pump Moduleは採掘範囲内の液体を回収し隣のタンクに排出します。Exp Pump Moduleは範囲内の経験値オーブや鉱石を採掘した際の経験値を回収します。Exp Pump Moduleを持って右クリックするとたまった経験値を得られます。ほかにも様々なモジュールがあります。

## 4 QuarryPlusを速くする

機械にエンチャントしましょう。 2 machines, "EnchantMover" and "Book EnchantMover", can move enchantments from items to machines. EnchantMover moves from Diamond tools and BookMover from Enchanted Books. 
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/mover/2018-01-10_20.04.42.png)

QuarryPlus can be enchanted and machine digs blocks with the enchantment. You can get Diamond Ore with Silktouch or many Diamonds with Fortune. The Efficiency makes the work faster. The Unbreaking will reduce energy quarry consumes. Efficiency V, Unbreaking III, Fortune III QuarryPlus will give you a large amount of resources and a big hole in the world.

Other machines can also be enchanted. You can see all enchantable machines in JEI, the page of EnchantMover. In general, Efficiency makes the work faster. Unbreaking reduces the energy machine requires. 

## 5 最速なQuarry

1チャンク15秒で掘りたいですか?ChunkDestroyerを使ってみましょう。デフォルトではコンフィグで無効化されているので`common.machines.ChunkDestroyer`を`false`に変えてください。ChunkDestroyerには範囲を決定する独自のGUIがあります。GUIの数字はチャンク単位です。黄色い線で採掘範囲が表示されます。
![](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/advquarry/2018-05-26_10.33.07.png)
Efficiency V, Unbreaking IIIで最速になります。QuarryPlusと同様にモジュールでの機能拡張ができます。もともと液体も除去するようになっているのでPump Moduleは使えません。