# lb

MoonBitのみで実装された負荷分散・指数バックオフのアルゴリズムライブラリ。外部依存はゼロで、Native、Wasm-GC、Wasm、JSの各ターゲットをサポートします。

平滑化重み付きラウンドロビン、等確率・重み付きランダムシャッフル、ジッター付き打ち切り指数バックオフの各アルゴリズムを切り出し、システムクロックや乱数ソースに依存しないため、決定論的な単体テストやクロスプラットフォームでの再利用が容易です。

## 使用例

`moon.pkg`でインポートします：

```moonbit
import {
  "anydb/api/lb",
}
```

指数バックオフと平滑化重み付きラウンドロビンのスケジューラを設定します：

```moonbit
// attempt回目の再接続遅延を計算し、上限で頭打ちにしたうえでジッター戦略を適用
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// 重みに基づいて平滑化重み付きラウンドロビンスケジューラを作成
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// 候補ノードのスライスに対し、フェイルオーバー順序をインプレースで計算
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## アルゴリズムと特徴

- `Swrr`は、すべてのノードの重みが等しい場合、カーソルによる定数時間のラウンドロビンという高速パスを使用します。重みが等しくない場合も平滑な分布を維持し、重みの大きいノードが連続して集中的に選択されるのを防ぎます
- `Swrr::order_subset`、`uniform_shuffle`、`weighted_shuffle`はいずれも、インデックス範囲を指定したインプレースの並べ替えに対応しており、追加のスライス割り当ては行いません
- `Backoff::delay_ms`は、ビット演算で上限を切り詰め、`Int64`演算でシフトオーバーフローを防止し、ジッターの`None`、`Full`、`Equal`に対応します

## インターフェースの説明

### 打ち切り指数バックオフ

- `Jitter`：ジッターモードの列挙型（`None`、`Full`、`Equal`）
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`：設定を構築し、バックオフ時間をミリ秒単位で計算

### 平滑化重み付きラウンドロビンとシャッフル

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`：スケジューリング状態の構築とリセット
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`：次のノードの選択、または候補スライスの優先順位付けを実行
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`：非復元の等重みおよび重み付きシャッフル

### エラー型

- `LbError`：`InvalidBackoff`と`InvalidWeights`を含み、`message()`メソッドを提供

ソースコードとテストについては、[lb](https://github.com/anydb-run/api/tree/main/lb)を参照してください。
