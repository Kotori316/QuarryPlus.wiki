Config entries
--

**(EntryName) (Type) = (Default value)**

* DEBUG Boolean = false  
デバッグモードを有効にします。 ログに５秒間で使用したエネルギー量を表示するようになります。

* DisableFrameChainBreak Boolean = false  
フレームが連鎖的に破壊されないようにします。 `java.lang.StackOverflowError`でQuarryなどがクラッシュした時に一時的に無効にできます。

* EnableChunkDestroyerFluidHandler Boolean = false  
ChunkDestroyerで回収した液体を取り出せるようになります。 falseでは回収した液体を内部に保持しません。

* NoEnergy Boolean = false  
すべての機械がエネルギーなしで動作するようになります。簡単な動作確認に便利です。置いた瞬間動作が始まるので注意。

* PlacerOnlyPlaceFront Boolean = true  
PlacerPlusが正面だけにブロックを置くようになります。falseにすると６方向全てにブロックを置きます。ブロックの向きとは一体何だったのか。

* PumpAutoStart Boolean = false  
AdvancedPumpが設置されてすぐ動作を開始するようになります。もちろんエネルギーは必要ですが。falseではGUIを開いて"start"をクリックするまで開始しません。GUIで設定を変えたい時にどうぞ。

* ~~RecipeDifficulty Double = 2.0, requires 0 < this  
[WorkbenchPlus](J_WorkbenchPlus)でアイテムを作成する際の材料の量を変更します。この値が大きければたくさんのアイテムが要求され、ネザースターなんかも必要に。バランス調整にお使いください。~~  
**この項目が使われることはありません。**

* NewRecipeDifficulty Int = 2, requires 0 < this  
[WorkbenchPlus](J_WorkbenchPlus)でアイテムを作成する際の材料の量を変更します。

* RemoveBedrock Boolean = false  
ChunkDestroyerが岩盤整地をするようになります。せっかく大穴開けたのに下がデコボコでは使いにくいので。さらに、BreakerPlusが本来破壊できない岩盤などのブロックを破壊できるようになります。

* RemoveOnlySource Boolean = false  
PlumPlusが水流や溶岩流を除去するようになります。液体流がなくなるまで時間がかかる液体があり、消えるまでQuarryが動作を停止したままになるためこの仕様に。[See this issue](https://github.com/Kotori316/QuarryPlus/issues/12). trueではオリジナル版(1.7.10)と同じように動作。

* SpawnerControllerEntityBlackList Array\[String\] =   
\<  
  minecraft:ender_dragon  
  minecraft:wither  
\>  
このリストにあるエンティティはSpawner ControllerのGUIに表示されなくなります。

* PowerSetting  
[See here for more detail](http://mcmods.yogpc.com/ja_JP/qp/Readme.html). 機械が消費するエネルギーの量を決定します。

* Machines
個々の機械の有効、無効を設定できます。Trueで無効、Falseで有効です。
    * DisableSpawnerController Boolean = false  
Spawner Controllerを無効にします。 [説明はこちら](J_SpawnerController)。 ブロックは削除されませんがレシピがなくなり、機能しなくなります。
    * DisableChunkDestroyer Boolean = false    
ChunkDestroyerを無効にします。 レシピと機能がなくなります。
