# icode-gen

Príkazový nástroj na statickú generáciu kódu pre `anydb/icode`, ktorý na základe oficiálnej syntaxe `moonbitlang/parser` analyzuje externé atribúty `#icode.*` a generuje kód pre kódovanie a dekódovanie bez reflexie.

## Inštalácia

```bash
moon install anydb/icode/icode-gen
```

Predvolene sa nainštaluje do `~/.moon/bin/icode-gen`.

## Použitie v príkazovom riadku

Spustite v koreňovom priečinku projektu alebo v určenom priečinku:

```bash
# Prehľadá aktuálny priečinok a vygeneruje alebo aktualizuje súbory *.icode.mbt
icode-gen

# Prehľadá iba určený balík alebo súbory
icode-gen src/model.mbt lib/

# Overí, či sú vygenerované súbory aktuálne (vhodné pre CI; pri zastaranosti vráti nenulový výstupný kód)
icode-gen --check
```

## Konfigurácia a anotácie

V adresári balíka, v ktorom sa používajú `#icode.*`, nakonfigurujte `moon.pkg` (dvojdílny externý atribút nástroja prirodzene nevyvoláva žiadne varovania, nie je potrebné potláčať žiadne upozornenia kompilátora):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` automaticky načíta `@alias` zo súboru `moon.pkg` v priečinku balíka (predvolene `@icode`; ak sa priamo importuje `"anydb/icode/lib"` bez aliasu, použije sa `@lib`).

Podporované typy a anotácie polí:

- `#icode._`: vygeneruje súčasne kódovač aj dekódovač
- `#icode.encode` / `#icode.decode`: vygeneruje iba logiku kódovania alebo iba logiku dekódovania (možno označovať samostatne alebo v kombinácii)
- `#icode.default` (označenie na štruktúre alebo na koncovom poli): pri dekódovaní starších údajov umožňuje vyplniť chýbajúce koncové polia podľa `Default::default()`
- `#icode.default(expr)` (označenie na poli): chýbajúce polia sa inicializujú vlastným predvoleným výrazom
- `#icode.skip`: preskočí serializáciu a deserializáciu tohto poľa

## Pravidlá prehľadávanía priečinkov

`icode-gen` spracúva iba bežné zdrojové súbory `.mbt` a preskakuje súbory `*.icode.mbt`, `*_test.mbt` a `*_wbtest.mbt`. Pri prehľadávaní automaticky preskakuje nasledujúce priečinky zostavenia, závislostí a skryté priečinky a nesleduje symbolické odkazy, aby sa predišlo chybám spôsobeným neplatnými odkazmi:

- Všetky priečinky začínajúce bodkou (napr. `.git`, `.mooncakes`, `.repos`, `.agents`)
- Priečinky `_build`, `target`, `node_modules`, `doc`, `_tmpl` a priečinky ladenia s príponou `*.dSYM`
