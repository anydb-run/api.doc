# ihash

基於 AES 輪函數與多層 SIMD 樹形折疊的高速雜湊、XOF 與可跳轉金鑰流函式庫，行為對齊 Rust [ihash](https://github.com/u220/ihash) 協定，各後端目標輸出比特一致。

Native 目標採用 ARMv8 Crypto AES 與 x86_64 AVX-512 VAES / AES-NI（執行時分發，標量回退相容無硬體指令的處理器），Wasm 目標啟用 SIMD128 VPERM AES，Wasm-GC 與 JS 目標執行零堆配置 T-Table AES，提供多寬度摘要、`Hasher` 增量雜湊與支援 `seek` / `fork` 的 `Stream` 金鑰流讀取器。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/ihash",
}
```

計算多種位寬摘要、增量寫入以及派生確定性金鑰流：

```moonbit
// 一次性計算 64 位與 256 位摘要
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// 增量流式寫入多種標量與位元組切片
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// 建立可隨機定位（seek）與分支（fork）的金鑰流
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## 介面說明

### 摘要計算

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`：接收零拷貝 `BytesView` 並可選指定 `seed`，計算不同寬度的小端摘要
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`：面向 `FixedArray[Byte]` 的零拷貝摘要介面

### 增量寫入與流式金鑰

- `Hasher`：`Hasher(seed?)`、`reset()`、`write_byte`、`write_uint16`、`write_uint32`、`write_uint64`、`write_uint128`、`update(view)`、`finalize`、`finalize_uint128`
- `Stream`：`Stream(data, seed?)`、`from_root(root)`、`root()`、`position()`、`seek(pos)`、`fork(label)`、`fill(dst, offset?, length?)`、`fill_uint64(dst, offset?, length?)`、`xor_in_place(buf, offset?, length?)`、`next_uint64()`

## 效能評測

${ ./bench.md }

評測原始碼與繪圖指令碼見 [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)。
