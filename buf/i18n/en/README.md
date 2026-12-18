# buf

Zero-copy growable byte buffer, sliding streaming read buffer, and endian-aware integer read/write library supporting Native, Wasm-GC, Wasm, and JS targets.

Backed by a `FixedArray[Byte]` for contiguous underlying storage, the write-side `ByteBuf` provides inline integer writes and in-place backfill, while the read-side `ReadBuf` offers an amortized linear-time sliding window with zero-copy integer, ASCII, UTF-8, and line-delimiter retrieval, shrinking and returning memory on idle fallback.

## Usage Example

Include in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Use `ByteBuf` to assemble binary messages and backfill lengths, and use `ReadBuf` for streaming packet parsing:

```moonbit
// Create a write buffer with a capacity hint; sequentially write an identifier, a placeholder length, and a payload
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Use the sliding read buffer to incrementally read fields and line delimiters
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Interface Description

### Write buffer

- `ByteBuf(capacity?)`: create a write buffer with an optional initial capacity
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Query the byte count written, the underlying capacity, and the `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Reuse the buffer, adjust the length, or shrink capacity when idle
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: append single bytes, fixed-length array segments, `BytesView`, UTF-8 text, and zero-allocation decimal integers
- `utf8_byte_length(text)`: compute the UTF-8 byte length matching `write_string_utf8` with zero allocation
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: little-endian integer append and in-place patching
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: big-endian integer append and in-place patching
- `view()` / `to_bytes()`: return a zero-copy `BytesView` of the written region or export immutable `Bytes`

### Sliding read buffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: create a streaming read buffer with a warm capacity and an idle reclamation limit
- `push(chunk)` / `consume(n)` / `clear()`: append a chunk, advance the consumption window, and shrink back to the warm capacity when consumption reaches zero after exceeding the limit
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: query the unread window, index-based reads, zero-copy view slicing, and byte extraction
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: zero-copy big-endian and little-endian integer reads
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-based zero-allocation parsing of signed decimal ASCII integers with overflow checking
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: zero-copy ASCII validation, case-insensitive comparison, and string decoding
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: locate single-byte, CRLF, and blank-line delimiter positions

### Fixed Buffer and Text Byte Conversion Utilities

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: read integers at a specified offset in a `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: direct little-endian reads and writes for `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: bidirectional conversion between Latin-1 bytes and single-byte JS strings

## Performance Benchmarks

${ ./bench.md }

See [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) for benchmark source code and plotting scripts.
