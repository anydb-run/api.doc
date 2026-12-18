# demo/db

Leabharlann chomhoiriúnachta chun bunachair sonraí agus buafair a bhrath thar spriocanna `native`, `wasm` agus `wasm-gc`, chun an cód ceangail atá ar a laghad idir seirbhísí áitiúla na líne toirmeasca agus pointí iontrála feidhmeanna imeallacha a bhaint.

Cláraíonn sé cur i bhfeidhm na gceangal agus na mbrathadh comhpháirteach do PostgreSQL agus Valkey in [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), rud a choinníonn an bpacáiste príomhghnó saor ó shpleáchas ar chliaint bunachar sonraí.

## Úsáid agus comhéadan

Tar éis é a thabhairt isteach i `moon.pkg` an phacáiste iontrála óstach, ní gá ach é a chlárú uair amháin le linn tosú na seirbhíse:

```moonbit
// Cláraigh crochtaí brathaidh bunachair sonraí agus buafair le linn tionscnaimh na seirbhíse
@demo_db.register()

// Is féidir an teaghrán ceangail a chur isteach go díreach freisin (tacaítear le hionaid iolracha comhpháirteacha arna scoilt le cuibhreanna) chun an brathadh a dhéanamh
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Seo a leanas coinbhinsiúin luachna arbhair an chomhéadain:

- Nuair atá an t-ionchur folamh nó nuair atá gach mír ina spás bán, filleadh `"skipped"`

- Déantar gach comhpháirtí a pharsáil i gceannas agus `@pg.PeerClient::connect` (ag rith `SELECT version()`) nó `@vk.PeerClient::connect` (ag rith `@vk.ping`) a ghlaol; mura bhfuil an chéad chomhpháirtí inrochtana, déantar athrú uathoibríoch chuig na comhpháirtithe ina ndiaidh

- Má éiríonn leis an mbrathadh, filleadh `"ok: <téacs a thug an freastalaí ar ais>"`; mura n-éiríonn leis, filleadh `"err: <teachtaireacht earráide>"`

Úsáidtear paraiméadair ceangail eile (TLS, teorainn ama agus fíordheimhniú, mar shampla) ó pharsálaithe URI [pg](https://atomgit.com/anydb/api/tree/main/pg) agus [vk](https://atomgit.com/anydb/api/tree/main/vk).
