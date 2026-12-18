# icode-gen

La statika kodgenerila komandlinia ilo de `anydb/icode`, baze de la oficiala sintaksa analizilo `moonbitlang/parser`, analizas eksterajn atributojn `#icode.*` kaj generas kodon por kodado kaj malkodado sen reflekto.

## Instalado

```bash
moon install anydb/icode/icode-gen
```

Defaŭte instalata al `~/.moon/bin/icode-gen`.

## Komandlinia uzo

Ekspluatu en la radika katalogo de la projekto aŭ en indikita katalogo:

```bash
# Skanu la nunan katalogon kaj generu aŭ ĝisdatigu *.icode.mbt
icode-gen

# Skanu nur indikitan pakon aŭ dosieron
icode-gen src/model.mbt lib/

# Kontrolu, ĉu la generitaj dosieroj estas aktualaj (taŭge por CI; se malnovaj, revenu kun malsama ol nula elira kodo)
icode-gen --check
```

## Agordoj kaj notoj

En la paketa direktorio, kiu uzas `#icode.*`, agordu `moon.pkg` (la du-staĝa eksterila ila atributo nature donas nul avertojn, do ne bezonas bloki ajnan kompilaran averton):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` aŭtomate legos `@aliaso` en la `moon.pkg` de la pakokatalogo (defaŭlte `@icode`; se oni rekte importas `"anydb/icode/lib"` sen aliaso, tiam oni uzas `@lib`).

Subtenataj tipoj kaj notoj por kampoj:

- `#icode._`: generu samtempe kodilon kaj malkodilon
- `#icode.encode` / `#icode.decode`: generu nur kodan aŭ nur malkodan logikon (povas esti indikita aparte aŭ kombine)
- `#icode.default` (metita sur strukturon aŭ kampojn ĉe la fino): permesas, ke dum malkodado de malnovaj datumoj la mankantaj kampoj ĉe la fino estu plenigitaj per `Default::default()`
- `#icode.default(expr)` (metita sur kampon): mankanta kampo estu inicialigita per persona defaŭlta esprimo
- `#icode.skip`: preteriru la seriadon kaj deseriadon de tiu ĉi kampo

## Reguloj pri katalogoskanado

`icode-gen` traktas nur ordinarajn `.mbt` fontdosierojn kaj preteriras `*.icode.mbt`, `*_test.mbt` kaj `*_wbtest.mbt`. Dum skanado ĝi aŭtomate preteriras jenajn konstruajn, dependajn kaj kaŝitajn katalogojn, kaj ne sekvas simbolaĵajn ligojn por eviti erarojn pro rompitaj ligoj:

- Ĉiuj katalogoj komenciĝantaj per `.` (ekz. `.git`, `.mooncakes`, `.repos`, `.agents`)
- Katalogoj `_build`, `target`, `node_modules`, `doc`, `_tmpl` kaj debugaj simbolkatalogoj `*.dSYM`
