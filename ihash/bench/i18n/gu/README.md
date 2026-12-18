# ihash/bench

ગેર-ક્રિપ્ટોગ્રાફિક હાઈ-સ્પીડ હેશિંગ અને કી-સ્ટ્રીમ જનરેશનનું બેન્ચમાર્કિંગ સૂટ, જે [ihash](https://github.com/anydb-run/api/tree/main/ihash) ની તુલના MoonBit સ્ટાન્ડર્ડ લાઇબ્રેરીના `Hasher` અને Rust રેફરેન્સ ઇમ્પ્લિમેન્ટેશન સાથે થ્રુપુટના આધારે કરે છે.

## ચલાવવાની રીત

Native અથવા Wasm-GC હેઠળ release બેન્ચમાર્ક ચલાવો:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust કન્ટ્રોલ ગ્રુપ અને MoonBit ક્રોસ-ટાર્ગેટ સંકલિત મૂલ્યાંકન ચલાવો:

```bash
bun ./ihash/bench/script/run.js
```

તુલનાત્મક SVG ચાર્ટનું પ્રીવ્યૂ કરો અથવા તેનું જનરેશન કરો, અને પરફોર્મેન્સ પ્રોફાઇલિંગ ચલાવો:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## મૂલ્યાંકન પ્રોજેક્ટ્સ

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: વિવિધ ઇનપુટ બાઇટ લંબાઈઓ હેઠળ `@ihash.hash64` અને સ્ટાન્ડર્ડ લાઇબ્રેરીના `Hasher` વચ્ચે ડાઈજેસ્ટ થ્રુપુટની તુલના
- `stream_1m`: `@ihash.Stream::fill` દ્વારા સતત 1 MiB સ્યુડો-રેન્ડમ કી-સ્ટ્રીમનું જનરેશન થ્રુપુટ
