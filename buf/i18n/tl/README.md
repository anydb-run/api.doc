# buf

Isang zero-copy na scalable na byte buffer, sliding stream read buffer, at library para sa pagbasa at pagsulat ng mga big-endian at little-endian integer, na sumusuporta sa mga target na Native, Wasm-GC, Wasm, at JS.

Ginagamit ang `FixedArray[Byte]` bilang underlying na contiguous storage; sa panig ng pagsulat, nagbibigay ang `ByteBuf` ng inline na pagsulat ng integer at in-place na pag-backfill, habang sa panig ng pagbasa, nagbibigay ang `ReadBuf` ng sliding window na may amortized linear time at zero-copy na pagkuha ng mga integer, ASCII, UTF-8, at line delimiter, at binabawasan ang sukat at ibinabalik ang memorya kapag idle.

## Mga Halimbawa ng Paggamit

Ilantaw sa `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Gamitin ang `ByteBuf` para buuin ang binary message at i-patch ang haba nito, at gamitin ang `ReadBuf` para stream-parse ang data packet:

```moonbit
// Gumawa ng write buffer batay sa iminumungkahing kapasidad; isulat nang sunud-sunod ang identifier, placeholder na haba, at payload
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Gamitin ang sliding read buffer para unti-unting basahin ang mga field at line delimiter
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Paggamit ng Interface

### Write buffer

- `ByteBuf(capacity?)`: Gumagawa ng write buffer gamit ang isang opsyonal na paunang kapasidad
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Kinukuha ang bilang ng mga naisulat na byte, ang underlying na kapasidad, at ang `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Muling ginagamit ang buffer, ina-adjust ang haba, o binabawasan ang sukat kapag idle
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Nagdaragdag ng isang byte, fixed-length na fragment ng array, `BytesView`, UTF-8 na teksto, at zero-allocation na decimal integer
- `utf8_byte_length(text)`: Kinakalkula nang walang allocation ang haba ng UTF-8 na katumbas ng mga byte mula sa `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Pagdaragdag ng mga little-endian integer at in-place na pag-backfill
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Pagdaragdag ng mga big-endian integer at in-place na pag-backfill
- `view()` / `to_bytes()`: Nagbabalik ng zero-copy na `BytesView` para sa naisulat na saklaw o nag-e-export ng immutable na `Bytes`

### Sliding read buffer

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Gumagawa ng isang streaming read buffer na may resident na kapasidad at limitasyon sa pagreclaim kapag idle
- `push(chunk)` / `consume(n)` / `clear()`: Nagdaragdag ng mga chunk, nagpapalipat ng consume window pasulong, at binabawasan ang sukat pabalik sa resident na kapasidad kapag naubos na ang laman
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：Pagsusuri sa hindi pa nababasang window, suporta sa pagbasa gamit ang index, zero-copy view slicing, at pagkuha ng byte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：Pagbasa ng mga integer na big-endian at little-endian nang walang copy
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：Zero-allocation na pag-parse ng signed decimal ASCII integer gamit ang SWAR, kasama ang overflow check
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：Zero-copy na pagsusuri sa ASCII, paghahambing na hindi sensitibo sa case, at pag-decode ng string
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：Paghahanap ng posisyon ng isang byte, CRLF, at blank-line separator

### Mga tool para sa fixed buffer at pag-convert ng text sa byte

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：Pagbasa ng mga integer sa specific na offset mula sa `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：Direktang pagbasa at pagsulat gamit ang little-endian para sa `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Dalawahang pag-convert sa pagitan ng Latin-1 byte at single-byte na JS string

## Pagsusuri sa performance

${ ./bench.md }

Ang source code para sa pagsusuri at mga script sa pag-drawing ay makikita sa [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
