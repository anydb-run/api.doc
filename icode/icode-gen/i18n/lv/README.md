# icode-gen

`anydb/icode` statiskās koda ģenerēšanas komandrindas rīks, kas, izmantojot `moonbitlang/parser` oficiālo sintakses analizātāju, analizē ārējos atribūtus `#icode.*` un ģenerē kodēšanas un dekodēšanas kodu bez refleksijas.

## Instalēšana

```bash
moon install anydb/icode/icode-gen
```

Pēc noklusējuma tiek instalēts `~/.moon/bin/icode-gen`.

## Komandrindas lietojums

Izpildiet projekta saknes katalogā vai norādītajā katalogā:

```bash
# Skenēt pašreizējo katalogu un ģenerēt vai atjaunināt *.icode.mbt
icode-gen

# Skenēt tikai norādīto pakotni vai failus
icode-gen src/model.mbt lib/

# Pārbaudīt, vai ģenerētie faili ir aktuāli (piemērots CI; novecojušu gadījumā atgriež nenulles izejas kodu)
icode-gen --check
```

## Konfigurēšana un anotācijas

Pakotnes direktorijā, kurā tiek izmantots `#icode.*`, konfigurējiet `moon.pkg` (divdaļīgie ārējo rīku atribūti pēc savas būtības nerada brīdinājumus, tāpēc nav jāslāpē neviens kompilatora brīdinājums):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` automātiski nolasīs pakotnes kataloga `moon.pkg` failā norādīto `@alias` (pēc noklusējuma `@icode`; ja `"anydb/icode/lib"` tiek importēts tieši bez alias, tiek izmantots `@lib`).

Atbalstītās tipu un lauku anotācijas:

- `#icode._`: vienlaikus ģenerē kodētāju un dekodētāju
- `#icode.encode` / `#icode.decode`: ģenerē tikai kodēšanas vai tikai dekodēšanas loģiku (var norādīt atsevišķi vai kombinēti)
- `#icode.default` (norādīts struktūrai vai beigu laukiem): dekodējot vecos datus, ļauj aizpildīt trūkstošos beigu laukus ar `Default::default()`
- `#icode.default(expr)` (norādīts laukam): trūkstošais lauks tiek inicializēts ar pielāgotu noklusējuma izteiksmi
- `#icode.skip`: izlaiž šī lauka serializāciju un deserializāciju

## Katalogu skenēšanas noteikumi

`icode-gen` apstrādā tikai parastos `.mbt` pirmkoda failus, izlaižot `*.icode.mbt`, `*_test.mbt` un `*_wbtest.mbt`. Skenēšanas laikā automātiski tiek izlaisti šādi būvēšanas, atkarību un slēptie katalogi, un netiek ietvertas simboliskās saites, lai izvairītos no kļūdām, ko rada nederīgas saites:

- Visi katalogi, kuru nosaukums sākas ar `.` (piemēram, `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` un `*.dSYM` atkoda simbolu katalogi
