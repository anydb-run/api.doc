# anydb/icode

Native (LLVM) eta Wasm-GC helburu bikoitzetarako MoonBit-en zutabeko binarioen serializazio- eta deserializazio-liburutegia; Rusteko `icode`-ren eta JSeko `@i18n.site/icode`-ren protokoloarekin bateragarria da bytez byte, little-endian ordenari jarraituz.

Antzeko eremuak zutabean berrantolatzen dira, biten konpresioa, PFOR salbuespen-zuzenketa, kateen zatikatutako hiztegia eta v128 SIMD / eskalar kanalarekin konbinatuz, produktotasun handia eta kodetze-bolumen txikia lortuz.

## Instalazioa eta konfigurazioa

Gehitu proiektuari denboraldiaren mendekotasunak eta instalatu kodea sortzeko komando-lineako tresna:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Kodeketa edo dekodeketa behar duen paketearen direktorioan konfiguratu `moon.pkg` (MoonBit-eko tresna kanpokoaren propietateen izen-gespazioko `#icode.*` erabiliz; konpiladoreak ez du abisurik ematen, eta ez da abisurik itxi behar):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Hasteko

Markatu egitura edo enumerazioan `#icode._` (edo banaka markatu `#icode.encode` / `#icode.decode`):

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

Exekutatu `icode-gen` direktorio bereko `*.icode.mbt` kodetze- eta deskodetze-kodea sortzeko (CI egiaztapen moduan, erabili `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Zuzenean serializatu edo deserializatu negozio-kodean:

```moonbit
// Zuzeneko kodetzea eta deskodetzea
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Berrerabili irteera-buferra memoria-esleipenak murrizteko
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Pertsonalizatu deskodetze-luzeraren gehienezko muga (sarrera gaizto eta desitxuratuak saihesteko)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Moduluen osaera

- `anydb/icode/lib`: zutabeko binarioen denboraldiaren funtsezko eragiketak (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD eta eskalar konpresio-deskodetzaileak)
- `anydb/icode/ast`: `moonbitlang/parser`-an oinarritutako `#icode.*` sintaxiaren analisia eta kode-sortzaile liburutegia
- `anydb/icode/icode-gen`: `icode-gen` kode-sortzeko tresna exekutagarri independentea; iturri-kodea eskaneatu eta `*.icode.mbt` fitxategiak sortzen ditu

## Errendimenduaren ebaluazioa

`log`, `mesh`, `minecraft_savedata` eta `mk48` lau erreferentzia-multzoetan oinarrituta, Native (Apple M2 Max) eta Wasm-GC (moonrun release) inguruneetan alderatu `moonbitlang/protobuf` ofiziala eta `@json`:

- `moonbitlang/protobuf`-rekin alderatuta: bi helburuetan serializazioaren batez besteko emari geometrikoa 16.5 aldiz handitu da (Native 31.0x, Wasm-GC 8.8x), desserializazioarena 10.8 aldiz (Native 8.9x, Wasm-GC 13.0x), eta jatorrizko tamaina %57.5 murriztu da
- `core/json`-ekin alderatuta: bi helburuetan serializazioaren batez besteko emari geometrikoa 23.6 aldiz handitu da (Native 33.1x, Wasm-GC 16.8x), desserializazioarena 28.8 aldiz (Native 26.7x, Wasm-GC 31.1x), eta jatorrizko tamaina %87.6 murriztu da

![MoonBit-en serializazioaren eta desserializazioaren emarien konparazioa (Native eta Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit-en kodetze-bolumenaren alderaketa (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
