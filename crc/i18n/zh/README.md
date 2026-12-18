# crc

纯 MoonBit 实现的循环冗余校验库，同时支持 Native、Wasm-GC、Wasm 与 JS 目标。

内置 CRC16-XMODEM、CRC16-CCITT-FALSE，以及采用并行查表优化的 CRC32 与 CRC32C，并提供增量流式计算器与 GF(2) 矩阵合并接口。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/crc",
}
```

一次性计算或分块增量计算并合并校验和：

```moonbit
// 一次性计算 CRC16-XMODEM、CRC32 与 CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// 分块增量计算后复位复用
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// 无需原文即可将两段数据的校验和合并
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## 算法与特性

- 全部接口接受 `BytesView`，分片读取无需拷贝
- CRC32 与 CRC32C 使用切片查表主循环，每次迭代同时吞吐多字节以提升大块数据吞吐
- `crc32_combine` 与 `crc32c_combine` 基于 GF(2) 矩阵快速幂，在对数时间内合并分段校验和

## 接口说明

### 十六位校验

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`：一次性计算字节切片或纯 ASCII 字符串的 CRC16-XMODEM（初始值为全零，适用于集群槽位哈希）
- `crc16_ccitt(data)`：一次性计算 CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`：构造增量计算器，配合 `update(chunk)`、`finalize()`、`reset()` 使用

### 三十二位校验

- `crc32(data)` / `crc32c(data)`：一次性计算 IEEE 802.3 与 Castagnoli 校验和
- `Crc32::ieee()` / `Crc32::castagnoli()`：构造增量计算器，配合 `update(chunk)`、`finalize()`、`reset()` 使用
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`：将相邻两段校验和合并为拼接数据的校验和

源码与测试见 [crc](https://github.com/anydb-run/api/tree/main/crc)。
