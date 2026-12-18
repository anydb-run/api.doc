# icode-gen

Ang static code generation CLI tool ng `anydb/icode` na gumagamit ng opisyal na syntax ng `moonbitlang/parser` upang i-parse ang mga external attribute na `#icode.*` at bumuo ng zero-reflection na encoding at decoding code.

## Pag-install

```bash
moon install anydb/icode/icode-gen
```

Sa default, ini-install ito sa `~/.moon/bin/icode-gen`.

## Paggamit sa command line

I-execute sa root directory ng proyekto o sa tinukoy na directory:

```bash
# I-scan ang kasalukuyang directory at i-generate o i-update ang mga *.icode.mbt
icode-gen

# I-scan lamang ang tinukoy na package o file
icode-gen src/model.mbt lib/

# Suriin kung bago ang mga na-generate na file (angkop para sa CI; magbabalik ng non-zero exit code kung luma na)
icode-gen --check
```

## Konfigurasyon at mga annotation

I-configure ang `moon.pkg` sa package directory na gumagamit ng `#icode.*` (likas na zero-warnings ang two-stage na external tool attribute, kaya hindi na kailangang i-suppress ang anumang compiler warning):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Awtomatikong babasahin ng `icode-gen` ang `@alias` sa `moon.pkg` ng package directory (ang default ay `@icode`; kung direktang i-import ang `"anydb/icode/lib"` nang walang alias, gagamitin ang `@lib`).

Mga sinusuportahang type at field annotation:

- `#icode._`: Sabay na bubuo ng encoder at decoder
- `#icode.encode` / `#icode.decode`: Bubuo lamang ng encoding o decoding logic (maaaring i-annotate nang hiwalay o magkasama)
- `#icode.default` (ilagay sa struct o sa huling field): Pinapayagan ang pag-fill sa mga nawawalang trailing field gamit ang `Default::default()` kapag nagde-decode ng lumang data
- `#icode.default(expr)` (ilagay sa field): Gagamitin ang custom default expression para i-initialize ang nawawalang field
- `#icode.skip`: Laktawan ang serialization at deserialization ng field na ito

## Mga tuntunin sa pag-scan ng directory

Ang `icode-gen` ay pinoproseso lamang ang mga ordinaryong `.mbt` source file at nilalaktawan ang `*.icode.mbt`, `*_test.mbt`, at `*_wbtest.mbt`. Sa pag-scan, awtomatiko nitong nilalaktawan ang mga sumusunod na build, dependency, at hidden directory, at hindi sumusunod sa mga symbolic link para maiwasan ang error dahil sa mga dangling link:

- Lahat ng directory na nagsisimula sa `.` (tulad ng `.git`, `.mooncakes`, `.repos`, `.agents`)
- Ang mga debug symbol directory na `_build`, `target`, `node_modules`, `doc`, `_tmpl`, at `*.dSYM`
