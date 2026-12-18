# heap

純粋な MoonBit 実装の汎用二分最小ヒープとインデックス付き最小ヒープライブラリ。外部依存ゼロで、Native、Wasm-GC、Wasm、JS の各ターゲットに対応します。

`MinHeap` は軽量な優先度付きキューと線形時間の Floyd ヒープ構築を提供し、`IndexedHeap` は世代とエポックの検証付き `Handle` を通じて任意の要素の対数時間での削除と優先度更新をサポートします。非同期タイマーのスケジューリングや接続のアイドル時切断に適しています。

## 使用例

`moon.pkg` でインポートします：

```moonbit
import {
  "anydb/api/heap",
}
```

通常の最小ヒープと動的に削除・更新可能なインデックス付き最小ヒープを使用します：

```moonbit
// 線形時間でインプレースにヒープを構築し、最小要素を取り出す
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// IndexedHeap を使用して、いつでもキャンセルや優先度調整が可能なタスクハンドルを管理する
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## 設計と特徴

- シフトダウンとシフトアップに穴移動を採用し、1回の交換ごとの配列への書き戻し回数を削減します
- `IndexedHeap` は空きスロットスタックで内部ストレージを再利用し、要素を削除する際に参照を即座にクリアして GC による回収を可能にします
- `Handle` にはスロットの世代とクリアエポックが保持され、既に削除またはクリアされたハンドルが新たに書き込まれたエントリに誤って操作を及ぼすのを防ぎます

## インターフェース説明

### 汎用最小ヒープ

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`：`Compare` またはカスタム比較関数で空ヒープを作成
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`：線形時間でヒープを構築
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`：ヒープへの挿入、取り出し、および単回のシフトダウンによるヒープトップ置換

### インデックス付き最小ヒープ

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`：インデックス付き最小ヒープを作成
- `push(val)`：要素を挿入し、位置特定に使用できる不透明な `Handle` を返します
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`：最小エントリの取得または取り出し
- `remove(handle)` / `update(handle, val)`：ハンドルを指定して対数時間でノードを削除または更新しヒープの順序を再調整。ハンドルが無効な場合は `None` を返します
- `length()` / `is_empty()` / `clear()`：要素数の確認とクリア・リセット（旧ハンドルの無効化）

ソースコードとテストは [heap](https://github.com/anydb-run/api/tree/main/heap) を参照してください。
