# icode-gen

Statiskt kommandoradsverktyg för kodgenerering i `anydb/icode`, som baserat på `moonbitlang/parser` officiella syntax tolkar `#icode.*`-externa attribut och genererar kod för kodning och avkodning utan reflektion.

## Installation

```bash
moon install anydb/icode/icode-gen
```

Standardinstallationen sker till `~/.moon/bin/icode-gen`.

## Användning via kommandoraden

Kör kommandot i projektets rotkatalog eller i en angiven katalog:

```bash
# Skanna den aktuella katalogen och generera eller uppdatera *.icode.mbt
icode-gen

# Skanna endast angivna paket eller filer
icode-gen src/model.mbt lib/

# Kontrollera om de genererade filerna är aktuella (lämpligt för CI; returnerar en icke-noll exitkod om filerna är föråldrade)
icode-gen --check
```

## Konfiguration och annoteringar

Konfigurera `moon.pkg` i paketkatalogen där `#icode.*` används (tvåstegs externa verktygsattribut ger naturligt noll varningar, inga kompilatorvarningar behöver döljas):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` läser automatiskt `@alias` från paketkatalogens `moon.pkg`-fil (standardvärdet är `@icode`; om `"anydb/icode/lib"` importeras direkt utan alias används `@lib`).

Stödda typer och fältannoteringar:

- `#icode._`: Genererar både kodare och avkodare.
- `#icode.encode` / `#icode.decode`: Genererar endast kodningslogik eller endast avkodningslogik (kan anmärkas separat eller i kombination).
- `#icode.default` (används på en struktur eller ett sista fält): Tillåter att saknade sista fält fylls med `Default::default()` vid avkodning av äldre data.
- `#icode.default(expr)` (används på ett fält): Saknade fält initieras med ett anpassat standarduttryck.
- `#icode.skip`: Hoppar över serialisering och deserialisering av detta fält.

## Regler för katalogskanning

`icode-gen` bearbetar endast vanliga `.mbt`-källfiler och ignorerar `*.icode.mbt`, `*_test.mbt` och `*_wbtest.mbt`. Vid skanning ignoreras följande bygg-, beroende- och dolda kataloger automatiskt, och symboliska länkar följs inte för att undvika fel vid trasiga länkar:

- Alla kataloger som börjar med `.` (t.ex. `.git`, `.mooncakes`, `.repos`, `.agents`)
- Katalogerna `_build`, `target`, `node_modules`, `doc`, `_tmpl` samt felsökningsymbolkataloger med ändelsen `*.dSYM`
