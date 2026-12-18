# icode/lib

MoonBit – jadrová knižnica pre sloupcovú binárnu serializáciu a deserializáciu, určená pre ciele Native (LLVM) aj Wasm-GC.

Polia rovnakej kategórie sa preskupujú a komprimujú podľa stĺpcov, čím sa spája malá veľkosť s vysokou priepustnosťou; zároveň zostáva zachovaná zhoda protokolu s little-endian poradiom pre rustovú verziu `icode`.

## Hodnotenie výkonu

${ ./bench.md }

## Príklady inštalácie a používania

Inštalácia závislostí a nástroja na generovanie kódu:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

V súbore `moon.pkg` importujte runtime (`#icode.*` patrí do priestoru mien externých nástrojových atribútov MoonBit, takže kompilátor nevydáva žiadne varovanie):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Na štruktúru alebo enum pridajte značku `#icode._`, spustite `icode-gen` na vygenerovanie kódov pre kódovanie a dekódovanie `*.icode.mbt` a následne ich priamo zavolajte:

```moonbit
// Priame kódovanie a dekódovanie
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Opätovné použitie výstupnej vyrovnávacej pamäte na zníženie alokácie pamäte
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Vlastný horný limit dĺžky pri dekódovaní (na ochranu pred škodlivými neplatnými vstupmi)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Jadrové rozhrania

- `encode`: serializuje hodnotu implementujúcu `Encode` do deterministického bajtového prúdu v little-endian poradí
- `encode_with_out`: serializuje hodnotu s opätovným použitím vyrovnávacej pamäte `Out`
- `decode`: dekóduje hodnotu implementujúcu `Decode` s predvoleným horným limitom; v prípade chyby vyhodí `IcodeError`
- `decode_with_limit`: dekóduje hodnotu s vlastným horným limitom dĺžky stĺpca
- `Out::new` / `Out::clear`: vytvorí alebo vynuluje opakovane použiteľnú vyrovnávaciu pamäť na kódovanie
- `IcodeError`: výčet chýb dekódovania (vrátane prekročenia limitu, neplatnej kódovacej štruktúry, zlyhania overenia UTF-8, duplicitných kľúčov a ďalších)
