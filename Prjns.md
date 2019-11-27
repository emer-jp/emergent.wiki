[Prjn](https://godoc.org/github.com/emer/emergent/emer#Prjn) は2つの [レイヤー](https://godoc.org/github.com/emer/emergent/emer#Layer) につながっています。投射パターンについての情報は，[prjn パッケージの doc](https://godoc.org/github.com/emer/emergent/prjn) を参照してください。
Prjnは，すべての接続（`Synapsyes`）の情報を保持している。また，受信側である`RecvLay()`と送信側である`SendLay()`の内部での接続関係についてのインデックスも保持している。
接続のパターンは，`Pattern()`の中にあり，それは`prjn.Pattern`に固有のものの一つである。`prjn.Pattern`は，ユニット間の接続が全接続（`Full connectivity`）あるいは一対一接続（`OneToOne connectivity`）などのような接続の固有パターンを計算している。

# Accessing an existing Prjn


（翻訳中）

The pattern of connectivity is in the Pattern() which is a specific instance of the interface prjn.Pattern, that computes a specific pattern of connectivity such as Full connectivity, or OneToOne connectivity between units, etc.
Accessing an existing Prjn

For a given recv Layer, to find the projection from a layer named Sender, do this (assuming a leabra type):

pj := recv.RcvPrjns.SendName("Sender").(*leabra.Prjn)

(you could also use the RecvPrjns() method instead of the equivalent RcvPrjns field -- no real diff)

There is an equivalent version for going the other way:

pj := send.SndPrjns.RecvName("Receiver").(*leabra.Prjn)

Note that the Prjn is shared between the two sides -- i.e., the receiver list in RcvPrjns and the sender list in SndPrjns both contain pointers to the same underlying Prjn object.
Specific prjn types
UnifRnd

UnifRnd has field values for the probability of connection and a RndSeed field -- if you want different patterns of connectivity, you need to update that field with a new random seed, and then do Build on the network -- e.g., to copy from a Sim RndSeed into a specific prjn, something like this:

pj.Pattern().(*prjn.UnifRnd).RndSeed = ss.RndSeed