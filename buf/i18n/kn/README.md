# buf

ಶೂನ್ಯ-ನಕಲು ವಿಸ್ತಾರ್ಯ ಬೈಟ್ ಬಫರ್, ಸ್ಲೈಡಿಂಗ್ ಸ್ಟ್ರೀಮಿಂಗ್ ಓದು ಬಫರ್ ಮತ್ತು ಬಿಗ್/ಲಿಟಲ್-ಎಂಡಿಯನ್ ಪೂರ್ಣಾಂಕ ಓದು-ಬರವಣಿಗೆ ಲೈಬ್ರರಿ; Native, Wasm-GC, Wasm ಮತ್ತು JS ಗುರಿಗಳನ್ನು ಒಟ್ಟಿಗೆ ಬೆಂಬಲಿಸುತ್ತದೆ.

`FixedArray[Byte]` ಅನ್ನು ಅಡಿಪಾಯದ ನಿರಂತರ ಸಂಗ್ರಹಣೆಯಾಗಿ ಬಳಸುತ್ತದೆ; ಬರವಣಿಗೆ ಕಡೆಯ `ByteBuf` ಇನ್‌ಲೈನ್ ಪೂರ್ಣಾಂಕ ಬರವಣಿಗೆ ಮತ್ತು ಮೂಲ ಸ್ಥಾನದಲ್ಲೇ ಮರುತುಂಬುವ ಸೌಲಭ್ಯವನ್ನು ಒದಗಿಸುತ್ತದೆ. ಓದು ಕಡೆಯ `ReadBuf` ಸರಾಸರಿ ರೇಖೀಯ ಸಮಯದಲ್ಲಿ ಕಾರ್ಯನಿರ್ವಹಿಸುವ ಸ್ಲೈಡಿಂಗ್ ವಿಂಡೋ ಮತ್ತು ಶೂನ್ಯ-ನಕಲು ಪೂರ್ಣಾಂಕ, ASCII, UTF-8 ಹಾಗೂ ಸಾಲು-ವಿಭಜಕಗಳ ಹುಡುಕಾಟವನ್ನು ಒದಗಿಸುತ್ತದೆ; ನಿಷ್ಕ್ರಿಯ ಸಮಯದಲ್ಲಿ ಮೆಮೊರಿಯನ್ನು ಕುಗ್ಗಿಸಿ ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

## ಬಳಕೆಯ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಆಮದು ಮಾಡಿಕೊಳ್ಳಿ:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ಬಳಸಿ ಬೈನರಿ ಸಂದೇಶವನ್ನು ರಚಿಸಿ ಉದ್ದವನ್ನು ಮರುತುಂಬಿ, `ReadBuf` ಬಳಸಿ ಪ್ಯಾಕೆಟ್‌ಗಳನ್ನು ಸ್ಟ್ರೀಮಿಂಗ್ ರೀತಿಯಲ್ಲಿ ವಿಶ್ಲೇಷಿಸಿ:

