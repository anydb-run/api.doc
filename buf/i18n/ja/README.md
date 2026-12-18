# buf

ゼロコピー対応の拡張可能バイトバッファ、スライディングストリーム読み込みバッファ、およびリトル/ビッグエンディアン整数読み書きライブラリ。Native、Wasm-GC、Wasm、JS の各ターゲットに対応。

`FixedArray[Byte]` を基盤の連続ストレージとして使用。書き込み側の `ByteBuf` は整数のインライン書き込みとインプレース書き戻しを提供し、読み込み側の `ReadBuf` は償却線形時間のスライディングウィンドウおよびゼロコピーによる整数・ASCII・UTF-8・行区切り文字の検索を提供し、アイドル時にメモリを縮小して返却する。

## 使用例

`moon.pkg` 内でインポート：

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` でバイナリメッセージを組み立てて長さを後書き込みし、`ReadBuf` でデータパケットをストリーム解析：

```moonbit
// 容量ヒントに基づき書き込みバッファを作成し、識別子、プレースホルダー長、ペイロードを順に書き込む
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// スライディング読み込みバッファを使用して、フィールドと行区切り文字をインクリメンタルに読み込む
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## インターフェース説明

### 書き込みバッファ

- `ByteBuf(capacity?)`：オプションの初期容量で書き込みバッファを作成
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：書き込み済みバイト数、基盤の容量、および `FixedArray[Byte]` を照会
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：バッファを再利用、長さを調整、またはアイドル時に縮小
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：単一バイト、固定長配列の断片、`BytesView`、UTF-8 テキスト、および割り当てなしの10進整数を追記
- `utf8_byte_length(text)`：`write_string_utf8` と同じバイト数になる UTF-8 長を割り当てなしで計算
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：リトルエンディアン整数の追記とインプレース書き戻し
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：ビッグエンディアン整数の追記とインプレース書き戻し
- `view()` / `to_bytes()`：書き込み済み範囲のゼロコピー `BytesView` を返すか、不変の `Bytes` をエクスポート

### スライディング読み込みバッファ

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：常駐容量とアイドル時回収上限を持つストリーム読み込みバッファを作成
- `push(chunk)` / `consume(n)` / `clear()`：チャンクを追記、消費ウィンドウを前方に移動し、上限超過後に消費がゼロになった時点で常駐容量へ縮小
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：未読ウィンドウを照会、インデックス読み込み、ゼロコピービューのスライス、およびバイト抽出に対応
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：コピーなしのビッグエンディアンおよびリトルエンディアン整数読み込み
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR による割り当てなしの符号付き10進 ASCII 整数解析とオーバーフローチェック
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：ゼロコピー ASCII 検証、大
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：単一バイト、CRLF、空行の区切り位置を検索

### 固定バッファとテキストバイト変換ツール

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView` の指定オフセットから整数を読み取る
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` 向けリトルエンディアン直接読み書き
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 バイトと 1 バイト JS 文字列の双方向変換

## パフォーマンス評価

${ ./bench.md }

評価用ソースコードとプロットスクリプトは [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) を参照してください。
