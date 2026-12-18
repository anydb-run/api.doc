# blake3

BLAKE3 密码学哈希与分块 Merkle 子树校验库，接口与行为兼容 Rust [b3_tree](https://github.com/u220/b3_tree) 规范。

支持一次性哈希、流式增量摘要、XOF 任意长度扩展输出、密钥消息认证、上下文密钥派生、每块子哈希回调与流式分块归并（`Merger`），在 Native 目标启用 ARMv8 NEON 与 x86_64 AVX-512F+BW / AVX2 运行时分发 C 扩展，在 Wasm 目标启用 SIMD128 并行压缩，在 Wasm-GC 与 JS 目标运行零分配标量寄存器实现。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/blake3",
}
```

计算标准摘要、密钥哈希与按分块增量归并：

```moonbit
// 标准一次性哈希与切片哈希
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// 密钥认证与上下文密钥派生
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// 一次性输出每块子哈希，用于断点续传与分块校验
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// 独立计算偏移处单个数据块的子哈希，再有序归并还原根哈希
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

流式增量哈希、每块子哈希回调与流式根归并：

```moonbit
// 标准流式写入与扩展输出（XOF）
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// 流式写入并按块边界触发子哈希回调
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// 使用流式归并器按序推入子哈希还原根哈希
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## 接口说明

### 基础摘要与密钥模式

- `empty_hash()`：返回空输入对应的标准 BLAKE3 摘要
- `hash(data)`：计算 `BytesView` 的标准摘要
- `hash_xof(data, out_len)`：生成指定字节长度的可扩展输出摘要
- `keyed_hash(key, data)`：使用密钥计算 BLAKE3-MAC
- `derive_key(context, key_material)`：基于域分离上下文字符串派生密钥
- `hash_uint64_block(m0, ..., m15, block_len)`：对装入消息寄存器的单块执行零分配压缩并返回小端序前 64 位整数

### 分块子树与并行归并

- `hash_with(data, on_block, block_size?)`：按 2 的幂分块大小遍历输出每块 `(offset, block_len, sub_hash)` 并返回根哈希
- `hash_blocks(data, block_size?)`：返回 `(root_hash, block_hashes)` 元组
- `part_hash(offset, is_only, data, block_size?)`：独立计算 `offset` 对齐位置处单块数据的子哈希（总长度不大于单块时设 `is_only = true`）
- `merge_root(hashes)`：一次性将有序的每块子哈希归并还原出根摘要
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`，流式增量归并子哈希

### 流式增量计算与常量

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：构造各类流式哈希器
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：增量追加 `BytesView` 数据、提取摘要或重置状态
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：标准长度常量
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`，提供 `message()` 方法

## 性能评测

${ ./bench.md }

评测源码与绘图脚本见 [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)。
