# icode-gen

Statiskt kodegenereringsværktøj til kommandolinjen for `anydb/icode`, der baseret på `moonbitlang/parser`s officielle grammatik analyserer `#icode.*`-eksternattributter og genererer kodnings- og afkodningskode uden refleksion.

## Installation

```bash
moon install anydb/icode/icode-gen
```

Installeres standard i `~/.moon/bin/icode-gen`.

## Kommandolinjebrug

Kør i projektets rodkatalog eller et angivet katalog:

```bash
# Gennemgå det aktuelle katalog og generer eller opdater *.icode.mbt
icode-gen

# Gennemgå kun et angivet paket eller en angiven fil
icode-gen src/model.mbt lib/

# Kontrollér, om de genererede filer er opdaterede (egnet til CI; returnerer en exitkode ulig nul, hvis de er forældede)
icode-gen --check
```

## Konfiguration og annoteringer

Indstil `moon.pkg` i pakken, der bruger `#icode.*` (tvåstadige eksterne værktøjsattributter giver naturligt nul advarsler, så der er ikke behov for at slukke nogen kompilervarslinger):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` læser automatisk `@alias` fra `moon.pkg` i pakkekataloget (standard er `@icode`; hvis `"anydb/icode/lib"` importeres direkte uden alias bruges `@lib`).

Understøttede type- og feltannoteringer:

- `#icode._`: Generer både koder og dekoder
- `#icode.encode` / `#icode.decode`: Generer kun kodningslogik eller kun afkodningslogik (kan angives hver for sig eller kombineret)
- `#icode.default` (angivet på en struktur eller et felt i slutningen): Tillader, at manglende felter i slutningen udfyldes med `Default::default()` ved afkodning af ældre data
- `#icode.default(expr)` (angivet på et felt): Initiering af manglende felter med et brugerdefineret standardudtryk
- `#icode.skip`: Spring over serialisering og deserialisering af feltet

## Regler for kataloggennemgang

`icode-gen` behandler kun almindelige `.mbt`-kildetekstfiler og springer over `*.icode.mbt`, `*_test.mbt` og `*_wbtest.mbt`. Under gennemgangen springes automatisk over følgende build-, afhængigheds- og skjulte kataloger, og symboliske links følges ikke for at undgå fejl ved hængende links:

- Alle kataloger, der starter med `.` (f.eks. `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` samt `*.dSYM`-fejlfindingsymkataloger
