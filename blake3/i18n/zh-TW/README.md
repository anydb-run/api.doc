# blake3

BLAKE3 密碼學雜湊與分塊 Merkle 子樹校驗庫，介面與行為相容 Rust [b3_tree](https://github.com/u220/b3_tree) 規範。

支援一次性雜湊、串流增量摘要、XOF 任意長度擴展輸出、金鑰訊息驗證、上下文金鑰衍生、每塊子雜湊回呼與串流分塊合併（`Merger`），在 Native 目標啟用 ARMv8 NEON 與 x86_64 AVX-512F+BW / AVX2 執行時分發 C 擴充，在 Wasm 目標啟用 SIMD128 並行壓縮，在 Wasm-GC 與 JS 目標執行零配發標量暫存器實現。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/blake3",
}
```

計算標準摘要、金鑰雜湊與按分塊增量合併：

```moonbit
// 標準一次性雜湊與切片雜湊
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// 金鑰驗證與情境金鑰派生
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// 一次性輸出每塊子雜湊，用於中斷續傳與分塊校驗
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// 獨立計算偏移處單一資料區塊的子雜湊，再有序合併還原根雜湊
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

串流增量雜湊、每塊子雜湊回呼與串流根合併：

```moonbit
// 標準串流寫入與擴展輸出（XOF）
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// 串流寫入並按塊邊界觸發子雜湊回呼
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// 使用串流合併器按序推入子雜湊還原根雜湊
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## 介面說明

### 基礎摘要與金鑰模式

- `empty_hash()`：回傳空輸入對應的標準 BLAKE3 摘要
- `hash(data)`：計算 `BytesView` 的標準摘要
- `hash_xof(data, out_len)`：產生指定位元組長度的可擴展輸出摘要
- `keyed_hash(key, data)`：使用金鑰計算 BLAKE3-MAC
- `derive_key(context, key_material)`：基於域分離上下文字串衍生金鑰
- `hash_uint64_block(m0, ..., m15, block_len)`：對裝入訊息暫存器的單塊執行零配發壓縮並回傳小端序前 64 位整數

### 分塊子樹與並行合併

- `hash_with(data, on_block, block_size?)`：按 2 的冪次分塊大小遍歷輸出每塊 `(offset, block_len, sub_hash)` 並回傳根雜湊
- `hash_blocks(data, block_size?)`：回傳 `(root_hash, block_hashes)` 元組
- `part_hash(offset, is_only, data, block_size?)`：獨立計算 `offset` 對齊位置處單塊資料的子雜湊（總長度不大於單塊時設 `is_only = true`）
- `merge_root(hashes)`：一次性將有序的每塊子雜湊合併還原出根摘要
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`，串流增量合併子雜湊

### 串流增量計算與常數

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：建構各類串流雜湊器
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：增量追加 `BytesView` 資料、擷取摘要或重置狀態
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：標準長度常數
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`，提供 `message()` 方法

## 效能評測

${ ./bench.md }

評測原始碼與繪圖腳本見 [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)。
