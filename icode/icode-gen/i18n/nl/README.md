# icode-gen

De statische codegeneratie-commandoregeltool van `anydb/icode` analyseert externe `#icode.*`-attributen op basis van de officiële grammatica van `moonbitlang/parser` en genereert coderings- en decoderingscode zonder reflectie.

## Installatie

```bash
moon install anydb/icode/icode-gen
```

Standaard wordt de tool geïnstalleerd in `~/.moon/bin/icode-gen`.

## Gebruik via de commandline

Voer uit in de hoofdmap van het project of in een opgegeven map:

```bash
# Scan de huidige map en genereer of werk *.icode.mbt bij
icode-gen

# Scan alleen een opgegeven pakket of bestand
icode-gen src/model.mbt lib/

# Controleer of de gegenereerde bestanden up-to-date zijn (geschikt voor CI; bij verouderde bestanden wordt een niet-nul exitcode geretourneerd)
icode-gen --check
```

## Configuratie en annotaties

Configureer `moon.pkg` in de pakketmap waar `#icode.*` wordt gebruikt (de tweefasige externe toolattributen genereren van nature geen waarschuwingen, dus er hoeven geen compilerwaarschuwingen onderdrukt te worden):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` leest automatisch de `@alias` (standaard `@icode`; als `"anydb/icode/lib"` rechtstreeks wordt geïmporteerd zonder alias, wordt `@lib` gebruikt) uit de `moon.pkg` in de pakketmap.

Ondersteunde annotaties voor typen en velden:

- `#icode._`: genereert zowel een encoder als een decoder
- `#icode.encode` / `#icode.decode`: genereert alleen coderingslogica of alleen decoderingslogica (kunnen afzonderlijk of gecombineerd worden aangegeven)
- `#icode.default` (aangegeven bij een structuur of een veld aan het einde): maakt het mogelijk om ontbrekende velden aan het einde op te vullen met `Default::default()` bij het decoderen van oude gegevens
- `#icode.default(expr)` (aangegeven bij een veld): ontbrekende velden worden geïnitialiseerd met een aangepaste standaardexpressie
- `#icode.skip`: slaat de serialisatie en deserialisatie van dit veld over

## Regels voor het scannen van mappen

`icode-gen` verwerkt alleen gewone `.mbt`-bronbestanden en slaat `*.icode.mbt`, `*_test.mbt` en `*_wbtest.mbt` over. Tijdens het scannen worden de volgende build-, afhankelijkheids- en verborgen mappen automatisch overgeslagen, en symbolische links worden niet gevolgd om fouten door losstaande links te voorkomen:

- alle mappen die met een `.` beginnen (zoals `.git`, `.mooncakes`, `.repos`, `.agents`)
- de mappen `_build`, `target`, `node_modules`, `doc`, `_tmpl` en de `*.dSYM`-mappen voor debugsymbolen
