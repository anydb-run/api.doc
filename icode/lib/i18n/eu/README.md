# icode/lib

MoonBit-en zutabe-bidezko binario-sekuentziazio eta dessekuentziazio funtsezko liburutegia, Native (LLVM) eta Wasm-GC helburu bikoitzetarako.

Antzeko eremuek zutabeetan birkonfiguratu eta konprimitzen dira, tamaina txikia eta zama-igor handia bateratuz; gainera, Rusteko `icode`-ren little-endian linea-protokoloarekin bateragarritasuna mantentzen du.

## Errendimendu-ebaluazioa

${ ./bench.md }

## Instalazio eta erabilera adibideak

Installatu mendekotasunak eta kode sortzeko tresna:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg`-n inportatu exekuzio-denborako liburutegia (`#icode.*` MoonBit-eko kanpoko tresnen propietate-espaziora dagokio; konpilatzeak abisurik ez sortzen):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Gehitu `#icode._` marka egitura edo enumerazio bati, exekutatu `icode-gen` `*.icode.mbt` kodetu-deskodetu kodea sortzeko, eta deitu zuzenean:

```moonbit
// Kodetze eta deskodetze zuzenak
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Irteera-buferra berrerabiliz memoria-esleipenak murriztea
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Deskodetzearen gehieneko luzera pertsonalizatua (sarrera maliziotsu edo deformatuetatik babesteko)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfaze nagusiak

- `encode`: `Encode` inplementatzen duen balioa deterministiko little-endian byte-fluxu bihurtzen du.
- `encode_with_out`: `Out` buferra berrerabiliz sekuentziazioa egiten du.
- `decode`: `Decode` inplementatzen duen balioa deskodetzen du lehenetsitako muga erabiliz; huts eginez gero, `IcodeError` jaurten du.
- `decode_with_limit`: Zutabe-luzeraren muga pertsonalizatua erabiliz deskodetzen du.
- `Out::new` / `Out::clear`: Kodetzeko berrerabilgarri den buferra sortzen eta berreskuratzen dute.
- `IcodeError`: Deskodetze-erroreen enumerazioa (muga-hausteak, kodetze deformatuak, UTF-8 egiaztapen-hutsak, giltza bikoitzak eta abar barne).
