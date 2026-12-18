# anydb/icode

MoonBit kolonveida binārās serializācijas un deserializācijas bibliotēka, kas mērķē uz abiem mērķiem — Native (LLVM) un Wasm-GC; tā saglabā bīšu sīkai savietojamību ar Rust versiju `icode` un JS versiju `@i18n.site/icode`, izmantojot mazā kārtas vadu protokolu.

Vienāda tipa lauki tiek pārkārtoti kolonnās, apvienojot bitu kompresiju, PFOR atlikumu labošanu, tekstvirsmu segmentētu vārdnīcu un v128 SIMD / skalāros kanālus, lai nodrošinātu gan augstu caurlaides spēju, gan mazu kodējuma apjomu.

## Instalēšana un konfigurēšana

Pievienojiet projektam izpildlaika atkarības un instalējiet koda ģenerēšanas komandrindas rīku:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigurējiet `moon.pkg` pakotnes katalogā, kurā nepieciešams kodēt un dekodēt (izmantojot MoonBit ārējo rīku atribūtu nosaukumu telpu `#icode.*`; kompilators nerada nevienu brīdinājumu, tāpēc nav jāatspējo neviens brīdinājums):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Ātrā sākšana

Pievienojiet struktūrai vai izskaitlei atzīmējumu `#icode._` (vai atsevišķi `#icode.encode` / `#icode.decode`):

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

Palaidiet `icode-gen`, lai tajā pašā direktorijā ģenerētu `*.icode.mbt` kodēšanas un atkodēšanas kodu (CI pārbaudes režīmā izmantojiet `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Tieši serializējiet vai deserializējiet biznesa kodā:

```moonbit
// Tieša kodēšana un atkodēšana
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Atkārtota izvades bufera izmantošana, lai samazinātu atmiņas piesaisti
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Pielāgots atkodēšanas garuma ierobežojums (aizsardzībai pret ļaunprātīgi deformētiem ievadiem)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Moduļu struktūra

- `anydb/icode/lib`: galvenais kolonveida binārais izpildlaiks (`Encode`, `Decode`, `Out`, `IcodeError`, kā arī SIMD un skalārie kompresijas atkodētāji)
- `anydb/icode/ast`: uz `moonbitlang/parser` balstīta `#icode.*` sintakses analīzes un koda ģenerēšanas bibliotēka
- `anydb/icode/icode-gen`: neatkarīgs izpildāms koda ģenerēšanas rīks `icode-gen`, kas skenē izejkodu un ģenerē `*.icode.mbt`

## Veiktspējas novērtējums

Izmantojot četrus etalonus — `log`, `mesh`, `minecraft_savedata` un `mk48` — salīdzinām oficiālos `moonbitlang/protobuf` un `@json` risinājumus Native (Apple M2 Max) un Wasm-GC (moonrun release) vidē:

- Salīdzinājumā ar `moonbitlang/protobuf`: abiem mērķiem serializācijas caurlaides ģeometriskā vidējā pieaugums 16,5x (Native 31,0x, Wasm-GC 8,8x), deserializācijas pieaugums 10,8x (Native 8,9x, Wasm-GC 13,0x), sākotnējais apjoms samazināts par 57,5%
- Salīdzinājumā ar `core/json`: abiem mērķiem serializācijas caurlaides ģeometriskā vidējā pieaugums 23,6x (Native 33,1x, Wasm-GC 16,8x), deserializācijas pieaugums 28,8x (Native 26,7x, Wasm-GC 31,1x), sākotnējais apjoms samazināts par 87,6%

![MoonBit serializācijas un deserializācijas caurlaides salīdzinājums (Native un Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodējuma apjoma salīdzinājums (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
