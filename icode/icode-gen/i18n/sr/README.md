# icode-gen

`anydb/icode` je alat komandne linije za statičku generaciju koda; na osnovu zvanične sintakse iz `moonbitlang/parser` analizira spoljne atribute `#icode.*` i generiše kod za kodiranje i dekodiranje bez refleksije.

## Инсталација

```bash
moon install anydb/icode/icode-gen
```

Подразумевано се инсталира на `~/.moon/bin/icode-gen`.

## Коришћење командне линије

Извршити у коренском директоријуму пројекта или у наведеном директоријуму:

```bash
# Скенирајте текући директоријум и генеришите или ажурирајте *.icode.mbt
icode-gen

# Скенирајте само наведени пакет или датотеке
icode-gen src/model.mbt lib/

# Проверите да ли су генерисане датотеке најновије (погодно за CI; ако су застареле, враћа код изласка различит од нуле)
icode-gen --check
```

## Конфигурација и анотације

U direktorijumu paketa koji koristi `#icode.*` konfigurisati `moon.pkg` (dvodelni atribute spoljnih alata prirodno ne daju upozorenja, nije potrebno blokirati nikakva upozorenja kompajlera):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` аутоматски чита `@alias` из `moon.pkg` у директоријуму пакета (подразумевано је `@icode`; ако се директно увози `"anydb/icode/lib"` без алијаса, користи се `@lib`).

Подржане анотације за типове и поља:

- `#icode._`: generiše i encoder i decoder
- `#icode.encode` / `#icode.decode`: generiše samo kodiranje ili samo dekodiranje (oznake se mogu koristiti zasebno ili zajedno)
- `#icode.default` (naveđe se na strukturi ili zadnjem polju): pri dekodiranju starih podataka omogućava popunjavanje nedostajućih zadnjih polja vrednošću `Default::default()`
- `#icode.default(expr)` (naveđe se na polju): nedostajuće polje se inicijalizuje korisnički zadatim izrazom za podrazumešanu vrednost
- `#icode.skip`: preskače serijalizaciju i deserijalizaciju ovog polja

## Правила скенирања директоријума

`icode-gen` обрађује само обичне изворне `.mbt` датотеке и прескаче `*.icode.mbt`, `*_test.mbt` и `*_wbtest.mbt`. При скенирању аутоматски прескаче следеће директоријуме за изградњу, зависности и скривене директоријуме, а не прати симболичке линкове како би се избегле грешке због неважећих линкова:

- сви директоријуми који почињу са `.` (као што су `.git`, `.mooncakes`, `.repos`, `.agents`)
- директоријуми `_build`, `target`, `node_modules`, `doc`, `_tmpl`, као и директоријуми са симболима за отклањање грешака `*.dSYM`
