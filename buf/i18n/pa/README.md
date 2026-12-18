# buf

ਜ਼ੀਰੋ-ਕਾਪੀ ਵਿਸਤਾਰਯੋਗ ਬਾਈਟ ਬਫ਼ਰ, ਸਲਿਡਿੰਗ ਸਟ੍ਰੀਮ ਰੀਡ ਬਫ਼ਰ ਅਤੇ ਲਿਟਲ-/ਬਿਗ-ਐਂਡੀਅਨ ਪੂਰਨ ਅੰਕ ਰੀਡ/ਰਾਈਟ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ Native, Wasm-GC, Wasm ਅਤੇ JS ਟਾਰਗੇਟਾਂ ਨੂੰ ਵੀ ਸਮਰਥਨ ਦਿੰਦੀ ਹੈ।

`FixedArray[Byte]` ਨੂੰ ਅਧੋਲੇਵਲ ਲਗਾਤਾਰ ਸਟੋਰੇਜ਼ ਵਜੋਂ ਵਰਤਦੀ ਹੈ; ਰਾਈਟ ਪਾਸੇ ਦਾ `ByteBuf` ਇੰਲਾਈਨ ਪੂਰਨ ਅੰਕ ਲਿਖਣ ਅਤੇ ਓਹੀ ਥਾਂ 'ਤੇ ਵਾਪਸ ਭਰਨ ਦੀ ਸਹੂਲਤ ਦਿੰਦਾ ਹੈ, ਜਦਕਿ ਰੀਡ ਪਾਸੇ ਦਾ `ReadBuf` ਔਸਤ ਰੇਖਿਕ ਸਮੇਂ ਵਾਲੀ ਸਲਿਡਿੰਗ ਵਿੰਡੋ ਅਤੇ ਜ਼ੀਰੋ-ਕਾਪੀ ਪੂਰਨ ਅੰਕ, ASCII, UTF-8 ਤੇ ਲਾਈਨ-ਡੈਲਿਮਿਟਰ ਖੋਜ ਦਿੰਦਾ ਹੈ, ਅਤੇ ਨਿਸ਼ਕ੍ਰਿਆ ਹੋਣ 'ਤੇ ਆਕਾਰ ਘਟਾ ਕੇ ਮੈਮੋਰੀ ਵਾਪਸ ਕਰਦਾ ਹੈ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇੰਪੋਰਟ ਕਰੋ:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ਨਾਲ ਬਾਈਨਰੀ ਸੁਨੇਹਾ ਤਿਆਰ ਕਰੋ ਅਤੇ ਲੰਬਾਈ ਮੁੜ-ਭਰੋ, ਤੇ `ReadBuf` ਨਾਲ ਪੈਕੇਟ ਡਾਟਾ ਨੂੰ ਸਟ੍ਰੀਮ ਵਿੱਚ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰੋ:

