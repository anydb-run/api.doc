# crc

純粋な MoonBit で実装された CRC（巡回冗長検査）ライブラリ。Native、Wasm-GC、Wasm、JS の各ターゲットに対応。

CRC16-XMODEM、CRC16-CCITT-FALSE を内蔵。並列テーブル参照で最適化された CRC32 と CRC32C を備え、インクリメンタルストリーム計算器および GF(2) 行列結合インターフェースを提供。

## 使用例

`moon.pkg` でインポート：

```moonbit
import {
  "anydb/api/crc",
}
```

一括計算、またはチャンク単位のインクリメンタル計算でチェックサムを結合：

```moonbit
// CRC16-XMODEM、CRC32、CRC32C を一括計算
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// チャンク単位でインクリメンタル計算後、リセットして再利用
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// 元データなしで 2 つのデータ断片のチェックサムを結合
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## アルゴリズムと特徴

- 全インターフェースが `BytesView` を受け渡し、スライス読み取り時にコピー不要
- CRC32 と CRC32C はスライステーブル参照のメインループを採用し、1 イテレーションで複数バイトを処理して大容量データのスループットを向上
- `crc32_combine` と `crc32c_combine` は GF(2) 行列の高速べき乗法に基づき、対数時間で断片化チェックサムを結合

## インターフェース解説

### 16 ビット検査

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`：バイトスライスまたは純粋な ASCII 文字列の CRC16-XMODEM を一括計算（初期値は全 0。クラスタースロットのハッシュに利用可能）
- `crc16_ccitt(data)`：CRC16-CCITT-FALSE を一括計算
- `Crc16::xmodem()` / `Crc16::ccitt()`：インクリメンタル計算器を生成し、`update(chunk)`、`finalize()`、`reset()` と組み合わせて使用

### 32 ビット検査

- `crc32(data)` / `crc32c(data)`：IEEE 802.3 と Castagnoli のチェックサムを一括計算
- `Crc32::ieee()` / `Crc32::castagnoli()`：インクリメンタル計算器を生成し、`update(chunk)`、`finalize()`、`reset()` と組み合わせて使用
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`：隣接する 2 つのチェックサムを結合し、連結データ全体のチェックサムを算出

ソースコードとテストは [crc](https://github.com/anydb-run/api/tree/main/crc) を参照。
