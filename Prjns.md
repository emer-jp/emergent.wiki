[Prjn](https://godoc.org/github.com/emer/emergent/emer#Prjn) は2つの[Layers](https://godoc.org/github.com/emer/emergent/emer#Layer)につながっています。投射パターンについての情報は，[prjnパッケージの docs ](https://godoc.org/github.com/emer/emergent/prjn)を参照してください。 

Prjnは，すべての接続（`Synapsyes`）の情報を保持している。また，受信側である`RecvLay()`と送信側である`SendLay()`の内部での接続関係についてのインデックスも保持しています。 

接続のパターンは，`Pattern()`の中にあり，それは`interface` `prjn.Pattern`に固有のものの一つである。`interface` `prjn.Pattern`は，ユニット間の接続が全接続（`Full` connectivity）あるいは一対一接続（`OneToOne` connectivity）などのような接続の固有パターンを計算している。

# 既有のPrjnへのアクセス
指定された`recv`層に対して、`Sender`とされた層からの投影を見つけるには、以下を実行します（`leabra`タイプを想定）：

```Go
pj := recv.RcvPrjns.SendName("Sender").(*leabra.Prjn)
```
（`RcvPrjns`フィールドの代わりに` RecvPrjns()`メソッドを使用することもできます。そこに実質的な差はありません）。

他の方法を実行するための相当するバージョンがあります。
```Go
pj := send.SndPrjns.RecvName("Receiver").(*leabra.Prjn)
```
Prjnは両側で*共有*されていることに注意してください。つまり、RcvPrjnsにある受信者リストとSndPrjnsにある送信者リストの両方に、同じ基礎となる`Prjn`オブジェクトへの*ポインタ*が含まれています。

# 特殊な `prjn` タイプ

## UnifRnd
[UnifRnd](https://godoc.org/github.com/emer/emergent/prjn#UnifRnd) には、接続の確率についてのフィールド値と`RndSeed`フィールド値があります。*異なるパターンの接続が必要な場合は、そのフィールドを新しいランダムシードで更新してから*、ネットワーク上で`ビルド`を実行しましょう。たとえば、`Sim` RndSeed から特定のprjnにコピーするには、次のようにします。
```Go
pj.Pattern().(*prjn.UnifRnd).RndSeed = ss.RndSeed
```
