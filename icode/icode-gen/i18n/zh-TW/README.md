# icode-gen

`anydb/icode` 的靜態代碼生成命令列工具，基於 `moonbitlang/parser` 官方語法解析 `#icode.*` 外部屬性並生成零反射編解碼代碼。

## 安裝

```bash
moon install anydb/icode/icode-gen
```

預設安裝到 `~/.moon/bin/icode-gen`。

## 命令列用法

在專案根目錄或指定目錄執行：

```bash
# 掃描目前目錄並生成或更新 *.icode.mbt
icode-gen

# 只掃描指定套件或檔案
icode-gen src/model.mbt lib/

# 檢查生成檔案是否為最新（適合 CI，過期時傳回非零退出碼）
icode-gen --check
```

## 設定與註解

在使用 `#icode.*` 的套件目錄下配置 `moon.pkg`（兩段式外部工具屬性天然零警告，無需屏蔽任何編譯器告警）：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` 會自動讀取套件目錄的 `moon.pkg` 中的 `@別名`（預設為 `@icode`；若直接匯入 `"anydb/icode/lib"` 且無別名，則使用 `@lib`）。

支援的類型與欄位註解：

- `#icode._`：同時生成編碼器與解碼器
- `#icode.encode` / `#icode.decode`：僅生成編碼或僅生成解碼邏輯（可單獨或組合標註）
- `#icode.default`（標在結構體或尾部欄位）：允許解碼舊資料時依 `Default::default()` 填滿缺失的尾部欄位
- `#icode.default(expr)`（標在欄位）：缺失欄位使用自訂預設表達式初始化
- `#icode.skip`：跳過該欄位的序列化與反序列化

## 目錄掃描規則

`icode-gen` 只會處理一般的 `.mbt` 原始碼，並跳過 `*.icode.mbt`、`*_test.mbt` 和 `*_wbtest.mbt`。掃描時會自動跳過以下建置、相依與隱藏目錄，且不會追蹤符號連結，以避免因懸空連結而出錯：

- 所有以 `.` 開頭的目錄（如 `.git`、`.mooncakes`、`.repos`、`.agents`）
- `_build`、`target`、`node_modules`、`doc`、`_tmpl` 以及 `*.dSYM` 除錯符號目錄
