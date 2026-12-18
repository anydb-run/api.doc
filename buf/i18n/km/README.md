# buf

បណ្ណាល័យ zero-copy extensible byte buffer, sliding streaming read buffer និង big/little-endian integer read/write គាំទ្រ Native, Wasm-GC, Wasm និង JS targets ក្នុងពេលតែមួយ។

ប្រើ `FixedArray[Byte]` ជាគ្រងទុកគ្រីតខាងក្រោម ខាងសរសេរ `ByteBuf` ផ្តល់ការសរសេរលេខគត់ inline និង in-place backfill ខាងអាន `ReadBuf` ផ្តល់ sliding window ដែលមានពេលវេលា amortized linear ព្រមទាំងការស្វែងរកលេខគត់ zero-copy ASCII UTF-8 និង line delimiter ហើយ shrink ត្រឡប់ memory នៅពេល idle fallback។

## ឧទ្ធកម្មប្រើប្រាស់

ដាក់ចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/buf",
}
```

ប្រើ `ByteBuf` ដើម្បីរៀបចំ binary message ហើយ backfill ទ្រង់ទាយ ប្រើ `ReadBuf` ដើម្បី streaming parse ទិន្នន័យ packet៖

```moonbit
// បង្កើត write buffer តាម capacity hint សរសេរ identifier, placeholder length និង payload ជាបន្តបន្ទាប់
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ប្រើ sliding read buffer ដើម្បី incremental អាន field និង line delimiter
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ការពន្យល់ interface

### Write buffer

- `ByteBuf(capacity?)`៖ បង្កើត write buffer តាម optional initial capacity
- `length()` / `capacity()` / `is_empty()` / `raw_data()`៖ ស្វែងរកចំនួន byte ដែលបានសរសេរ គុណសម្បតិភាពខាងក្រោម និង `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`៖ ប្រើ buffer ឡើងវិញ កែប្រែទ្រង់ទាយ ឬ shrink នៅពេល idle
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`៖ បន្ថែម single byte, fixed-length array segment, `BytesView`, UTF-8 text និង zero-allocation decimal integer
- `utf8_byte_length(text)`៖ គណនា UTF-8 length ដែលត្រូវនឹង `write_string_utf8` ដោយ zero allocation
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`៖ បន្ថែម little-endian integer និង in-place backfill
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`៖ បន្ថែម big-endian integer និង in-place backfill
- `view()` / `to_bytes()`៖ ត្រឡប់ zero-copy `BytesView` របស់ written interval ឬ export immutable `Bytes`

### ប៊ូហ្វឺរអាន sliding

- `ReadBuf(warm_capacity?, max_idle_capacity?)`៖ បង្កើត streaming read buffer ដែលមាន resident capacity និង idle reclamation upper limit
- `push(chunk)` / `consume(n)` / `clear()`៖ បន្ថែម chunk រំដួល consumption window ទៅមុខ និង shrink ត្រឡប់ទៅ resident capacity នៅពេល consume ដល់ zero ក្រោម limit លើ
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`៖ ស្វែងរក unread window គាំទ្រ index reading, zero-copy view slicing និង byte extraction
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`៖ zero-copy big-endian និង little-endian integer reading
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`៖ SWAR-based zero-allocation signed decimal ASCII integer parsing ព្រមទាំង overflow validation
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`៖ zero-copy ASCII check, case-insensitive comparison និង string decoding
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`៖ ស្វែងរក single byte, CRLF និង blank line separator position

### Fixed buffer និង text-to-bytes conversion utilities

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`៖ អាន integer នៅ specified offset របស់ `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`៖ direct little-endian read/write ចំពោះ `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`៖ two-way conversion រវាង Latin-1 bytes និង single-byte JS string

## Performance benchmark

${ ./bench.md }

មើល source code ការវាស់វែង និងស្គ្រីប رسم នៅ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)។
