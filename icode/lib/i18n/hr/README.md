# icode/lib

MoonBitova središnja biblioteka za stupčnu binarnu serializaciju i deserializaciju, namijenjena dvostrukim ciljevima Native (LLVM) i Wasm-GC.

Polja iste vrste reorganizirana su i komprimirana po stupcima, čime se istodobno postižu mali volumen i visok protok, uz usklađenost s protokolom malog endijana Rustove verzije `icode`.

## Procjena performansi

${ ./bench.md }

## Primjeri instalacije i uporabe

Instalirajte ovisnosti i alat za generiranje koda:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

U `moon.pkg` uvezite runtime (`#icode.*` pripada prostoru imena vanjskih alata MoonBit, bez upozorenja kompilatora):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Na strukture ili enumeracije dodajte oznaku `#icode._`, pokrenite `icode-gen` za generiranje koda za kodiranje i dekodiranje `*.icode.mbt`, a zatim ga izravno pozovite:

```moonbit
// Izravno kodiranje i dekodiranje
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Ponovna uporaba izlaznog spremišta radi smanjenja dodjele memorije
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Prilagodljiva gornja granica duljine dekodiranja (za zaštitu od zlonamjernih iskrivljenih ulaza)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Ključna sučelja

- `encode`: serializira vrijednost koja implementira `Encode` u deterministički bajtovni tok malog endijana
- `encode_with_out`: serializira podatke ponovnom uporabom spremišta `Out`
- `decode`: dekodira vrijednost koja implementira `Decode` uz zadanu gornju granicu; u slučaju neuspjeha baca `IcodeError`
- `decode_with_limit`: dekodira uz prilagodljivu gornju granicu duljine stupca
- `Out::new` / `Out::clear`: stvara odnosno resetira spremište za kodiranje koje se može ponovno upotrijebiti
- `IcodeError`: enumeracija pogreški dekodiranja (uključuje prekoračenje granice, neispravno kodiranje, neuspjelu provjeru UTF-8-a, dupli ključevi i dr.)
