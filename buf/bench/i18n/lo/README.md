# buf/bench

ຊຸດ benchmark ວັດແທກປະສິດທິພາບສູງຂອງ buffer ໄບເຕີ ແລະ ການສະແກນແບບ zero-copy, ປຽບທຽບ [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ແລະ `ReadBuf`) ກັບ `@buffer.Buffer`, `BytesView` ແລະ ການປະຕິບັດການແຍກຄ່າ scalar ຂອງຫໍສະໝັກມາດຕະຖານ.

## ວິທີການປະຕິບັດ:

ເຮັດວຽກ release benchmark ພາຍໃຕ້ Native ຫຼື Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ປະຕິບັດຜ່ານ script benchmark ແລະ ອອກຮູບປຽບທຽບ ຫຼື ວິເຄາະຈຸດ hot:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## ລາຍການປະເມີນ:

- `push_u32_le_4k` / `push_u64_le_4k`: ຂຽນ batch ຈຳນວນບໍ່ມີເຄື່ອງໝາຍ 32 ແລະ 64 ບິດ ແບບ little-endian
- `push_bytes_64k` / `push_utf8_4k`: ເພີ່ມ slice ໄບເຕີຂະໜາດໃຫຍ່ ແລະ ຂຽນ encode string ASCII/UTF-8
- `frame_mux_4k`: ຂຽນ multiplex packet ໄບເນີຫຼາຍ frame ດ້ວຍການກັບຄືນຄ່າຄວາມຍາວ (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: ສະແກນໄວສູງໃນ `ReadBuf` ຕາມ byte ໜຶ່ງ (`\n`) ແລະ newline (`\r\n`)
- `parse_i64_64x18`: ແຍກ batch ຈຳນວນເລກທົດສະນິຍົມ ASCII ດ້ວຍ `ReadBuf::parse_ascii_int64`
