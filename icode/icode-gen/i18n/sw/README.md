# icode-gen

Zana ya mstari wa amri ya kuzalisha msimbo tuli kwa `anydb/icode`, inayotegemea kichanganuzi rasmi cha sintaksia cha `moonbitlang/parser` kuchanganua sifa za nje za `#icode.*` na kuzalisha msimbo wa usimbaji na usimbuaji bila kutumia reflection.

## Ufungaji

```bash
moon install anydb/icode/icode-gen
```

Kwa chaguo-msingi hufungwa kwenye `~/.moon/bin/icode-gen`.

## Matumizi ya mstari wa amri

Iminisha kwenye fahirisi mkuu ya mradi au fahirisi iliyotajwa:

```bash
# Kagua fahirisi ya sasa na kuzalisha au kusasisha *.icode.mbt
icode-gen

# Kagua kifurushi au faili iliyotajwa pekee
icode-gen src/model.mbt lib/

# Angalia kama faili zilizozalishwa bado ni za hivi karibuni (zinafaa kwa CI; ikiwa zimepita wakati, rudisha msimbo wa kutoka si sifuri)
icode-gen --check
```

## Mipangilio na sifa

Katika saraka ya kifurushi kinachotumia `#icode.*`, sanidi `moon.pkg` (sifa za zana za nje zenye sehemu mbili hazisababishi onyo lolote kwa asili, hivyo hakuna haja ya kuzuia onyo lolote la mkusanyaji):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` itasoma kiotomatiki `@jina la kifupi` katika `moon.pkg` ya fahirisi ya kifurushi (kwa chaguo-msingi ni `@icode`; ikiwa `"anydb/icode/lib"` imeingizwa moja kwa moja bila jina la kifupi, itatumia `@lib`).

Sifa za aina na uga zinazoungwa mkono:

- `#icode._`: huzalisha kisimbaji na kisimbuaji kwa pamoja
- `#icode.encode` / `#icode.decode`: huzalisha mantiki ya usimbaji pekee au ya usimbuaji pekee (sifa hizi zinaweza kutumika kando au pamoja)
- `#icode.default` (iwekwe kwenye muundo au uga wa mwisho): huruhusu maga ya mwisho yaliyokosekana kujazwa kwa `Default::default()` wakati wa kusimbua data ya zamani
- `#icode.default(expr)` (iwekwe kwenye uga): uga usiopatikana huanzishwa kwa kutumia usemi maalum wa thamani ya chaguo-msingi
- `#icode.skip`: hupuuza usawirishaji na utenganishaji wa usawirishaji wa uga huu

## Kanuni za ukaguzi wa fahirisi

`icode-gen` hushughulikia tu msimbo wa chanzo wa kawaida wa `.mbt` na kupuuza `*.icode.mbt`, `*_test.mbt` na `*_wbtest.mbt`. Wakati wa kukagua, hupuuza kiotomatiki fahirisi zifuatazo za ujenzi, viambato na zilizofichwa, na haifuatilii viungo vya ishara ili kuepuka hitilafu za viungo visivyotegemea:

- Fahirisi zote zinazoanza na `.` (kama `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` na fahirisi za alama za uchunguzi `*.dSYM`
