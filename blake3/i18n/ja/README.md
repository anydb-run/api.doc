# blake3

BLAKE3 暗号ハッシュおよびチャンクMerkle部分木検証ライブラリ。インターフェースと動作は Rust の [b3_tree](https://github.com/u220/b3_tree) 仕様に互換。

一括ハッシュ、ストリーム方式のインクリメンタルダイジェスト、XOF による任意長拡張出力、鍵付きメッセージ認証、コンテキスト鍵派生、各チャンク部分ハッシュコールバックおよびストリーム方式のチャンクマージ（`Merger`）に対応。Native ターゲットでは ARMv8 NEON と x86_64 AVX-512F+BW / AVX2 の実行時ディスパッチ C 拡張を有効化し、Wasm ターゲットでは SIMD128 並列圧縮を有効化、Wasm-GC と JS ターゲットではアロケーションゼロのスカラーレジスタ実装を実行。

## 使用例

`moon.pkg` でインポートします：

```moonbit
import {
  "anydb/api/blake3",
}
```

標準ダイジェスト、鍵付きハッシュ、チャンクごとのインクリメンタルマージを計算：

```moonbit
// 標準的な一括ハッシュとスライスハッシュ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// キー付き認証とコンテキストキー派生
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// 各チャンク部分ハッシュを一括出力。リジュームとチャンク検証に利用
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// オフセット位置の単一データチャンク部分ハッシュを独立計算し、順にマージしてルートハッシュを復元
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ストリーム方式のインクリメンタルハッシュ、各チャンク部分ハッシュコールバック、ストリーム方式のルートマージ：

```moonbit
// 標準的なストリーミング書き込みと拡張出力（XOF）
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ストリーム書き込み時にチャンク境界で部分ハッシュコールバックをトリガー
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ストリームマージャーで部分ハッシュを順に投入しルートハッシュを復元
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## インターフェース説明

### 基本ダイジェストとキーモード

- `empty_hash()`：空入力に対応する標準 BLAKE3 ダイジェストを返す
- `hash(data)`：`BytesView` の標準ダイジェストを計算
- `hash_xof(data, out_len)`：指定されたバイト長の拡張出力ダイジェストを生成します
- `keyed_hash(key, data)`：鍵を使用して BLAKE3-MAC を計算
- `derive_key(context, key_material)`：ドメイン分離コンテキスト文字列に基づいて鍵を派生
- `hash_uint64_block(m0, ..., m15, block_len)`：メッセージレジスタに格納された単一チャンクをアロケーションゼロで圧縮し、リトルエンディアン先頭 64 ビット整数を返す

### チャンク部分木と並列マージ

- `hash_with(data, on_block, block_size?)`：2 のべき乗のチャンクサイズで走査し、各チャンクの `(offset, block_len, sub_hash)` を出力してルートハッシュを返す
- `hash_blocks(data, block_size?)`：`(root_hash, block_hashes)` タプルを返す
- `part_hash(offset, is_only, data, block_size?)`：`offset` アラインメント位置の単一チャンクデータ部分ハッシュを独立計算（総長が 1 チャンク以下の場合 `is_only = true` を設定）
- `merge_root(hashes)`：順序付きの各チャンク部分ハッシュを一括マージしてルートダイジェストを復元
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`、ストリーム方式で部分ハッシュをインクリメンタルマージ

### ストリーミング増分計算と定数

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：各種ストリームハッシャーを構築
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：`BytesView` データをインクリメンタル追加、ダイジェストを抽出、または状態をリセット
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：標準長さ定数
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`、`message()` メソッドを提供

## パフォーマンス評価

${ ./bench.md }

ベンチマーク用ソースコードとプロットスクリプトは [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) を参照。
