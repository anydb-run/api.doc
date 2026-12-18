# icode-gen

`anydb/icode` er stýringalínutól fyrir statíska kóðagerð sem notar opinbera málfræðigreiningu `moonbitlang/parser` til að greina ytri eiginleika `#icode.*` og búa til kóðun- og afkóðunarkóða án endurspeglunar.

## Uppsetning

```bash
moon install anydb/icode/icode-gen
```

Settur upp sem standard í `~/.moon/bin/icode-gen`.

## Notkun á skipanalínu

Keyrið í rót verkefnisins eða tiltekinni möppu:

```bash
# Skanna núverandi möppu og búa til eða uppfæra *.icode.mbt
icode-gen

# Skanna aðeins tiltekið pakka eða skrár
icode-gen src/model.mbt lib/

# Athuga hvort úttaksskrárnar séu nýjastar (hentugt fyrir CI; skilar ekki-núll-útgangskóða ef þær eru úreltar)
icode-gen --check
```

## Stillingar og athugasemdir

Í möppu þess pakka þar sem `#icode.*` er notað skal stilla `moon.pkg` (tvíþættir ytri verkfærueiginleikar gefa eðlilega engar ávaranir, ekki þörf á að loka fyrir neinum þýðisávaranum):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` les sjálfkrafa `@alias` úr `moon.pkg` í möppu pakkans (sem standard er `@icode`; ef `"anydb/icode/lib"` er innflutt beint án alias er `@lib` notað).

Studdar gerðar- og reitathugasemdir:

- `#icode._`: Býr bæði til kóðara og afkóðara
- `#icode.encode` / `#icode.decode`: Býr aðeins til kóðunarlogík eða afkóðunarlogík (má merka sérstaklega eða saman)
- `#icode.default` (merkt á skipulagi eða síðasta sviði): Leyfir að fylla skortandi síðustu svið með `Default::default()` þegar gömlu gögnin eru afkóðuð
- `#icode.default(expr)` (merkt á sviði): Skortandi svið eru upphafstillt með sérsniðinni sjálfgefnum setningu
- `#icode.skip`: Sleppir raðun og afraðun þessa sviðs

## Reglur fyrir möppuskönnun

`icode-gen` meðhöndlar aðeins venjulegar `.mbt`-frumkóðaskrár og sleppir `*.icode.mbt`, `*_test.mbt` og `*_wbtest.mbt`. Við skönnun eru eftirfarandi smíðun-, háðs- og faldir möppur sleppt sjálfkrafa, og tákntengingar eru ekki fylgdar til að forðast villur vegna lausra tenginga:

- Allar möppur sem byrja á `.` (s.s. `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` og `*.dSYM` villuleitnismerkjamöppur
