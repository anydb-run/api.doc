# icode-gen

Az `anydb/icode` statikuskód-generáló parancssori eszköze, amely a `moonbitlang/parser` hivatalos szintaktikai elemzőjére épülve értelmezi a `#icode.*` külső attribútumokat, és reflexiómentes kódolási és dekódolási kódot generál.

## Telepítés

```bash
moon install anydb/icode/icode-gen
```

Alapértelmezés szerint a `~/.moon/bin/icode-gen` útra települ.

## Parancssori használat

Futtassa a projekt gyökérkönyvtárában vagy egy megadott könyvtárban:

```bash
# A jelenlegi könyvtár beolvasása, majd a *.icode.mbt fájlok létrehozása vagy frissítése
icode-gen

# Csak a megadott csomagok vagy fájlok beolvasása
icode-gen src/model.mbt lib/

# Az előállított fájlok naprakészségének ellenőrzése (CI-hez alkalmas; lejárt állapotban nem nulla kilépési kódot ad vissza)
icode-gen --check
```

## Konfiguráció és annotációk

A `#icode.*` attribútumokat használó csomag könyvtárában konfigurálja a `moon.pkg` fájlt (a két részből álló külsőeszköz-attribútumok eleve nem okoznak figyelmeztetéseket, ezért semmilyen fordítói figyelmeztetést sem kell elnyomni):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

A `icode-gen` automatikusan elolvassa a csomag könyvtárának `moon.pkg` fájljában megadott `@alias` értéket (alapértelmezetten `@icode`; ha közvetlenül az `"anydb/icode/lib"` importálása történik alias nélkül, akkor `@lib` használatos).

Támogatott típus- és mezőannotációk:

- `#icode._`: kódolót és dekódolót is generál
- `#icode.encode` / `#icode.decode`: csak kódolási vagy csak dekódolási logikát generál (külön-külön vagy kombinálva is megadható)
- `#icode.default` (struktúrára vagy zárómezőre helyezve): lehetővé teszi, hogy régi adatok dekódolásakor a hiányzó zárómezők a `Default::default()` alapján kapjanak értéket
- `#icode.default(expr)` (mezőre helyezve): a hiányzó mezőt egyéni alapértelmezett kifejezéssel inicializálja
- `#icode.skip`: kihagyja az adott mező szerializálását és deszerializálását

## Könyvtárbeolvasási szabályok

A `icode-gen` kizárólag szabványos `.mbt` forráskódot dolgoz fel, és kihagyja a `*.icode.mbt`, `*_test.mbt` valamint `*_wbtest.mbt` fájlokat. Beolvasás közben automatikusan kihagyja az alábbi építési, függőségi és rejtett könyvtárakat, továbbá nem követi a szimbolikus linkeket, hogy elkerülje a szakadt linkekből fakadó hibákat:

- Minden `.` jellel kezdődő könyvtár (pl. `.git`, `.mooncakes`, `.repos`, `.agents`)
- A `_build`, `target`, `node_modules`, `doc`, `_tmpl` könyvtárak, valamint a `*.dSYM` hibakeresési szimbólumkönyvtárak
