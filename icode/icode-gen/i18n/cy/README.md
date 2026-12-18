# icode-gen

Offeryn llinell gorchymyn i gynhyrchu cod statig ar gyfer `anydb/icode`, sy'n defnyddio gramadeg swyddogol `moonbitlang/parser` i ddehongli nodweddion allanol `#icode.*` ac i gynhyrchu cod cyfaddawdu a datgyfaddawdu heb adlewyrchiad.

## Gosod

```bash
moon install anydb/icode/icode-gen
```

Yn ddiofyn, gosodir i `~/.moon/bin/icode-gen`.

## Defnydd llinell orchymyn

Rhagorwch yn nhrefn flaenllaw'r prosiect neu mewn cyfeiriadur penodol:

```bash
# Sganio'r cyfeiriadur cyfredol a chynhyrchu neu ddiweddaru `*.icode.mbt`
icode-gen

# Sganio dim ond y pecyn neu'r ffeil benodol
icode-gen src/model.mbt lib/

# Gwirios a yw'r ffeiliau a gynhyrchwyd yn gyfredol (addas ar gyfer CI; os ydynt wedi dyddio, dychwelir cod allan nad yw'n sero)
icode-gen --check
```

## Cyfluniad a nodiadau

Yn y cyfeiriadur pecyn sy'n defnyddio `#icode.*`, cyflwynwch `moon.pkg` (nid oes angen cuddio unrhyw rybuddion y cyfieithydd gan fod nodweddion offeryn allanol dwy gam yn naturiol heb unrhyw rybuddion):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Bydd `icode-gen` yn darllen yn awtomatig `@alias` o `moon.pkg` y cyfeiriadur pecyn (yn ddiofyn, `@icode`; os yw `"anydb/icode/lib"` yn cael ei fewnosod yn uniongyrchol heb alias, defnyddir `@lib`).

Nodiadau mathau a maesau sy'n cael eu cefnogi:

- `#icode._`: cynhyrchu'r cyfaddawdydd a'r datgyfaddawdydd ar y cyd
- `#icode.encode` / `#icode.decode`: cynhyrchu'r rhesymeg cyfaddawdu neu'r rhesymeg datgyfaddawdu yn unig (gellir eu nodi ar wahân neu ar y cyd)
- `#icode.default` (nodir ar strwythur neu faes olaf): yn caniatáu, wrth ddatgyfaddau data hynaf, lenwi meysydd olaf sydd ar goll yn ôl `Default::default()`
- `#icode.default(expr)` (nodir ar faes): cychwynnau maes sydd ar goll gyda mynegiad rhagosodedig addasol
- `#icode.skip`: neilltuo'r maes hwn rhag cael ei seirioli na'i ddatseirioli

## Rheolau sganio cyfeiriadur

Dim ond ffeiliau cod ffynhonnell `.mbt` cyffredin y mae `icode-gen` yn eu trin; mae'n neilltuo `*.icode.mbt`, `*_test.mbt` a `*_wbtest.mbt`. Wrth sganio, mae'n neilltuo'n awtomatol y cyfeiriaduron adeiladu, dibyniaethau a chuddiedig canlynol, ac nid yw'n dilyn dolenni symbolig er mwyn osgoi camgymeriadau dolenni ar goll:

- Holl gyfeiriaduron sy'n dechrau ag `.` (fel `.git`, `.mooncakes`, `.repos`, `.agents`)
- Cyfeiriaduron symbolau debugio `_build`, `target`, `node_modules`, `doc`, `_tmpl` a `*.dSYM`