```moonbit
// ਆਕਾਰ ਦੇ ਸੁਝਾਅ ਅਨੁਸਾਰ ਰਾਈਟ ਬਫ਼ਰ ਬਣਾਓ, ਫਿਰ ਕ੍ਰਮਵਾਰ ਆਈਡੈਂਟੀਫ਼ਾਇਰ, ਪਲੇਸਹੋਲਡਰ ਲੰਬਾਈ ਅਤੇ ਪੇਲੋਡ ਲਿਖੋ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ਖੇਤਰਾਂ ਅਤੇ ਲਾਈਨ-ਡੈਲਿਮਿਟਰਾਂ ਨੂੰ ਵਧਦੇ ਹੋਏ ਪੜ੍ਹਨ ਲਈ ਸਲਿਡਿੰਗ ਰੀਡ ਬਫ਼ਰ ਵਰਤੋ
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ਇੰਟਰਫ਼ੇਸ਼ ਵਿਵਰਣ

### ਰਾਈਟ ਬਫ਼ਰ

- `ByteBuf(capacity?)`：ਵਿਕਲਪਿਕ ਸ਼ੁਰੂਆਤੀ ਆਕਾਰ ਅਨੁਸਾਰ ਰਾਈਟ ਬਫ਼ਰ ਬਣਾਓ
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：ਲਿਖੇ ਗਏ ਬਾਈਟਾਂ ਦੀ ਗਿਣਤੀ, ਅਧੋਲੇਵਲ ਆਕਾਰ ਅਤੇ `FixedArray[Byte]` ਦੀ ਜਾਣਕਾਰੀ ਪ੍ਰਾਪਤ ਕਰੋ
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：ਬਫ਼ਰ ਮੁੜ ਵਰਤੋ, ਲੰਬਾਈ ਸਮਾਯੋਜਿਤ ਕਰੋ ਜਾਂ ਨਿਸ਼ਕ੍ਰਿਆ ਹੋਣ 'ਤੇ ਆਕਾਰ ਘਟਾਓ
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：ਇੱਕ ਬਾਈਟ, ਨਿਰਧਾਰਤ-ਲੰਬਾਈ ਐਰੇ ਟੁਕੜਾ, `BytesView`, UTF-8 ਟੈਕਸਟ ਅਤੇ ਬਿਨਾਂ ਐਲੋਕੇਸ਼ਨ ਵਾਲਾ ਦਸ਼ਮਲਵੀ ਪੂਰਨ ਅੰਕ ਜੋੜੋ
- `utf8_byte_length(text)`：ਬਿਨਾਂ ਐਲੋਕੇਸ਼ਨ `write_string_utf8` ਨਾਲ ਮੇਲ ਖਾਂਦੀ UTF-8 ਲੰਬਾਈ ਦੀ ਗਣਨਾ ਕਰੋ
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：ਲਿਟਲ-ਐਂਡੀਅਨ ਪੂਰਨ ਅੰਕ ਜੋੜੋ ਅਤੇ ਓਹੀ ਥਾਂ 'ਤੇ ਵਾਪਸ ਭਰੋ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：ਬਿਗ-ਐਂਡੀਅਨ ਪੂਰਨ ਅੰਕ ਜੋੜੋ ਅਤੇ ਓਹੀ ਥਾਂ 'ਤੇ ਵਾਪਸ ਭਰੋ
- `view()` / `to_bytes()`：ਲਿਖੇ ਗਏ ਖੇਤਰ ਦਾ ਜ਼ੀਰੋ-ਕਾਪੀ `BytesView` ਵਾਪਸ ਕਰੋ ਜਾਂ ਅਪਰਿਵਰਤਨੀ `Bytes` ਨਿਰਯਾਤ ਕਰੋ

### ਸਲਿਡਿੰਗ ਰੀਡ ਬਫ਼ਰ

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：ਸਥਾਈ ਆਕਾਰ ਅਤੇ ਨਿਸ਼ਕ੍ਰਿਆ ਹੋਣ 'ਤੇ ਮੁੜ-ਪ੍ਰਾਪਤੀ ਦੀ ਉੱਪਰੀ ਹੱਦ ਵਾਲਾ ਸਟ੍ਰੀਮ ਰੀਡ ਬਫ਼ਰ ਬਣਾਓ
- `push(chunk)` / `consume(n)` / `clear()`：ਨਵੇਂ ਚੰਕ ਜੋੜੋ, ਕੰਜ਼ਿਊਮ ਵਿੰਡੋ ਅੱਗੇ ਵਧਾਓ, ਅਤੇ ਹੱਦ ਪਾਰ ਕਰਨ ਤੋਂ ਬਾਅਦ ਕੰਜ਼ਿਊਮ ਨੂੰ ਸਿਫ਼ਰ ਕਰਦੇ ਸਮੇਂ ਆਕਾਰ ਘਟਾ ਕੇ ਸਥਾਈ ਆਕਾਰ 'ਤੇ ਵਾਪਸ ਲਿਆਓ
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：ਨਾ-ਪੜ੍ਹੀ ਵਿੰਡੋ ਦੀ ਜਾਣਕਾਰੀ ਪ੍ਰਾਪਤ ਕਰੋ, ਇੰਡੈਕਸ ਰੀਡਿੰਗ, ਜ਼ੀਰੋ-ਕਾਪੀ ਵਿਊ ਸਲਾਈਸਿੰਗ ਅਤੇ ਬਾਈਟ ਨਿਕਾਸਣ ਦਾ ਸਮਰਥਨ ਕਰੋ
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：ਬਿਨਾਂ ਕਾਪੀ ਵਾਲੇ ਬਿਗ- ਅਤੇ ਲਿਟਲ-ਐਂਡੀਅਨ ਪੂਰਨ ਅੰਕ ਪੜ੍ਹੋ
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR 'ਤੇ ਆਧਾਰਿਤ ਬਿਨਾਂ ਐਲੋਕੇਸ਼ਨ ਵਾਲਾ ਚਿੰਨ੍ਹਿਤ ਦਸ਼ਮਲਵੀ ASCII ਪੂਰਨ ਅੰਕ ਵਿਸ਼ਲੇਸ਼ਣ ਅਤੇ ਓਵਰਫ਼ਲੋ ਜਾਂਚ
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：ਜ਼ੀਰੋ-ਕਾਪੀ ASCII ਜਾਂਚ, ਕੇਸ-ਅਣਡਿੱਠਾ ਤੁਲਨਾ ਅਤੇ ਸਟ੍ਰਿੰਗ ਡੀਕੋਡਿੰਗ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：ਇੱਕ ਬਾਈਟ, CRLF ਅਤੇ ਖਾਲੀ-ਲਾਈਨ ਵੱਖਕਰਨ ਦੇ ਸਥਾਨ ਲੱਭੋ

### ਸਥਿਰ ਬਫ਼ਰ ਅਤੇ ਟੈਕਸਟ-ਬਾਈਟ ਰੂਪਾਂਤਰਨ ਟੂਲ

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView` ਦੇ ਨਿਰਧਾਰਤ ਆਫ਼ਸੈੱਟ 'ਤੇ ਪੂਰਨ ਅੰਕ ਪੜ੍ਹੋ
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` ਲਈ ਸਿੱਧੀ ਲਿਟਲ-ਐਂਡੀਅਨ ਰੀਡ/ਰਾਈਟ
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 ਬਾਈਟਾਂ ਅਤੇ ਇੱਕ-ਬਾਈਟ JS ਸਟ੍ਰਿੰਗਾਂ ਦਾ ਦੋ-ਤਰਫ਼ਾ ਰੂਪਾਂਤਰਨ

## ਪ੍ਰਦਰਸ਼ਨ ਮੁਲਾਂਕਣ

${ ./bench.md }

ਮੁਲਾਂਕਣ ਦਾ ਸੋਰਸ ਕੋਡ ਅਤੇ ਚਾਰਟ ਸਕ੍ਰਿਪਟਾਂ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) ਵਿੱਚ ਦੇਖੋ।
