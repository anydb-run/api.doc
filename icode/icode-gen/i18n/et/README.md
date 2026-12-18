# icode-gen

`anydb/icode` staatiline koodigeneraatori käsureatööriist, mis kasutab `moonbitlang/parser` ametlikku süntaksianalüsaatorit, et parseerida `#icode.*` väliseid atribuute ja genereerida nullrefleksioonil põhinevat kodeerimis- ja dekodeerimiskoodi.

## Paigaldamine

```bash
moon install anydb/icode/icode-gen
```

Vaikimisi paigaldatakse asukohta `~/.moon/bin/icode-gen`.

## Käsurea kasutamine

Käivitage projekti juhkataloogis või määratud kataloogis:

```bash
# Skaneeri praeguse kataloogi ja genereeri või uuenda faile *.icode.mbt
icode-gen

# Skaneeri ainult määratud paketti või faile
icode-gen src/model.mbt lib/

# Kontrolli, kas genereeritud failid on ajakohased (sobib CI jaoks; aegumisel tagastatakse nullist erinev väljumiskood)
icode-gen --check
```

## Konfigureerimine ja annotatsioonid

`#icode.*` kasutava paketi kataloogis konfigureerige `moon.pkg` (kaheosalised välised tööriistaatribuudid on loomulikult hoiatustevabad, ei vaja ühegi kompilaatorihoiatuse blokeerimist):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` loeb automaatselt paketi kataloogi `moon.pkg`-failist `@alias` (vaikimisi `@icode`; kui importitakse otse `"anydb/icode/lib"` pseudonüüli ilma, kasutatakse `@lib`).

Toetatud tüüpide ja väljade annotatsioonid:

- `#icode._`: genereerib korraga nii kodeerija kui ka dekodeerija
- `#icode.encode` / `#icode.decode`: genereerib ainult kodeerimis- või ainult dekodeerimisloogika (märgiseid saab kasutada eraldi või koos)
- `#icode.default` (määratud struktuurile või viimasele väljale): lubab vanade andmete dekodeerimisel puuduvaid viimaseid välju täita `Default::default()` väärtusega
- `#icode.default(expr)` (määratud väljale): puuduv välj alustatakse kohandatud vaikeseisundi avaldisega
- `#icode.skip`: jätab selle välja serialiseerimise ja deserialiseerimise vahele

## Kataloogide skaneerimise reeglid

`icode-gen` töötleb ainult tavalisi `.mbt` lähtekoodifaile ning jätab vahele failid `*.icode.mbt`, `*_test.mbt` ja `*_wbtest.mbt`. Skaneerimisel jäetakse automaatselt vahele järgmised koostamis-, sõltuvus- ja varjatud kataloogid ega järgita sümbolilisi linke, et vältida rikutud linkidest põhjustatud vigu:

- Kõik punktilt algavad kataloogid (nt `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` ning `*.dSYM` silumissümboolide kataloogid
