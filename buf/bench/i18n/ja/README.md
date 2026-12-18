# buf/bench

高性能バイトバッファとゼロコピー・スキャンのベンチマークスイート。[buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` と `ReadBuf`）を、標準ライブラリの `@buffer.Buffer`、`BytesView`、およびスカラー解析実装と比較します。

## 実行方法

Native または Wasm-GC 環境で release ベンチマークを実行します：

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ベンチマークスクリプトを実行し、比較チャートやホットスポットの分析結果を出力します：

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## 評価項目

- `push_u32_le_4k` / `push_u64_le_4k`：リトルエンディアンの32ビットおよび64ビット符号なし整数をバッチ書き込み
- `push_bytes_64k` / `push_utf8_4k`：大規模バイトスライスの追加と ASCII/UTF-8 文字列のエンコード書き込み
- `frame_mux_4k`：長さの書き戻し（`patch_uint32_le`）を伴う複数フレームのバイナリパケット多重化書き込み
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf` による単一バイト（`\n`）および改行コード（`\r\n`）の高速スキャン
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` による ASCII 10進整数のバッチ解析
