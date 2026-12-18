# anydb/icode

Native（LLVM）と Wasm-GC の双ターゲット向け MoonBit カラム形式バイナリ・シリアライズ/デシリアライズライブラリ。Rust 版 `icode` および JS 版 `@i18n.site/icode` とリトルエンディアンワイヤプロトコルのバイト単位の相互運用性を保持。

同種フィールドをカラム単位で再構成し、ビット圧縮、PFOR 異常パッチ、文字列セグメント辞書、v128 SIMD / スカラー・チャネルを組み合わせて、高スループットと低エンコードサイズを両立。

## インストールと設定

プロジェクトにランタイム依存を追加し、コード生成コマンドラインツールをインストール：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

エンコード・デコードが必要なパッケージディレクトリで `moon.pkg` を設定します（MoonBit の外部ツール属性名前空間 `#icode.*` を採用しており、コンパイラ警告はゼロ、警告を無効にする必要はありません）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## クイックスタート

構造体または列挙型に `#icode._` を付与します（または `#icode.encode` / `#icode.decode` を個別に付与）：

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen` を実行して同ディレクトリに `*.icode.mbt` のシリアライズ/デシリアライズコードを生成（CI 検証モードでは `icode-gen --check` を使用）：

```bash
icode-gen
icode-gen --check
```

ビジネスコード内で直接シリアライズまたはデシリアライズ：

```moonbit
// 直接的なエンコードとデコード
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// 出力バッファを再利用してメモリ割り当てを削減
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// デコード長上限のカスタマイズ（悪意のある不正入力を防止）
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## モジュール構成

- `anydb/icode/lib`：コアのカラム形式バイナリ・ランタイム（`Encode`、`Decode`、`Out`、`IcodeError`、SIMD とスカラー圧縮デコーダー）
- `anydb/icode/ast`：`moonbitlang/parser` に基づく `#icode.*` 構文の解析とコード生成ライブラリ
- `anydb/icode/icode-gen`：独立実行可能なコード生成ツール `icode-gen`、ソースコードをスキャンして `*.icode.mbt` を生成

## パフォーマンス評価

`log`、`mesh`、`minecraft_savedata`、`mk48` の4組のベンチ

- `moonbitlang/protobuf` 比：2ターゲットのシーリアライズ幾何平均スループット 16.5x 向上（Native 31.0x、Wasm-GC 8.8x）、逆シーリアライズ 10.8x 向上（Native 8.9x、Wasm-GC 13.0x）、元データサイズ 57.5% 削減
- `core/json` 比：2ターゲットのシーリアライズ幾何平均スループット 23.6x 向上（Native 33.1x、Wasm-GC 16.8x）、逆シーリアライズ 28.8x 向上（Native 26.7x、Wasm-GC 31.1x）、元データサイズ 87.6% 削減

![MoonBit シーリアライズ・逆シーリアライズスループット比較（Native と Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit のエンコードサイズ比較（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
