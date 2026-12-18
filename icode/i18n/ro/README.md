# anydb/icode

Bibliotecă de serializare și deserializare binară colunară în MoonBit, cu dublă țintă Native (LLVM) și Wasm-GC, care menține interoperabilitate la nivel de octet pe protocolul de cablu (little-endian) cu `icode` (Rust) și `@i18n.site/icode` (JS).

Câmpurile de același tip sunt reorganizate pe coloane, combinate cu compresie pe biți, reparare PFOR pentru valorile atipice, dicționare de șiruri segmentate și căi v128 SIMD / scalare, echilibrând debitetul ridicat cu volumul redus de encodare.

## Instalare și configurare

Adăugați dependența de runtime în proiect și instalați utilitarul de linie de comandă pentru generarea de cod:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

În directorul pachetului care necesită codificare/decodificare, configurați `moon.pkg` (folosind spațiul de nume al atributelor instrumentelor externe MoonBit `#icode.*`, compilatorul nu emite niciun avertisment, nefiind necesară dezactivarea niciunui avertisment):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Pornire rapidă

Adăugați `#icode._` pe structuri sau enum-uri (sau adăugați separat `#icode.encode` / `#icode.decode`):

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

Rulați `icode-gen` pentru a genera codul de encodare/decodare `*.icode.mbt` în același director (mod de verificare CI: `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serializați sau deserializați direct în codul de afaceri:

```moonbit
// Encodare și decodare directe
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reutilizarea tamponului de ieș pentru a reduce alocările de memorie
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limită personalizată a lungimii maxime de decodare (împotriva intrărilor malicioase sau defecte)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Structura modulelor

- `anydb/icode/lib`: runtime-ul binar colunar de bază (`Encode`, `Decode`, `Out`, `IcodeError`, decodoare de compresie SIMD și scalare)
- `anydb/icode/ast`: bibliotecă de parsare a sintaxei `#icode.*` și generare de cod, bazată pe `moonbitlang/parser`
- `anydb/icode/icode-gen`: utilitar executabil independent de generare a codului `icode-gen`, care scanează sursa și generează `*.icode.mbt`

## Evaluarea performanței

Bazate pe cele patru seturi de referință `log`, `mesh`, `minecraft_savedata`, `mk48`, comparate cu `moonbitlang/protobuf` oficial și `@json`, pe Native (Apple M2 Max) și Wasm-GC (moonrun release):

- Comparativ cu `moonbitlang/protobuf`: randamentul mediu geometric al serializării pe cele două ținte a crescut de 16,5 ori (Native 31,0x, Wasm-GC 8,8x), al deserializării de 10,8 ori (Native 8,9x, Wasm-GC 13,0x); dimensiunea brută redusă cu 57,5%
- Comparativ cu `core/json`: randamentul mediu geometric al serializării pe cele două ținte a crescut de 23,6 ori (Native 33,1x, Wasm-GC 16,8x), al deserializării de 28,8 ori (Native 26,7x, Wasm-GC 31,1x); dimensiunea brută redusă cu 87,6%

![Comparația randamentului de serializare și deserializare MoonBit (Native și Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Compararea volumului de codificare MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
