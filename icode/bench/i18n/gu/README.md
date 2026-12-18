# icode/bench

MoonBit સિરિયલાઇઝેશન બેન્ચમાર્ક ટેસ્ટ સૂટ, જે સમાન ડેટાસેટ સમૂહ હેઠળ `icode`, `moonbitlang/protobuf` અને સ્ટાન્ડર્ડ લાઇબ્રેરી `@json` ના પ્રદર્શન અને કદની તુલના કરે છે.

## ટેસ્ટ ડેટાસેટ

- `log`：10,000 સંરચિત એક્સેસ લૉગ
- `mesh`：25,000 3D ત્રિકોણ શિખર ગ્રિડ
- `minecraft_savedata`：500 ઊંડાણપૂર્વક નેસ્ટેડ ખેલાડી સેવ ડેટા
- `mk48`：1,000 રિયલ-ટાઇમ એન્ટિટી અને ટેરેન અપડેટ ફ્રેમ

## મૂલ્યાંકન ચલાવવું

Native અને Wasm-GC હેઠળ અલગ-અલગ release બેન્ચમાર્ક ચલાવો：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

બધી એન્કોડિંગ-ડિકોડિંગ રાઉન્ડ-ટ્રિપ ચકાસણીઓ અને `@bench` સ્મોક ટેસ્ટ ચલાવો：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## પ્રદર્શન વિશ્લેષણ અને ચાર્ટ જનરેશન

Native Time Profiler હોટસ્પોટ નમૂના એકત્રિત કરો (macOS `xctrace`)：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC ટેક્સ્ટ ઇન્ટરમીડિયેટ કોડ (WAT) એક્સપોર્ટ કરી ઇનલાઇનિંગ અને બાઉન્ડ્રી ચેકનું વિશ્લેષણ કરો：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

સ્થાનિક પ્રીવ્યૂ અથવા ત્રણેય લાઇબ્રેરી તુલનાत्मક SVG ચાર્ટ અપલોડ કરો અને મૂલ્યાંકન દસ્તાવેજ અપડેટ કરો：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
