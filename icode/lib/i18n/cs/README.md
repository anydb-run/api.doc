# icode/lib

MoonBit – stěžejní knihovna pro sloupcovou binární serializaci a deserializaci, zaměřená na dvojí cílovou platformu Native (LLVM) a Wasm-GC.

Pole stejného typu jsou přeorganizována a komprimována do sloupců, čímž se současně dosahuje malé velikosti i vysoké propustnosti; zároveň zůstává zachována shoda s little-endian řadou přenosového protokolu Rust verze `icode`.

## Hodnocení výkonu

${ ./bench.md }

## Instalace a příklady použití

Instalace závislostí a nástrojů pro generování kódu:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

V `moon.pkg` importujte runtime (`#icode.*` je jmenný prostor externích nástrojových atributů MoonBit, bez varování kompilátoru):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Na strukturu nebo výčet přidejte značku `#icode._`, spusťte `icode-gen` a po vygenerování kódů pro kódování a dekódování `*.icode.mbt` je přímo zavolejte:

```moonbit
// Přímé kódování a dekódování
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Opakované použití výstupního bufferu omezuje alokaci paměti
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Vlastní horní mez délky při dekódování (ochrana před škodlivě upravenými vstupy)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Hlavní rozhraní

- `encode`: serializuje hodnotu implementující `Encode` do deterministického bajtového proudu v little-endian pořadí
- `encode_with_out`: provádí serializaci s opakovaným použitím bufferu `Out`
- `decode`: dekóduje hodnotu implementující `Decode` s výchozí horní mezí; v případě selhání vyhodí `IcodeError`
- `decode_with_limit`: dekóduje s vlastním nastavením horní meze délky sloupce
- `Out::new` / `Out::clear`: vytváří a resetuje znovu použitelný kódovací buffer
- `IcodeError`: výčet chyb dekódování (včetně překročení mezí, vadného kódování, selhání ověření UTF-8, duplicitních klíčů aj.)
