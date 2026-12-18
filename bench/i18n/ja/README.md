# bench

サブパッケージ間で共有するパフォーマンス・マイクロベンチマーク補助ライブラリ。適応型中央値タイマー、決定論的なテストデータビルダー、JSON メトリックフォーマットユーティリティを提供し、Native、Wasm、Wasm-GC、JS ターゲットに対応。

## 使用例

`moon.pkg` で導入：

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

適応型中央値タイマーを使用して同期・非同期カーネルの所要時間を計測し、統一された構造化メトリックを出力する：

```moonbit
// 決定論的な入力スライスを準備し、適応型マイクロベンチマーク計時を実行
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// バイトスループット形式で JSON メトリックを出力
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## インターフェース説明

### 適応型中央値計時

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：単一ウォームアップまたは時間予算で反復回数をキャリブレーションし、`(median_us, xor_sink)` を返す
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：非同期ワークロードのラウンドごとの中央値マイクロ秒所要時間を計測

### 決定論的データと JSON メトリック

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：ベンチマークテスト間で再現可能な疑似乱数バイト列を生成
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：標準ベンチマーク結果の JSON オブジェクトを構築

ソースコードとテストは [bench](https://atomgit.com/anydb/api/tree/main/bench) を参照。
