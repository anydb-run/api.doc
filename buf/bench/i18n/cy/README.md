# buf/bench

Set pwythyn byfferiadau baitiau uchel-bwrpas a sganio sero-gopïo, yn cymharu [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` a `ReadBuf`) â'r llyfrgell safonol `@buffer.Buffer`, `BytesView` a gweithrediadau dadansoddi sgalar.

## Sut i redeg

Rhedwch y pwythyn cyhoeddiad o dan Native neu Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Rhedwch drwy'r sgript pwythyn a allbynnwch ddiagramau cymharu neu ddadansoddi rhannau dwys:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Eitemau mesur

- `push_u32_le_4k` / `push_u64_le_4k`: Ysgrifennu mewn cyfresi gyfanau diarwydd 32 a 64 did yn y drefn feibig-leiaf
- `push_bytes_64k` / `push_utf8_4k`: Ychwanegu dyfyniadau mawr o faiau ac ysgrifennu strigniau wedi'u codio mewn ASCII/UTF-8
- `frame_mux_4k`: Ysgrifennu ailddefnyddio pecynnau binâraidd lluosog gyda llenwi hyd yn ôl (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Sganio cyflym gan `ReadBuf` am un bait (`\n`) a chyfnewid llinell (`\r\n`)
- `parse_i64_64x18`: Dadansoddi mewn cyfresi cyfanau degol ASCII gan ddefnyddio `ReadBuf::parse_ascii_int64`
