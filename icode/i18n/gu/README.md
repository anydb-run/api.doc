# anydb/icode

Native（LLVM）અને Wasm-GC—બંને લક્ષ્યો માટેનું MoonBit કૉલમ-આધારિત બાઇનરી સિરિયાલિસેશન અને ડિસિરિયાલિસેશન લાઇબ્રેરી, જે Rust સંસ્કરણના `icode` તથા JS સંસ્કરણના `@i18n.site/icode` સાથે લિટલ-એન્ડિયન વાયર પ્રોટોકોલ અનુસાર બાઇટ-દર-બાઇટ પરસ્પર સુસંગત છે.

સમાન પ્રકારનાં ફિલ્ડોને કૉલમ અનુસાર પુનર્વ્યવસ્થિત કરીને, બિટ કમ્પ્રેશન, PFOR એક્સેપ્શન રિપેર, સ્ટ્રિંગ સેગમેન્ટેશન ડિક્શનરી તથા v128 SIMD / સ્કેલર ચેનલોને સંયોજિત કરે છે, જેથી ઊંચા થ્રુપુટ અને ઓછા એન્કોડિંગ વોલ્યુમ—બંને સાકાર થાય છે.

## ઇન્સ્ટોલેશન અને કૉન્ફિગરેશન

પ્રોજેક્ટમાં રનટાઇમ નિર્ભરતાઓ ઉમેરીને કોડ જનરેશનનું કમાન્ડ-લાઇન ટૂલ ઇન્સ્ટોલ કરો:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

જે પેકેજ ડિરેક્ટરીમાં એન્કોડિંગ અને ડિકોડિંગની જરૂર હોય ત્યાં `moon.pkg` કૉન્ફિગર કરો (MoonBit બાહ્ય ટૂલ એટ્રિબ્યુટ નેમસ્પેસ `#icode.*` અપનાવો; કમ્પાઇલર કોઈ ચેતવણી આપતો નથી અને કોઈપણ ચેતવણી બંધ કરવાની જરૂર નથી):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ઝડપી શરૂઆત

સ્ટ્રક્ચર અથવા એન્યુમ પર `#icode._` લગાવો (અથવા અલગથી `#icode.encode` / `#icode.decode` લગાવો):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen` ચલાવીને સમાન ડિરેક્ટરીમાં `*.icode.mbt` એન્કોડિંગ-ડિકોડિંગ કોડ જનરેટ કરો（CI ચેક મોડ માટે `icode-gen --check` વાપરો）:

```bash
icode-gen
icode-gen --check
```

બિઝનેસ કોડમાં સીધાં સિરિયાલાઇઝ અથવા ડિસિરિયાલાઇઝ કરો:

```moonbit
// સીધું એન્કોડિંગ અને ડિકોડિંગ
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// મેમરી એલોકેશન ઘટાડવા માટે આઉટપુટ બફરનો પુનઃઉપયોગ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ડિકોડિંગ માટે કસ્ટમ લંબાઈની ઉપરલીમ（દુર્ભાવનાપૂર્ણ વિકૃત ઇનપુટથી બચાવ માટે）
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## મોડ્યુલની રચના

- `anydb/icode/lib`: મુખ્ય કૉલમ-આધારિત બાઇનરી રનટાઇમ（`Encode`, `Decode`, `Out`, `IcodeError`, SIMD અને સ્કેલર કમ્પ્રેશન ડિસિરિયાલિઝર）
- `anydb/icode/ast`: `moonbitlang/parser` પર આધારિત `#icode.*` સિન્ટેક્સ પાર્સિંગ અને કોડ જનરેટર લાઇબ્રેરી
- `anydb/icode/icode-gen`: સ્વતંત્ર એક્ઝિક્યુટેબલ કોડ જનરેશન ટૂલ `icode-gen`, જે સોર્સ કોડ સ્કેન કરીને `*.icode.mbt` જનરેટ કરે છે

## પ્રદર્શન મૂલ્યાંકન

`log`, `mesh`, `minecraft_savedata` અને `mk48`—આ ચાર બેન્ચમાર્ક સેટના આધારે, Native（Apple M2 Max）અને Wasm-GC（moonrun release）પર સત્તાવાર `moonbitlang/protobuf` તથા `@json` સાથે તુલના કરવામાં આવી છે:

- `moonbitlang/protobuf` ની સરખામણીમાં: ડુઅલ-ટાર્ગેટ સીરિયલાઇઝેશનનો જ્યામિતીય સરેરાશ થ્રુપુટ 16.5x વધ્યો (Native 31.0x, Wasm-GC 8.8x), ડીસીરિયલાઇઝેશન 10.8x વધ્યું (Native 8.9x, Wasm-GC 13.0x), અને મૂળ વોલ્યુમ 57.5% ઘટ્યું
- `core/json` ની સરખામણીમાં: ડુઅલ-ટાર્ગેટ સીરિયલાઇઝેશનનો જ્યામિતીય સરેરાશ થ્રુપુટ 23.6x વધ્યો (Native 33.1x, Wasm-GC 16.8x), ડીસીરિયલાઇઝેશન 28.8x વધ્યું (Native 26.7x, Wasm-GC 31.1x), અને મૂળ વોલ્યુમ 87.6% ઘટ્યું

![MoonBit સીરિયલાઇઝેશન અને ડીસીરિયલાઇઝેશન થ્રુપુટની સરખામણી (Native અને Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit એન્કોડિંગ વોલ્યુમની તુલના（icode, moonbitlang/protobuf, JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
