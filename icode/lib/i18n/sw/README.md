# icode/lib

MoonBit ni maktaba ya msingi ya ukariri na kurejesha data ya binari kwa mtindo wa safu, iliyolenga malengo mawili: Native (LLVM) na Wasm-GC.

Viwanja vya aina moja hupangwa upya kama safu na kushikilizwa ili kulinganisha ukubwa mdogo na kasi kubwa ya utiririshaji, na pia kudhihirisha utaratibu wa protokoli ya enedi ya kidogo ya `icode` ya Rust.

## Tathmini ya utendaji

${ ./bench.md }

## Mifano ya Usakinishaji na Matumizi

Sakinisha utegemezi na zana za kuzalisha msimbo:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Katika `moon.pkg`, ingiza runtime (`#icode.*` ni nafasi ya majina ya sifa za zana za nje za MoonBit, sifuri ya onyo ya kompyaila):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Ongeza alama ya `#icode._` kwenye muundo au enumeration, uendeshe `icode-gen` ili kuzalisha msimbo wa kuunda na kutenganisha wa `*.icode.mbt`, kisha uichamie moja kwa moja:

```moonbit
// Ukariri na kurejesha moja kwa moja
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Kutumia tena buferu ya tokeo ili kupunguza ugawaji wa kumbukumbu
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kuweka kikomo cha kipekee cha urefu wa kurejesha (kuzuia ingizo hatari zilizobadilishwa)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Vizio vya msingi

- `encode`: Hukariri thamani iliyotekeleza `Encode` kuwa mtiririko wa byte wenye enedi ya kidogo na uliobainishwa kikamilifu
- `encode_with_out`: Hukariri data kwa kutumia tena buferu ya `Out`
- `decode`: Hukariri thamani iliyotekeleza `Decode` kwa kutumia kikomo cha chaguo-msingi; ikiwa kushindwa, hutupa `IcodeError`
- `decode_with_limit`: Hukariri data kwa kutumia kikomo cha kipekee cha urefu wa safu
- `Out::new` / `Out::clear`: Huanzisha na kufuta buferu ya ukariri inayoweza kutumiwa tena
- `IcodeError`: Enumeration ya makosa ya kurejesha (inayojumuisha kuvuka kikomo, ukariri usio sahihi, kushindwa kwa uthibitishaji wa UTF-8, ufunguo uliojirudia, na kadhalika)
