# buf/bench

ઉચ્ચ-પ્રદર્શન બાઇટ બફર અને ઝીરો-કોપી સ્કેનિંગ બેન્ચમાર્ક સૂટ, જે [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` અને `ReadBuf`）ની સ્ટાન્ડર્ડ લાઇબ્રેરી `@buffer.Buffer`, `BytesView` તથા સ્કેલર પાર્સિંગ અમલીકરણો સાથે તુલના કરે છે.

## ચલાવવાની રીત

Native અથવા Wasm-GC હેઠળ release બેન્ચમાર્ક ચલાવો:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

બેન્ચમાર્ક સ્ક્રિપ્ટ દ્વારા ચલાવીને તુલનાત્મક ચાર્ટ અથવા પ્રોફાઇલિંગ હોટસ્પોટ આઉટપુટ કરો:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## મૂલ્યાંકન પ્રોજેક્ટ્સ

- `push_u32_le_4k` / `push_u64_le_4k`: લિટલ-એન્ડિયન ક્રમમાં 32-બિટ અને 64-બિટ અનસાઇન્ડ પૂર્ણાંકોનું સાંદ્ર લેખન
- `push_bytes_64k` / `push_utf8_4k`: મોટા બાઇટ સ્લાઇસનો ઉમેરો તથા ASCII/UTF-8 સ્ટ્રિંગનું એન્કોડિંગ લેખન
- `frame_mux_4k`: લંબાઈ પાછી ભરવાની સુવિધા（`patch_uint32_le`）વાળું બહુ-ફ્રેમ બાઇનરી પેકેટ મલ્ટિપ્લેક્સ લેખન
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` દ્વારા એક-બાઇટ（`\n`）અને લાઇન-બ્રેક（`\r\n`）નું ઝડપી સ્કેનિંગ
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` દ્વારા ASCII દશાંશ પૂર્ણાંકોનું સાંદ્ર પાર્સિંગ
