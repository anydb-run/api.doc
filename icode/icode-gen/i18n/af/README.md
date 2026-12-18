# icode-gen

Die statiese kodegenereringskommandoregelhulpmiddel van `anydb/icode`, wat die amptelike sintaksis van `moonbitlang/parser` gebruik om `#icode.*`-eksterne eienskappe te ontleed en kodeer- en ontkodeerkode sonder refleksie te genereer.

## Installasie

```bash
moon install anydb/icode/icode-gen
```

Standaard word dit na `~/.moon/bin/icode-gen` geïnstalleer.

## Gebruik in die kommandoreël

Voer dit in die projek se wortelkatalogus of ’n gespesifiseerde katalogus uit:

```bash
# Skandeer die huidige katalogus en genereer of werk *.icode.mbt by
icode-gen

# Skandeer slegs ’n gespesifiseerde pakket of lêer
icode-gen src/model.mbt lib/

# Kontroleer of die gegenereerde lêers op datum is (geskik vir CI; gee ’n nie-nul-afsluitingskode terug indien dit verouderd is)
icode-gen --check
```

## Konfigurasie en annotasies

Konfigureer `moon.pkg` in die pakketgids wat `#icode.*` gebruik (tweefasige eksterne-hulpmiddelseienskappe lewer vanself geen waarskuwings nie; geen kompilatorwaarskuwings hoef verswyg te word nie):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` lees outomaties die `@alias` in die pakketkatalogus se `moon.pkg` (standaard `@icode`; indien `"anydb/icode/lib"` direk geïmporteer word sonder ’n alias, word `@lib` gebruik).

Ondersteunde tipe- en veldannotasies:

- `#icode._`: Genereer sowel die kodeerder as die ontkoder
- `#icode.encode` / `#icode.decode`: Genereer slegs kodeer- of slegs ontkodeerlogika (kan afsonderlik of gekombineer aangedui word)
- `#icode.default` (aangedui by 'n struktuur of 'n eindveld): laat die ontleding van ou data toe om ontbrekende eindvelde met `Default::default()` te vul
- `#icode.default(expr)` (aangedui by 'n veld): ontbrekende velde word met 'n pasgemaakte standaarduitdrukking geïnisialiseer
- `#icode.skip`: slaan die serialisering en deserialisering van hierdie veld oor

## Katalogusskanderingsreëls

`icode-gen` verwerk slegs gewone `.mbt`-bronlêers en slaan `*.icode.mbt`, `*_test.mbt` en `*_wbtest.mbt` oor. Tydens skandering slaan dit outomaties die volgende bou-, afhanklikheids- en versteekte katalogusse oor, en volg dit nie simboliese skakels nie om foute weens losstaande skakels te voorkom:

- Alle katalogusse wat met `.` begin (soos `.git`, `.mooncakes`, `.repos` en `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` en die `*.dSYM`-ontfoutingsimboolkatalogusse
