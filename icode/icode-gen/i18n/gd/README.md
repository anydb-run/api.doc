# icode-gen

Inneal CLI airson ginidh còd stèidhichte airson `anydb/icode`, stèidhichte air sinteas oifigeil `moonbitlang/parser` gus feartan taobh a-muigh `#icode.*` a mhìneachadh agus còd sgrìobhaidh-is-fhàgail gun ath-bhualadh a ghineadh.

## Stàladh

```bash
moon install anydb/icode/icode-gen
```

Gu h-àbhaisteach, stàlaichidh e ann an `~/.moon/bin/icode-gen`.

## Cleachdadh bhon loidhne-àithne

A’ ruith ann am bun-fhiosrachadh a’ phròiseict no ann am fiosrachadh sònraichte:

```bash
# Sgan an dioraidh làithreach agus cruthaich no ùraich *.icode.mbt
icode-gen

# Sgan dìreach am pasgan no am faidhle a chaidh a shònrachadh
icode-gen src/model.mbt lib/

# Dèan dearbhadh a bheil na faidhlichean a chaidh a chruthachadh ùr-nodha (freagarrach airson CI; ma tha iad seann-fhasanta, tillidh e còd-èalaidh nach eil neoni)
icode-gen --check
```

## Suidheachadh is notaichean

Anns an raon-phacaid a tha a' cleachdadh `#icode.*`, cuir `moon.pkg` air dòigh (tha feartan inneil taobh a-muigh dà-ìre gu nàdarra gun rabhaidhean, chan eil feum air rabhaidhean co-dhèanadair sam bith a chumail air falbh):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Leughaidh `icode-gen` gu fèin-obrachail an `@别名` ann an `moon.pkg` bun-fhiosrachaidh a’ phasgain (an àbhaist `@icode`; ma thèid `"anydb/icode/lib"` a thoirt a-steach gu dìreach gun ainm-altachaidh, cleachdaidh e `@lib`).

Seòrsaichean is notaichean raoin a tha air an taic:

- `#icode._`: an dà chuid an sgrìobhadair agus an fàgair a ghineadh
- `#icode.encode` / `#icode.decode`: an loidsig sgrìobhaidh no fàgail a-mhàin a ghineadh (faodar an comharrachadh fa leth no còmhla)
- `#icode.default` (air structar no air fiolad deireannach): leigidh e le fioladan deireannach a tha a dhìth a lìonadh le `Default::default()` nuair a thathar a' fàgail dàta seann-stoidhle
- `#icode.default(expr)` (air fiolad): thèid fioladan a tha a dhìth a thòiseachadh le abairt àbhaisteach shònraichte
- `#icode.skip`: seachain sreathachadh agus dà-sreathachadh an fhiolaid seo

## Riaghailtean sganaidh dioraidh

Tha `icode-gen` dìreach a’ làimhseachadh còd-tùs àbhaisteach `.mbt` agus a’ seachnadh `*.icode.mbt`, `*_test.mbt` is `*_wbtest.mbt`. Nuair a bhios e a’ sganaidh, seachnaidh e gu fèin-obrachail na dioraidhean togail, eisimeileachd is falaichte a leanas, agus cha lean e ceanglaichean samhlachail gus mearachdan ceanglaichean bhallach a sheachnadh:

- Gach dioraidh a thòisicheas le `.` (leithid `.git`, `.mooncakes`, `.repos`, `.agents`)
- Na dioraidhean `_build`, `target`, `node_modules`, `doc`, `_tmpl` is `*.dSYM`
