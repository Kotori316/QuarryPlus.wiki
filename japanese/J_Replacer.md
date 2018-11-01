# Quarry Replacer

1. コンフィグの"DisableReplacer"をfalseに変更しましょう。
  ![s1](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/replacer/2018-11-01_10.47.50.png)
2. 置き換え機をQuarryPlusかChunkDestroyerの隣に設置します。(図はChunkDestroyer)
  ![s2](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/replacer/2018-11-01_11.02.48.png)
3. 置き換え機の上に置き換えで設置したいブロックを置きましょう。置かなかった場合はダミーのブロックが設置されます。
  ![s3](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/replacer/2018-11-01_11.03.21.png)
4. ブロックが置き換えされました。
  ![2018-11-01_11.04.25](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/replacer/2018-11-01_11.04.25.png)
5. ブロックを設置しなかった場合のダミーブロック。ガラスと同じ見た目。
  ![2018-11-01_11.05.04](https://raw.githubusercontent.com/wiki/Kotori316/QuarryPlus/images/replacer/2018-11-01_11.05.04.png)

# Tips

* この機械にエンチャントはつけられません。
* どんなブロック(一部設置上の例外あり)でも増殖させることができます。デフォルトで無効化されているのはこのため。
* 設置できないブロックは以下の通り。
  * アイテムのないブロック(空気, ピストンの伸びている部分, ポータル, ベッド, ドア)
  * マテリアルがMaterial.CIRCUITのもの(松明, リピーター, はしご)
  * 液体(水, 溶岩, 石油)
  * TileEntity インベントリを持つものなど。

**普通設置できないブロックを設置しようとするとクラッシュすることがあります。この機械を使用する際は自己責任でお願いします。**

土や石などの立方体のブロックは置けることが多いです。おける場所が決まっているもの(花やはしご、コンパレータなど)はほぼクラッシュしました。(StackOverFlowErrorなのでブロックの更新が原因です。)また、フェンスやハーフブロックは接続処理や光源処理が重いようでカクつきやすくなりました。