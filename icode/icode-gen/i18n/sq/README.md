# icode-gen

Mjeti i linjës së komandës për gjenerimin statik të kodit i `anydb/icode`, bazuar në analizatorin zyrtar të sintaksës `moonbitlang/parser`, i cili analizon atributet e jashtme `#icode.*` dhe gjeneron kod encodimi/dekodimi pa reflektim.

## Instalimi

```bash
moon install anydb/icode/icode-gen
```

Në mënyrë standarde instalohet në `~/.moon/bin/icode-gen`.

## Përdorimi në linjën e komandës

Ekzekutoni në direktorin rrënjë të projektit ose në një direktori të caktuar:

```bash
# Skanon direktorin aktual dhe gjeneron ose përditëson *.icode.mbt
icode-gen

# Skanon vetëm paketën ose skedarin e caktuar
icode-gen src/model.mbt lib/

# Kontrollon nëse skedarët e gjeneruar janë të fundit (përshtatshëm për CI; nëse janë të vjetruar, kthen kod daljeje jozero)
icode-gen --check
```

## Konfigurimi dhe anotimet

Në direktorinë e paketës që përdor `#icode.*`, konfiguroni `moon.pkg` (atributet e mjetit të jashtëm me dy segmente japin natyrshëm zero paralajmërime, pa nevojë për të fshehur asnjë paralajmërim të kompilatorit):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` lexon automatikisht `@alias`-in në `moon.pkg` të direktorit të paketës (vlera parazgjedhëse është `@icode`; nëse importoni drejtpërdrejt `"anydb/icode/lib"` pa alias, përdoret `@lib`).

Anotimet e mbështetura për llojet dhe fushat:

- `#icode._`: Gjeneron njëkohësisht encoduesin dhe dekoduesin
- `#icode.encode` / `#icode.decode`: Gjeneron vetëm logjikën e encodimit ose vetëm atë të dekodimit (mund të shënohen veçmas ose së bashku)
- `#icode.default` (shënohet në strukturë ose në fushën e fundit): Lejon që gjatë dekodimit të të dhënave të vjetra, fushat e munguara të fundit të plotësohen sipas `Default::default()`
- `#icode.default(expr)` (shënohet në fushë): Fushat e munguara inicializohen me një shprehje paraprake të personalizuar
- `#icode.skip`: Anashkalon serializimin dhe deserializimin e kësaj fushe

## Rregullat e skanimit të direktorive

`icode-gen` trajton vetëm skedarët e zakonshëm burimorë `.mbt` dhe anashkalon `*.icode.mbt`, `*_test.mbt` dhe `*_wbtest.mbt`. Gjatë skanimit, anashkalon automatikisht direktoriet e mëposhtme të ndërtimit, të varësive dhe të fshehta, si dhe nuk ndjek lidhjet simbolike për të shmangur gabimet nga lidhjet e pezulluara:

- Të gjitha direktoriet që fillojnë me `.` (si `.git`, `.mooncakes`, `.repos`, `.agents`)
- Direktoret `_build`, `target`, `node_modules`, `doc`, `_tmpl` si dhe direktoret e simboleve të debugimit `*.dSYM`
