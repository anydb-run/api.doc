# icode-gen

`anydb/icode`-ren kode estatiko sortzeko komando-lerroko tresna da; `moonbitlang/parser`-ren sintaxi ofizialaren oinarrian `#icode.*` kanpoko atributuak analizatu eta erreflexiorik gabeko kodetze-deskodetze kodea sortzen du.

## Instalazioa

```bash
moon install anydb/icode/icode-gen
```

Lehenetsiz, `~/.moon/bin/icode-gen` helbidera instalatzen da.

## Komando-lerroko erabilera

Proiektuaren errotako direktorioan edo zehaztutako direktorio batean exekutatu:

```bash
# Uneko direktorioa eskaneatu eta *.icode.mbt fitxategiak sortu edo eguneratu
icode-gen

# Zehaztutako paketea edo fitxategia soilik eskaneatu
icode-gen src/model.mbt lib/

# Egiaztatu sortutako fitxategiak eguneratuta dauden (CI-rako egokia; zaharkituta bada, zero ez den irteera-kode bat itzultzen du)
icode-gen --check
```

## Konfigurazioa eta anotazioak

`#icode.*` erabiltzen duen paketearen direktorioan `moon.pkg` konfiguratu behar da (bi zatikako kanpoko tresna-atributuek berez ez dute abisurik sortzen, beraz ez da konpilatzailearen alertarik ezabatu behar):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen`-ek automatikoki irakurten du pakete-direktorioko `moon.pkg` fitxategiko `@izenalternatiba` (lehenetsiz `@icode`; `"anydb/icode/lib"` zuzenean inportatzen bada eta izenalternatibarik ez badago, `@lib` erabiltzen da).

Eragindako moten eta atalen anotazioak:

- `#icode._`: kodetzailea eta deskodetzailea batera sortzen ditu
- `#icode.encode` / `#icode.decode`: kodetze- edo deskodetze-logika soilik sortzen du (banaka edo konbinatuta adieraz daitezke)
- `#icode.default` (egitura edo atal azkarian adierazia): datu zaharrak deskodetzen saiatzean, falta daiten atal azkarrak `Default::default()` bidez betetzeko aukera ematen du
- `#icode.default(expr)` (atal batean adierazia): falta daiten atalak lehenetsitako adierazpen pertsonalizatu batekin hasieratzen dira
- `#icode.skip`: atal horren serializazioa eta deserializazioa saltatzen dira

## Direktorioen eskaneatze-arauak

`icode-gen`-ek `.mbt` iturri-kode arruntak soilik prozesatzen ditu, eta `*.icode.mbt`, `*_test.mbt` eta `*_wbtest.mbt` fitxategiak saltatzen ditu. Eskaneatzean, eraikuntza-, mendekotasun- eta ezkutuko direktorio hauek automatikoki saltatzen dira, eta ez dira esteka sinbolikoak jarraitzen, esteka hausten eragindako akatsak saihesteko:

- `.`-rekin hasten diren direktorio guztiak (adibidez, `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` eta `*.dSYM` depurazio-sinboloen direktorioak
