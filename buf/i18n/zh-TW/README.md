# buf

零拷貝可擴充位元組緩衝、滑動串流讀取緩衝與大小端整數讀寫函式庫，同時支援 Native、Wasm-GC、Wasm 與 JS 目標。

以 `FixedArray[Byte]` 作為底層連續儲存，寫側 `ByteBuf` 提供內聯整數寫入與原位回填，讀側 `ReadBuf` 提供均攤線性時間的滑動視窗與零拷貝整型、ASCII、UTF-8 及行定界符檢索，並在閒置回落時縮容歸還記憶體。

## 使用範例

在 `moon.pkg` 中匯入：

```moonbit
import {
  "anydb/api/buf",
}
```

使用 `ByteBuf` 組裝二進位訊息並回填長度，使用 `ReadBuf` 串流式解析資料封包：

```moonbit
// 依容量提示建立寫入緩衝，依序寫入識別碼、佔位長度與負載
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// 使用滑動讀取緩衝增量讀取欄位與行定界符
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## 介面說明

### 寫入緩衝

- `ByteBuf(capacity?)`：依可選初始容量建立寫入緩衝
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：查詢已寫入位元組數、底層容量與 `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：複用緩衝、調整長度或在閒置時縮容
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：附加單位元組、定長陣列片段、`BytesView`、UTF-8 文字與零分配十進制整數
- `utf8_byte_length(text)`：零分配計算與 `write_string_utf8` 位元組一致的 UTF-8 長度
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：小端整型附加與原位回填
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：大端整型附加與原位回填
- `view()` / `to_bytes()`：傳回已寫入區間的零拷貝 `BytesView` 或匯出不可變 `Bytes`

### 滑動讀取緩衝

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：建立帶常駐容量與閒置回收上限的串流讀取緩衝
- `push(chunk)` / `consume(n)` / `clear()`：附加分片、前移消費視窗，並在超限後消費歸零時縮容回常駐容量
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：查詢未讀視窗、支援下標讀取、零拷貝視圖切片與位元組擷取
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：無拷貝大端與小端整數讀取
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：基於 SWAR 的零分配有符號十進制 ASCII 整數解析與溢位校驗
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：零拷貝 ASCII 檢驗、忽略大小寫比對與字串解碼
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：搜尋單位元組、CRLF 與空行分隔位置

### 固定緩衝與文字位元組轉換工具

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：讀取 `BytesView` 指定偏移處的整數
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：面向 `FixedArray[Byte]` 的小端直接讀寫
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 位元組與單位元組 JS 字串雙向轉換

## 效能評測

${ ./bench.md }

評測原始碼與繪圖指令碼見 [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)。
