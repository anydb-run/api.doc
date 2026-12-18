# demo/db

Llyfrgell addasu canfod cadwyni data a chach ar draws y nodau `native`, `wasm` a `wasm-gc`, a ddefnyddir i ddileu cod cysylltu ailadroddol rhwng gwasanaethau lleol llinell orchymyn a phwyntiau mynediad ffwythiannau ymyl.

Mae'n cofrestru gweithrediadau cysylltu a chanfod cyfatebwyr PostgreSQL a Valkey yn [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), gan gadw pecyn busnes craidd rhydd o ddibyniaethau cleient cadwyni data.

## Defnydd a rhyngwyneb

Ar ôl ei fewnforio i `moon.pkg` pecyn mynediad y gwesteiwr, dim ond unwaith y mae angen ei gofrestru yn ystod cychwyn y gwasanaeth:

```moonbit
// Cofrestru croesau canfod cadwyni data a chach wrth gychwyn y gwasanaeth
@demo_db.register()

// Gellir hefyd basio llinell gysylltu yn uniongyrchol (yn cefnogi cyfeiriadau cyfatebwyr lluosog wedi'u gwahanu â chomyll) i weithredu'r canfod
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Dyma gonfensiynau gwerthoedd dychwelyd y rhyngwyneb:

- Os yw'r mewnbwn yn wag neu'n cynnwys eitemau gwag yn unig, mae'n dychwelyd `"skipped"`

- Dadansoddir pob cyfatebyr yn dilynol a galwir `@pg.PeerClient::connect` (gan weithredu `SELECT version()`) neu `@vk.PeerClient::connect` (gan weithredu `@vk.ping`); os nad yw'r cyntaf ar gael, mae'n symud yn awtomatig i'r cyfatebyr nesaf

- Os yw'r canfod yn llwyddiannus, mae'n dychwelyd `"ok: <testun a ddychwelwyd gan y gwasanaeth>"`; os yw'n methu, mae'n dychwelyd `"err: <neges camgymeriad>"`

Mae mwy o baramedrau cysylltu (fel TLS, amseroedd aros a dilysiad) yn aildefnyddio dadansoddwyr URI o [pg](https://atomgit.com/anydb/api/tree/main/pg) a [vk](https://atomgit.com/anydb/api/tree/main/vk).
