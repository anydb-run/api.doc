# icode-gen

Kommandolinjeverktøy for statisk kodegenerering i `anydb/icode`, som bruker den offisielle syntaksanalyzeren fra `moonbitlang/parser` til å tolke `#icode.*`-eksterne attributter og generere kodings- og dekodingskode uten refleksjon.

## Installasjon

```bash
moon install anydb/icode/icode-gen
```

Verktøyet installeres som standard i `~/.moon/bin/icode-gen`.

## Kommandolinjebruk

Kjør i prosjektets rotkatalog eller i en angitt katalog:

```bash
# Skann den aktuelle katalogen og generer eller oppdater *.icode.mbt
icode-gen

# Skann bare den angitte pakken eller filen
icode-gen src/model.mbt lib/

# Kontroller om de genererte filene er oppdaterte (egnet for CI; returnerer ikke-null-avslutningskode hvis utdatert)
icode-gen --check
```

## Konfigurasjon og annotasjoner

Konfigurer `moon.pkg` i pakken der `#icode.*` brukes (to-dels eksterne verktøyattributter gir null advarsler av seg selv, ingen kompilatoradvarsler trenger å undertrykkes):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` leser automatisk `@alias` fra `moon.pkg` i pakkekatalogen (standard er `@icode`; hvis `"anydb/icode/lib"` importeres direkte uten alias brukes `@lib`).

Støttede annotasjoner for typer og felt:

- `#icode._`: Genererer både koder og avkoder
- `#icode.encode` / `#icode.decode`: Genererer kun kodings- eller kun dekodingslogikk (kan angis separat eller kombineres)
- `#icode.default` (angitt på en struktur eller et felt mot slutten): Tillater at manglende felt mot slutten fylles med `Default::default()` ved dekoding av eldre data
- `#icode.default(expr)` (angitt på et felt): Manglende felt initialiseres med et tilpasset standarduttrykk
- `#icode.skip`: Hopper over serialisering og deserialisering av dette feltet

## Regler for katalogskanning

`icode-gen` behandler bare vanlige `.mbt`-kildefiler og hopper over `*.icode.mbt`, `*_test.mbt` og `*_wbtest.mbt`. Under skanningen hopper den automatisk over følgende bygg-, avhengighets- og skjulte kataloger, og følger ikke symboliske lenker for å unngå feil ved løse lenker:

- Alle kataloger som begynner med `.` (for eksempel `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` samt `*.dSYM`-kataloger for feilsøkingsymboler
