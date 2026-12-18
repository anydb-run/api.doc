# icode-gen

`anydb/icode`-staattinen koodigenerointikomentorivityökalu, joka perustuu `moonbitlang/parser`-kirjaston viralliseen kielioppiin, analysoi `#icode.*`-ulkoiset attribuutit ja generoi nollareflektiivistä koodaus- ja dekoodauskoodia.

## Asennus

```bash
moon install anydb/icode/icode-gen
```

Asennetaan oletusarvoisesti kohteeseen `~/.moon/bin/icode-gen`.

## Komentorivin käyttö

Aja projektin juurihakemistossa tai määritetyssä hakemistossa:

```bash
# Skannaa nykyinen hakemisto ja luo tai päivitä *.icode.mbt-tiedostot
icode-gen

# Skannaa vain määritetty paketti tai tiedosto
icode-gen src/model.mbt lib/

# Tarkista, ovatko generoidut tiedostot ajantasalla (sopii CI:hen; vanhentuneet tiedostot palauttavat nollasta poikkeavan poistumiskoodin)
icode-gen --check
```

## Konfigurointi ja annotaatiot

`#icode.*`-attribuutteja käyttävän paketin hakemistoon määritetään `moon.pkg` (kaksiosainen ulkoinen työkaluattribuutti on luonnostaan varoitusvapaa, joten kääntäjän varoituksia ei tarvitse sulkea pois):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` lukee automaattisesti paketin hakemiston `moon.pkg`-tiedostosta `@alias`-määrityksen (oletusarvo `@icode`; jos `"anydb/icode/lib"` tuodaan suoraan ilman aliasta, käytetään `@lib`-aliasta).

Tuetut tyyppi- ja kenttäannotaatiot:

- `#icode._`: generoi sekä koodaajan että dekoodaajan
- `#icode.encode` / `#icode.decode`: generoi ainoastaan koodaus- tai ainoastaan dekoodauslogiikan (merkinnät voidaan käyttää erikseen tai yhdessä)
- `#icode.default` (merkintä sijoitetaan struktuuriin tai loppukenttään): sallii vanhojen tietojen dekoodauksessa puuttuvien loppukenttien täytön arvolla `Default::default()`
- `#icode.default(expr)` (merkintä sijoitetaan kenttään): puuttuvat kentät alustetaan mukautetulla oletuslausekkeella
- `#icode.skip`: ohittaa kyseisen kentän serialisoinnin ja deserialisoinnin

## Hakemistoskannauksen säännöt

`icode-gen` käsittelee vain tavallisia `.mbt`-lähdekooditiedostoja ja ohittaa `*.icode.mbt`, `*_test.mbt` sekä `*_wbtest.mbt`. Skannauksen aikana se ohittaa automaattisesti seuraavat rakennus-, riippuvuus- ja piilotetut hakemistot eikä seuraa symbolisia linkkejä, jotta roikkuvien linkkien aiheuttamia virheitä vältetään:

- Kaikki pisteellä alkavat hakemistot (esim. `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` sekä `*.dSYM`-vianmäärityssymbolihakemistot
