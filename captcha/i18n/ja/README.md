# captcha

流光粒子によるクリック認証コードの生成・検証ライブラリ。Native、Wasm、Wasm-GC、JS の各ターゲットに対応。

チャレンジ画像は動的な WebP アニメーションとしてレンダリングされます。内部では [webp](https://github.com/anydb-run/api/tree/main/webp) に依存して非可逆アニメーションエンコードを行い、[blake3](https://github.com/anydb-run/api/tree/main/blake3) による決定論的な鍵派生と WyRand 擬似乱数ストリームによって、ステートレスなヒット領域が Rust 実装と座標ごとに一致することを保証します。

## 使用例

`moon.pkg` で以下のようにインポートします。

```moonbit
import {
  "anydb/api/captcha",
}
```

認証コードを生成し、インタラクティブなヒントをレンダリングして、非同期で永続化・保存しつつ、ユーザーのクリックを検証します。

```moonbit
// I/O を行わない純粋関数形式（ホスト側で非同期ストレージを独自に制御する場合に適しています）
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// ホストが非同期でストレージに書き込み、検証時に seed をアトミックに削除した後、クリック座標を照合します
@captcha.verify_clicks(cfg, salt, seed, clicks)

// 非同期 Store 形式（コルーチンのサスペンド/再開によるバックエンドストレージへの接続に対応）
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// チャレンジを生成し、非同期で store に書き込みます（ttl_s~ 秒の期限付き）
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips は順序付きの SVG ヒントグラフィック、ch.rounds[0].webp は動的 WebP バイトストリームです

// 検証時に seed のアトミックな del(seed) 消費がトリガーされ、検証後にシードが無効化されます
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

独立した関数でヒット領域を導出するか、1 ラウンド分のチャレンジを生成します。

```moonbit
// 検証用の座標のみを導出し、画像レンダリングは実行しません
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// 指定されたラウンドのインタラクティブグラフィックと動的 WebP を独立してレンダリングします
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## インターフェース説明

### 非同期ストレージ契約

- `Store`：コルーチンによる非同期の1回限りのチャレンジ状態を保存するトレイト。`async fn put(Self, Bytes, ttl_s~ : Int32)`（シードと秒単位の有効期限を書き込み）と `async fn del(Self, Bytes) -> Bool`（アトミックに削除し、シードが有効だったかどうかを返す）を備えています。
- `MemStore(max_entries?, now_ms?)`：メモリマップ型の `Store` 参考実装。最大エントリ数とカスタムクロックコールバックに対応します。

### 生成と検証のエントリポイント

- `Config` / `Config::default()`：キャンバス幅・高さ、エンコード品質、有効期限、ラウンド数、ヒット許容範囲を設定します。
- `create_challenge(cfg, salt, seed)`：I/O を行わない純粋関数。全ラウンドを含む `Challenge` を生成します。
- `verify_clicks(cfg, salt, seed, clicks)`：I/O を行わない純粋関数。追加の割り当てなしでクリック座標と円形領域へのヒット状態を検証します。
- `Captcha(store, salt, config?)`：デプロイ用のソルト `salt`、オプションの `Config`、ストレージバックエンドをバインドし、パラメータを検証します。
- `Captcha::create_with_seed(seed)`：非同期で `Challenge` を生成し、`put(seed, ttl_s~)` を通じて `store` に書き込みます。
- `Captcha::verify(seed, clicks)`：アトミックな `del(seed)` 消費呼び出しをトリガーし、クリック座標を検証します。
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`：決定論的なレイアウトアルゴリズムに基づき、すべての `Target`（中心座標とヒット半径）を返し、座標がヒット範囲内にあるかを判定します。
- `generate_round(cfg, salt, seed, round_idx)`：1 ラウンド分の `Round` 画像と SVG ヒントを独立してレンダリングします。

### 定数とエラー

- `SALT_LEN`、`SEED_LEN`、`DEFAULT_TTL_S`、`DEFAULT_MAX_SEEDS`、`MAX_ROUND`：ソルト長、シード長、デフォルトの有効期限、デフォルトの最大キャッシュシード数、最大ラウンド数の制約です。
- `CaptchaError`：`InvalidConfig`、`InvalidRound`、`InvalidLength`、`VerifyFail`、`Expired`、`WebpEncode`、`StoreError(String)` を定義し、`message()` メソッドを提供します。

## アーキテクチャ設計

- 決定論的な暗号学的鍵派生：[blake3](https://github.com/anydb-run/api/tree/main/blake3) の `hash_uint64_block` を使用し、スカラーレジスタ内で追加の割り当てなしにシードを派生。`WyRand` と組み合わせることで、バックエンドを越えたヒット座標の一致を保証します。
- 天光背景と粒子のバッチ処理：粒子の分布は構造体配列で正弦・余弦の位相成分を事前計算します。Native バックエンドでは C/SIMD 拡張によって ARM64 NEON と x86_64 AVX2 の天光描画および分岐のない光斑ブレンディングを高速化。その他のバックエンドではスカラーまたは SWAR パスを実行し、エンベロープボックスに基づいて不可視範囲を除去します。

## パフォーマンス評価

${ ./bench.md }

ベンチマークプログラムと実行時間分析の設定は [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) を参照してください。