```moonbit
// ಸಾಮರ್ಥ್ಯದ ಸೂಚನೆಯ ಆಧಾರದ ಮೇಲೆ ಬರವಣಿಗೆ ಬಫರ್‌ನ್ನು ಸೃಷ್ಟಿಸಿ, ಗುರುತು, ಸ್ಥಳಪಾಲಕ ಉದ್ದ ಮತ್ತು ಲೋಡ್ ಅನ್ನು ಕ್ರಮಬದ್ಧವಾಗಿ ಬರೆಯಿರಿ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ಸ್ಲೈಡಿಂಗ
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ಇಂಟರ್‌ಫೇಸ್ ವಿವರಣೆ

### ಬರವು ಬಫರ್

- `ByteBuf(capacity?)`：ಆಯ್ಕೆಯ ಆರಂಭಿಕ ಸಾಮರ್ಥ್ಯದೊಂದಿಗೆ ಬರವು ಬಫರ್ ಅನ್ನು ಸೃಷ್ಟಿಸಿ
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：ಬರೆಯಲಾದ ಬೈಟ್‌ಗಳ ಸಂಖ್ಯೆ, ಮೂಲ ಸಾಮರ್ಥ್ಯ ಮತ್ತು `FixedArray[Byte]` ಅನ್ನು ಪರಿಶೀಲಿಸಿ
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：ಬಫರ್ ಅನ್ನು ಮರುಬಳಕೆ, ಉದ್ದ ಹೊಂದಿಕೆ ಅಥವಾ ನಿಷ್ಕ್ರಿಯ ಸಮಯದಲ್ಲಿ ಸಂಕೋಚನ
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：ಏಕ-ಬೈಟ್, ಸ್ಥಿರ-ದೈರ್ಘ್ಯದ ಆರೆಯ ಅಂಶ, `BytesView`, UTF-8 ಪಠ್ಯ ಮತ್ತು ಶೂನ್ಯ-ವಿತರಣೆಯ ದಶಮಾಂಶ ಪೂರ್ಣಾಂಕಗಳನ್ನು ಸೇರಿಸಿ
- `utf8_byte_length(text)`：`write_string_utf8` ಬೈಟ್‌ಗಳಿಗೆ ಹೊಂದಾಣಿಕೆಯ UTF-8 ಉದ್ದವನ್ನು ಶೂನ್ಯ-ವಿತರಣೆಯಲ್ಲಿ ಲೆಕ್ಕಹಾಕಿ
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：ಲಿಟಲ್-ಎಂಡಿಯನ್ ಪೂರ್ಣಾಂಕ ಸೇರ್ಪಡೆ ಮತ್ತು ಮೂಲ-ಸ್ಥಾನ ಪೂರೈಕೆ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：ಬಿಗ್-ಎಂಡಿಯನ್ ಪೂರ್ಣಾಂಕ ಸೇರ್ಪಡೆ ಮತ್ತು ಮೂಲ-ಸ್ಥಾನ ಪೂರೈಕೆ
- `view()` / `to_bytes()`：ಬರೆಯಲಾದ ವ್ಯಾಪ್ತಿಯ ಶೂನ್ಯ-ನಕಲು `BytesView` ಅನ್ನು ಹಿಂತಿರುಗಿಸಿ ಅಥವಾ ಬದಲಿಸಲಾಗದ `Bytes` ಅನ್ನು ರಫ್ತು ಮಾಡಿ

### ಸ್ಲೈಡಿಂಗ್ ಓದುವ ಬಫರ್

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：ಸ್ಥಿರ ಸಾಮರ್ಥ್ಯ ಮತ್ತು ನಿಷ್ಕ್ರಿಯ ಮರಳಿಸುವ ಮಿತಿಯೊಂದಿಗೆ ಸ್ಟ್ರೀಮ್ ಓದುವ ಬಫರ್ ಅನ್ನು ಸೃಷ್ಟಿಸಿ
- `push(chunk)` / `consume(n)` / `clear()`：ಚಂಕ್‌ಗಳನ್ನು ಸೇರಿಸಿ, ಖಪತೆ ವಿಂಡೋವನ್ನು ಮುಂದೆ ಸರಿಸಿ, ಮಿತಿ ದಾಟಿದ ನಂತರ ಖಪತೆ ಶೂನ್ಯವಾದಾಗ ಸ್ಥಿರ ಸಾಮರ್ಥ್ಯಕ್ಕೆ ಸಂಕೋಚನ ಮಾಡಿ
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：ಓದದ ವಿಂಡೋವನ್ನು ಪರಿಶೀಲಿಸಿ, ಸೂಚ್ಯಂಕ ಆಧಾರಿತ ಓದನ್ನು ಬೆಂಬಲಿಸಿ, ಶೂನ್ಯ-ನಕಲು ವೀಕ್ಷಣಾ ಸ್ಲೈಸ್ ಮತ್ತು ಬೈಟ್ ಅನಾವರಣ
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：ನಕಲು ರಹಿತ ಬಿಗ್-ಎಂಡಿಯನ್ ಮತ್ತು ಲಿಟಲ್-ಎಂಡಿಯನ್ ಪೂರ್ಣಾಂಕ ಓದು
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR ಆಧಾರಿತ ಶೂನ್ಯ-ವಿತರಣೆಯ ಚಿಹ್ನೆ-ಹೊಂದಿರುವ ದಶಮಾಂಶ ASCII ಪೂರ್ಣಾಂಕ ವಿಶ್ಲೇಷಣೆ ಮತ್ತು ಓವರ್‌ಫ್ಲೋ ಪರಿಶೀಲನೆ
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：ಶೂನ್ಯ-ನಕಲು ASCII ಪರಿಶೀಲನೆ, ಅಕ್ಷರ-ಪ್ರಕಾರ ಲೆಕ್ಕಿಸದ ಹೋಲಿಕೆ ಮತ್ತು ಪಠ್ಯ ಅನುಕ್ರಮಣೆ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：ಏಕ-ಬೈಟ್, CRLF ಮತ್ತು ಖಾಲಿ-ಸಾಲು ವಿಭಜಕ ಸ್ಥಾನಗಳನ್ನು ಹುಡುಕಿ

### ಸ್ಥಿರ ಬಫರ್ ಮತ್ತು ಪಠ್ಯ-ಬೈಟ್ ಪರಿವರ್ತನಾ ಸಾಧನಗಳು

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView` ನ ನಿರ್ದಿಷ್ಟ ಆಫ್‌ಸೆಟ್‌ನಲ್ಲಿ ಪೂರ್ಣಾಂಕಗಳನ್ನು ಓದಿ
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` ಗಾಗಿ ಲಿಟಲ್-ಎಂಡಿಯನ್ ನೇರ ಓದು ಮತ್ತು ಬರಹ
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 ಬೈಟ್‌ಗಳು ಮತ್ತು ಏಕ-ಬೈಟ್ JS ಪಠ್ಯಗಳ ನಡುವಿನ ದ್ವಿ-ದಿಕ್ಕಿನ ಪರಿವರ್ತನೆ

## ಕಾರ್ಯಕ್ಷಮತೆ ಮೌಲ್ಯಮಾಪನ

${ ./bench.md }

ಮೌಲ್ಯಮಾಪನ ಮೂಲ ಕೋಡ್ ಮತ್ತು ಚಿತ್ರಣ ಸ್ಕ್ರಿಪ್ಟ್‌ಗಳಿಗೆ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) ನೋಡಿ.
