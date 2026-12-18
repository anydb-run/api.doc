# anydb/icode

面向 Native（LLVM）與 Wasm-GC 雙目標的 MoonBit 列式二進位序列化與反序列化函式庫，與 Rust 版 `icode` 及 JS 版 `@i18n.site/icode` 保持小端序傳輸協定逐位元組互通。

同類欄位依列重新組裝，結合位元壓縮、PFOR 異常修補、字串分段字典與 v128 SIMD / 標量通道，兼顧高吞吐量與低編碼體積。

## 安裝與設定

在專案中新增執行階段相依套件並安裝程式碼產生指令列工具：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

在需要編解碼的套件目錄中設定 `moon.pkg`（採用 MoonBit 外部工具屬性命名空間 `#icode.*`，編譯器零警告，無需關閉任何警報）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## 快速上手

在結構體或列舉上標註 `#icode._`（或單獨標註 `#icode.encode` / `#icode.decode`）：

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

執行 `icode-gen` 產生同目錄的 `*.icode.mbt` 編碼解碼程式碼（CI 驗證模式使用 `icode-gen --check`）：

```bash
icode-gen
icode-gen --check
```

在業務程式碼中直接序列化或反序列化：

```moonbit
// 直接編碼與解碼
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// 重用輸出緩衝區以減少記憶體分配
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// 自訂解碼長度上限（防止惡意畸形輸入）
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## 模組組成

- `anydb/icode/lib`：核心列式二進位執行階段（`Encode`、`Decode`、`Out`、`IcodeError`、SIMD 與標量壓縮解碼器）
- `anydb/icode/ast`：基於 `moonbitlang/parser` 的 `#icode.*` 語法分析與程式碼產生器函式庫
- `anydb/icode/icode-gen`：獨立可執行程式碼產生工具 `icode-gen`，掃描原始碼並產生 `*.icode.mbt`

## 效能評測

基於 `log`、`mesh`、`minecraft_savedata`、`mk48` 四組基準，在 Native（Apple M2 Max）與 Wasm-GC（moonrun release）下對比官方 `moonbitlang/protobuf` 與 `@json`：

- 相對於 `moonbitlang/protobuf`：雙目標序列化幾何平均吞吐量提升 16.5x（Native 31.0x、Wasm-GC 8.8x），反序列化提升 10.8x（Native 8.9x、Wasm-GC 13.0x），原始體積減小 57.5%
- 相對於 `core/json`：雙目標序列化幾何平均吞吐量提升 23.6x（Native 33.1x、Wasm-GC 16.8x），反序列化提升 28.8x（Native 26.7x、Wasm-GC 31.1x），原始體積減小 87.6%

![MoonBit 序列化與反序列化吞吐量比較（Native 與 Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit 編碼體積對比（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
