# icode/lib

MoonBit 列式二進位序列化與反序列化核心庫，針對 Native（LLVM）與 Wasm-GC 雙目標設計。

同類欄位按列重組壓縮，兼顧小體積與高吞吐量，並與 Rust 版 `icode` 維持小端序線協議一致。

## 效能評測

${ ./bench.md }

## 安裝與使用範例

安裝依賴與程式碼產生工具：

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

在 `moon.pkg` 中匯入執行階段（`#icode.*` 屬於 MoonBit 外部工具屬性命名空間，零編譯器警告）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

在結構體或列舉上加上 `#icode._` 標記，執行 `icode-gen` 產生 `*.icode.mbt` 編解碼程式碼後直接呼叫：

```moonbit
// 直接編碼與解碼
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// 複用輸出緩衝區減少記憶體配置
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// 自訂解碼長度上限（防惡意畸形輸入）
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## 核心介面

- `encode`：將實作了 `Encode` 的值序列化為確定性小端序位元組流
- `encode_with_out`：複用 `Out` 緩衝區進行序列化
- `decode`：使用預設上限解碼實作了 `Decode` 的值，失敗時拋出 `IcodeError`
- `decode_with_limit`：使用自訂欄長度上限進行解碼
- `Out::new` / `Out::clear`：建立與重設可複用的編碼緩衝區
- `IcodeError`：解碼錯誤枚舉（包含越界、編碼畸形、UTF-8 驗證失敗、重複鍵等）
