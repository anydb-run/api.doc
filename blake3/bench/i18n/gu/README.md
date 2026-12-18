# blake3/bench

BLAKE3 ક્રિપ્ટોગ્રાફિક હેશિંગ અને બ્લોક-સબટ્રી મર્જિંગનું પ્રદર્શન બેન્ચમાર્ક સ્યૂટ, જે વિવિધ ટાર્ગેટ પર થ્રુપુટ માપે છે અને સત્તાવાર Rust `blake3` તથા `b3_tree` સાથે તુલનાત્મક મૂલ્યાંકન કરે છે.

મુખ્ય લાઇબ્રેરી [blake3](https://github.com/anydb-run/api/tree/main/blake3)માં છે, સામાન્ય બેન્ચમાર્ક ટૂલ [bench](https://github.com/anydb-run/api/tree/main/bench)માં જોવા મળે છે.

## ચલાવવાની રીત

Native અથવા Wasm-GC હેઠળ release બેન્ચમાર્ક ચલાવો (JSON મેટ્રિક્સ આઉટપુટ કરે છે):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust કંટ્રોલ ગ્રુપ અને MoonBit ક્રોસ-ટાર્ગેટ સંકલિત મૂલ્યાંકન ચલાવો:

```bash
bun ./blake3/bench/script/run.js
```

સ્થાનિક રીતે પૂર્વાવલોકન કરો અથવા તુલનાત્મક SVG ચાર્ટ બનાવો, તેમજ હોટસ્પોટ સેમ્પલિંગ અને WAT વિશ્લેષણ ચલાવો:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## મૂલ્યાંકન આઇટમ્સ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: વિવિધ ઇનપુટ કદ હેઠળ `@blake3.hash`ના એક વખતના ડાયજેસ્ટનું થ્રુપુટ
- `hash_blocks_4m`: મોટા બ્લોક પેલોડ પર `@blake3.hash_blocks` દ્વારા તમામ સબ-બ્લોક હેશ આઉટપુટ કરવામાં લાગતો સમય
- `merge_root`: સબ-બ્લોક ડાયજેસ્ટ એરે પર `@blake3.merge_root` દ્વારા Merkle ટ્રી મર્જિંગ કરવામાં લાગતો સમય
