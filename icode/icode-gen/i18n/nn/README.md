# icode-gen

Statisk kodegenererings-CLI-verktøy for `anydb/icode`, som tolkar `#icode.*`-eksterne eigenskapar med den offisielle `moonbitlang/parser`-syntaksen og genererer refleksjonsfri kodings- og dekodingskode.

## Installasjon

```bash
moon install anydb/icode/icode-gen
```

Installerast som standard i `~/.moon/bin/icode-gen`.

## Bruk på kommandolinja

Kjør i rotmappa til prosjektet eller i ei oppgjeven mappe:

```bash
# Skann den gjeldande mappa og generer eller oppdater *.icode.mbt
icode-gen

# Skann berre det oppgjevne pakketalet eller filen
icode-gen src/model.mbt lib/

# Kontroller om dei genererte filane er oppdaterte (eigna for CI; returnerer ein ikkje-null-avsluttingskode dersom dei er utdaterte)
icode-gen --check
```

## Konfigurasjon og annotasjonar

Konfigurer `moon.pkg` i pakkekatalogen der `#icode.*` er i bruk (eksterne verktøy-eigenskapar i to steg gjev naturlegvis ingen åtvaringar, utan at ein treng dempe nokon kompilaråtvaringar):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` les automatisk `@alias` i `moon.pkg` i pakkemappa (standard er `@icode`; dersom ein importerer `"anydb/icode/lib"` direkte utan alias, blir `@lib` brukt).

Støtta typar og feltannotasjonar:

- `#icode._`: Genererer både kodar og dekodar
- `#icode.encode` / `#icode.decode`: Genererer berre koding eller berre dekoding (kan merkast kvar for seg eller i kombinasjon)
- `#icode.default` (merkt på ein struktur eller eit av dei siste felta): Tillèt at manglande siste felt blir fylt med `Default::default()` ved dekoding av eldre data
- `#icode.default(expr)` (merkt på eit felt): Manglande felt blir initialisert med eit eige standarduttrykk
- `#icode.skip`: Hoppar over serialisering og deserialisering av dette feltet

## Reglar for mappeskanning

`icode-gen` handsamar berre vanleg `.mbt`-kjeldekode og hoppar over `*.icode.mbt`, `*_test.mbt` og `*_wbtest.mbt`. Under skanninga blir følgjande byggje-, avhengigheits- og skjulte mapper automatisk hoppa over, og symboliske lenkjer blir ikkje følgde for å unngå feil på grunn av brotne lenkjer:

- Alle mapper som byrjar med `.` (til dømes `.git`, `.mooncakes`, `.repos` og `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` og `*.dSYM`-symbolmapper for feilsøking
