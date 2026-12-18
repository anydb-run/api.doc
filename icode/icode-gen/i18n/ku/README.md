# icode-gen

`anydb/icode` amûra rêza fermanan a hilberîna statîk a kodê ye; li ser bingeha rêzika fermî ya `moonbitlang/parser` şîroveyê dike, taybetmendiyên derveyî yên `#icode.*` analîz dike û kodê kodkirin û kodvekirinê yê bê-refleks çêdike.

## Danûstandin

```bash
moon install anydb/icode/icode-gen
```

Bi awayê standard, li `~/.moon/bin/icode-gen` tê danûstandin.

## Bikaranîna rêza fermanan

Di koka projeyê an jî di peldanka diyarkirî de pêk bînin:

```bash
# Peldanka heyî bipijînin û *.icode.mbt çêkin an nûve bikin
icode-gen

# Tenê pakêt an pelên diyarkirî bipijînin
icode-gen src/model.mbt lib/

# Kontrol bikin ka pelên hilberandî herî nû ne an na (ji bo CI guncaw e; heke kevn bin, koda derketinê ya ne-sifir vedigerîne)
icode-gen --check
```

## Konfîgurasyon û anotasyon

Di peldanka pakêtê ya ku tê de `#icode.*` tê bikaranîn de `moon.pkg` saz bikin (taybetmendiyên amûrên derveyî yên du-qonaxî bi xwezayî bê-hişyarî ne, ji ber vê yekê hewce nake tu hişyariya kompîляторê were astengkirin):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` bi awayê xweber `@navê din` (navê standard `@icode` e; heke rasterast `"anydb/icode/lib"` were importkirin û navê din tune be, `@lib` tê bikaranîn) di `moon.pkg` ya peldanka pakêtê de dixwîne.

Anotasyonên cure û qadan ên piştgirîkirî:

- `#icode._`: hem kodê kodker û hem jî kodê kodveker çêdike
- `#icode.encode` / `#icode.decode`: tenê mantiqa kodkirinê an tenê mantiqa kodvekirinê çêdike (dikare bi awayekî serbixwe an bi hev re were nîşankirin)
- `#icode.default` (li ser strukturê an qada dawî tê nîşankirin): dema daneyên kevn têne kodvekirin, destûr dide ku qadên dawî yên kêm bi `Default::default()` werin dagirtin
- `#icode.default(expr)` (li ser qadê tê nîşankirin): qadên kêm bi îfadeya standard a kesane têne destpêkirin
- `#icode.skip`: rêzkirin û berevajî-rêzkirina vê qadê derbas dike

## Rêzikên pîvandina peldankê

`icode-gen` tenê çavkaniyên `.mbt` yên asayî dike, û `*.icode.mbt`, `*_test.mbt` û `*_wbtest.mbt` derbas dike. Dema pîvandinê, peldankên jêrîn yên avakirinê, girêdayîbûn û veşartî bi awayê xweber derbas dike û girêdanên sembolîk bişopîne nake, da ku ji xeletiyên girêdanên vala dûr bikeve:

- Her peldanka ku bi `.` dest pê dike (wek `.git`, `.mooncakes`, `.repos`, `.agents`)
- Peldankên `_build`, `target`, `node_modules`, `doc`, `_tmpl` û sembolên debugê yên `*.dSYM`
