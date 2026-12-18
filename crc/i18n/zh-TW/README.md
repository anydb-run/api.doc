# crc

以純 MoonBit 實作的循環冗餘校驗庫，同時支援 Native、Wasm-GC、Wasm 與 JS 目標。

內建 CRC16-XMODEM、CRC16-CCITT-FALSE，以及採用並行查表優化的 CRC32 與 CRC32C，並提供增量流式計算器與 GF(2) 矩陣合併介面。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/crc",
}
```

一次性計算或分區塊增量計算並合併校驗和：

```moonbit
// 一次性計算 CRC16-XMODEM、CRC32 與 CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// 分區塊增量計算後重設並複用
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// 無需原文即可將兩段資料的校驗和合併
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## 演算法與特性

- 所有介面皆接受 `BytesView`，分片讀取無需拷貝
- CRC32 與 CRC32C 使用切片查表主迴圈，每次迭代同時處理多個位元組，以提升大批量資料的吞吐量
- `crc32_combine` 與 `crc32c_combine` 基於 GF(2) 矩陣快速冪，在對數時間內合併分段校驗和

## 介面說明

### 十六位校驗

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`：一次性計算位元組切片或純 ASCII 字串的 CRC16-XMODEM（初始值為全零，適用於叢集槽位雜湊）
- `crc16_ccitt(data)`：一次性計算 CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`：建立增量計算器，搭配 `update(chunk)`、`finalize()`、`reset()` 使用

### 三十二位校驗

- `crc32(data)` / `crc32c(data)`：一次性計算 IEEE 802.3 與 Castagnoli 校驗和
- `Crc32::ieee()` / `Crc32::castagnoli()`：建立增量計算器，搭配 `update(chunk)`、`finalize()`、`reset()` 使用
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`：將相鄰兩段校驗和合併為拼接後資料的校驗和

原始碼與測試請見 [crc](https://github.com/anydb-run/api/tree/main/crc)。
