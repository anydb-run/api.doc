# icode-gen

`anydb/icode` statinio kodo generavimo komandinės eilutės įrankis, remiantis oficialiąja `moonbitlang/parser` gramatika, analizuoja išorines `#icode.*` savybes ir generuoja kodavimo bei dekodavimo kodą be refleksijos.

## Įdiegimas

```bash
moon install anydb/icode/icode-gen
```

Numatytasis įdiegimas į `~/.moon/bin/icode-gen`.

## Komandinės eilutės naudojimas

Projekto šakniniame kataloge arba nurodytame kataloge vykdykite:

```bash
# Nuskenuokite esamą katalogą ir sugeneruokite arba atnaujinkite *.icode.mbt
icode-gen

# Nuskenuokite tik nurodytą paketą arba failą
icode-gen src/model.mbt lib/

# Patikrinkite, ar sugeneruoti failai yra naujausi (tinka CI; pasibaigus galiojimui grąžinamas nenulinis išėjimo kodas)
icode-gen --check
```

## Konfigūravimas ir anotacijos

Paketo kataloge, kuriame naudojamos `#icode.*` savybės, sukonfigūruokite `moon.pkg` (dviejų dalių išorinių įrankių savybės natūraliai nesukelia jokių įspėjimų, todėl nereikia slopinti jokių kompiliatoriaus įspėjimų):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` automatiškai perskaito paketo katalogo `moon.pkg` faile nurodytą `@alias` (numatytasis – `@icode`; jei tiesiogiai importuojamas `"anydb/icode/lib"` be aliaso, naudojamas `@lib`).

Palaikomos tipų ir laukų anotacijos:

- `#icode._`: kartu generuojamas koduotojas ir dekoduotojas
- `#icode.encode` / `#icode.decode`: generuojama tik kodavimo arba tik dekodavimo logika (galima žymėti atskirai arba kartu)
- `#icode.default` (žymima struktūrai arba galiniams laukams): dekoduojant senus duomenis leidžia trūkstamus galinius laukus užpildyti pagal `Default::default()`
- `#icode.default(expr)` (žymima laukui): trūkstami laukai inicializuojami pasirinktąja numatytąja išraiška
- `#icode.skip`: praleidžiamas šio lauko serializavimas ir deserializavimas

## Katalogų skenavimo taisyklės

`icode-gen` apdoroja tik paprastus `.mbt` šaltinio failus ir praleidžia `*.icode.mbt`, `*_test.mbt` bei `*_wbtest.mbt`. Skenuodamas automatiškai praleidžia šiuos kūrimo, priklausomybių ir paslėptus katalogus, taip pat neseka simbolinėmis nuorodomis, kad būtų išvengta klaidų dėl negaliojančių nuorodų:

- visi katalogai, pradedantys `.` (pvz., `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` bei `*.dSYM` derinimo simbolių katalogai
