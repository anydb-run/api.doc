# icode/lib

MoonBit är ett kärnbibliotek för kolumnbaserad binär serialisering och deserialisering, avsett för både Native (LLVM) och Wasm-GC.

Fält av samma typ grupperas och komprimeras i kolumner, vilket balanserar liten storlek med hög genomströmning, och bibehåller samma little-endian-protokoll som Rust-versionen av `icode`.

## Prestandautvärdering

${ ./bench.md }

## Exempel på installation och användning

Installera beroenden och kodgenereringsverktyg:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importera körtiden i `moon.pkg` (`#icode.*` tillhör MoonBits externa verktygsnamnrymd för egenskaper, inga kompilatorvarningar):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Lägg till markeringen `#icode._` på en struct eller enum, kör `icode-gen` för att generera `*.icode.mbt`-filen för kodning/avkodning och anropa den direkt:

```moonbit
// Direkt kodning och avkodning
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Återanvänd utdata-bufferten för att minska minnesallokeringar
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Anpassad övre gräns för avkodningslängd (för att förhindra skadligt formatad indata)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Kärngränssnitt

- `encode`: Serialiserar ett värde som implementerar `Encode` till en deterministisk little-endian-byteström
- `encode_with_out`: Använder en befintlig `Out`-buffert för serialisering
- `decode`: Avkodar ett värde som implementerar `Decode` med standardgränsen; vid fel kastas `IcodeError`
- `decode_with_limit`: Avkodar med en anpassad övre gräns för kolumnlängd
- `Out::new` / `Out::clear`: Skapar respektive återställer en återanvändbar kodningsbuffert
- `IcodeError`: Enum för avkodningsfel (inklusive gränsöverskridning, ogiltig kodning, misslyckad UTF-8-validering, dubbletter av nycklar med mera)
