# buf

ສຳນຸບບຸບເບີຂໍ້ມູນແບບ zero-copy ທີ່ສາມາດຂະຫຍາຍໄດ້, ບຸບເບີອ່ານແບບສຣິມ ແລະ ເລື່ອນໄດ້ ແລະ ສຳນຸບອ່ານຂຽນຈຳນວນເຕັມແບບ big-endian ແລະ little-endian, ສະໜັບສະໜູນເປົ້າໝາຍ Native, Wasm-GC, Wasm ແລະ JS.

ໃຊ້ `FixedArray[Byte]` ເປັນທີ່ເກັບຂໍ້ມູນຕໍ່ເນື່ອງພື້ນຖານ, ຟັງຊັນຂຽນ `ByteBuf` ໃຫ້ການຂຽນຈຳນວນເຕັມແບບ inline ແລະ ບອກຟັກທີ່ບ່ອນເກົ່າ, ຟັງຊັນອ່ານ `ReadBuf` ໃຫ້ການເລື່ອນໜ້າແບບ amortized linear ທີ່ຫາ integer, ASCII, UTF-8 ແລະ ຕົວປັດໃຈແຍກລຳດັບແບບ zero-copy, ແລະ ຫໍາມູນສະຖານທີ່ເມມອຣີເມັ້ນຄືນໃນເວລາຊະນິດ.

## ຕົວຢ່າງການໃຊ້

ໃນ `moon.pkg` ໃຫ້ນຳເຂົ້າ:

```moonbit
import {
  "anydb/api/buf",
}
```

ໃຊ້ `ByteBuf` ເພື່ອກະກະປອດຂໍ້ຄວາມ binary ແລະ ບອກຟັກຄວາມຍາວ, ໃຊ້ `ReadBuf` ເພື່ອວິເຄາະຂໍ້ມູນແບບສຣິມ:

```moonbit
// ສ້າງບຸບເບີຂຽນຕາມຄວາມທ້າງທີ່ເຕືອນ, ຂຽນຕົວປັດໄຈປະກອບ, ຕຳແໜ່ງຄວາມຍາວ ແລະ ໂບຊຂໍ້ມູນຢ່າງເລື່ອນໜ້າ
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// ໃຊ້ບຸບເບີອ່ານແບບສຣິມ ທີ່ອ່ານຕົວແປ ແລະ ຕົວປັດໃຈແຍກລຳດັບແບບ incremental
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ຄຳອະທິບາຍປ່ຽນ

### ບຸບເບີຂຽນ

- `ByteBuf(capacity?)`: ສ້າງບຸບເບີຂຽນຕາມຄວາມທ້າງເລີ່ມຕົ້ນທີ່ເມັ້ນໃຈ
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: ກວດສອບຈຳນວນ byte ທີ່ຂຽນແລ້ວ, ຄວາມທ້າງພື້ນຖານ ແລະ `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: ໃຊ້ບຸບເບີຊ້ຳ, ຈັດການຍັງຄ່ຳ ຫຼື ຫໍາມູນສະຖານທີ່ເມມອຣີເມັ້ນໃນເວລາຊະນິດ
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ເຕີມ byte ແຫ່ງດຽວ, ໂດຍຂໍ້ມູນຂອງ fixed array, `BytesView`, ຂໍ້ຄວາມ UTF-8 ແລະ ຈຳນວນເຕັມແບບ decimal ທີ່ບໍ່ສ້າງສະຖານທີ່
- `utf8_byte_length(text)`: ຄິດໄລ່ຄວາມຍາວ UTF-8 ແບບ zero-allocation ທີ່ກົງກັບຈຳນວນ byte ຂອງ `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: ເຕີມຈຳນວນເຕັມແບບ little-endian ແລະ ບອກຟັກທີ່ບ່ອນເກົ່າ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: ເຕີມຈຳນວນເຕັມແບບ big-endian ແລະ ບອກຟັກທີ່ບ່ອນເກົ່າ
- `view()` / `to_bytes()`: ກັບຄືນ zero-copy `BytesView` ຂອງຂໍ້ມູນທີ່ຂຽນແລ້ວ ຫຼື ຍ້າ `Bytes` ທີ່ບໍ່ສະນັກ

### ບຸບເບີອ່ານແບບສຣິມ

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: ສ້າງບຸບເບີອ່ານແບບສຣິມ ທີ່ມີຄວາມທ້າງຊຸກຍູ້ ແລະ ຄ່າສູງສຸດຂອງການຫໍາມູນສະຖານທີ່ເມມອຣີເມັ້ນໃນເວລາຊະນິດ
- `push(chunk)` / `consume(n)` / `clear()`: ເຕີມ fragment, ເລື່ອນໜ້າຕົວປັດໃຈ consumption ແລະ ຫໍາມູນສະຖານທີ່ເມມອຣີເມັ້ນຄືນສູ່ຄວາມທ້າງຊຸກຍູ້ເມື່ອ consumption ຈົບ
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: ກວດສອບຕົວປັດໃຈອ່ານບໍ່ແລ້ວ, ລົງມືອ່ານຕາມ index, ຄຸມ view ແບບ zero-copy ແລະ ຍ້າ byte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: ອ່ານຈຳນວນເຕັມແບບ big-endian ແລະ little-endian ແບບ zero-copy
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: ວິເຄາະຈຳນວນເຕັມ ASCII ແບບ signed decimal ແບບ zero-allocation ທີ່ໃຊ້ SWAR ແລະ ກວດວ່າເກີນຈຳນວນ
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: ກວດ ASCII ແບບ zero-copy, ປຽບທຽບຕົວອັກສອນບໍ່ຄິດແຖບຂະໜາດ ແລະ ປັດໝາຍຕົວອັກສອນ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ຫາຕຳແໜ່ງ byte ພຽງແຕ່, CRLF ແລະ ຕົວປັດໃຈແຍກລຳດັບຫວ່າງ

### ບຸບເບີຕົກແປດ ແລະ ປັດໝາຍຂໍ້ມູນ text ກັບ byte

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: ອ່ານຈຳນວນເຕັມທີ່ offset ທີ່ກຳນົດໃນ `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: ອ່ານຂຽນຈຳນວນເຕັມແບບ little-endian ຕົກແປດສູ່ `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: ປັດໝາຍສອງທາງລະຫວ່າງ byte Latin-1 ແລະ ຕົວອັກສອນ JS ແບບ single-byte

## ວັດແທກປະສິດທິພາບ

${ ./bench.md }

ຮອບຄວາມແບບ source ແລະ script ການແຕ້ມຮູບ ເຫັນໄດ້ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
