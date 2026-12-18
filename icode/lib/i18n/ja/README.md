# icode/lib

MoonBitの列形式バイナリシリアライズ・デシリアライズ用コアライブラリ。Native（LLVM）とWasm-GCの2ターゲットに対応。

同種のフィールドを列単位で再編成・圧縮し、小型化と高スループットの両立を実現。Rust版`icode`のリトルエンディアン形式プロトコルとの互換性を維持します。

## パフォーマンス評価

${ ./bench.md }

## インストールと使用例

依存関係とコード生成ツールをインストールします：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg` でランタイムをインポートします（`#icode.*` は MoonBit の外部ツール属性名前空間に属し、コンパイラ警告は発生しません）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

構造体または列挙型に `#icode._` 属性を追加し、`icode-gen` を実行して `*.icode.mbt` のエンコード/デコードコードを生成した後、直接呼び出します：

```moonbit
// 直接エンコードとデコード
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// 出力バッファを再利用してメモリ割り当てを削減
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// デコード長のカスタム上限設定（悪意ある不正入力の防止）
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## コアインターフェース

- `encode`：`Encode`を実装した値を決定論的なリトルエンディアン形式のバイトストリームにシリアライズ
- `encode_with_out`：`Out`バッファを再利用してシリアライズ
- `decode`：デフォルトの上限で`Decode`を実装した値をデコード。失敗時は`IcodeError`をスロー
- `decode_with_limit`：カスタム列長上限でデコード
- `Out::new` / `Out::clear`：再利用可能なエンコードバッファの作成とリセット
- `IcodeError`：デコードエラーenum（範囲外、エンコードの不正、UTF-8検証失敗、重複キーを含む）
