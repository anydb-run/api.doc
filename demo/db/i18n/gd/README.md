# demo/db

Leabhar-lorgaidh stòr-dàta is tasgadan thar nan amasan `native`, `wasm` agus `wasm-gc`, airson an còd ceangail dùbailte eadar seirbheisean ionadail an loidhne-àithne agus puingean-inntrigidh gnìomhan iomaill a thoirt air falbh.

Clàraichidh e co-dhùnadh ceangail is lorgadh cho-ionannan PostgreSQL agus Valkey aig [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), gus am bi am pasgan gnìomhachais prìomhach gun eisimeileachd air teachdaiche stòr-dàta sam bith.

## Cleachdadh is eadar-aghaidh

An dèidh a thoirt a-steach ann am `moon.pkg` a' phasgain inntrigidh a' chomainn-òsta, chan eil agad ach a chlàradh aon uair rè tòiseachadh na seirbheis:

```moonbit
// Clàraich crùbagan lorgaidh stòr-dàta is tasgadan rè tòiseachadh na seirbheis
@demo_db.register()

// Faodar sreath-cheangail a thoirt seachad gu dìreach cuideachd (a' gabhail ri seòlaidhean ioma-nòd cho-ionann air a sgaradh le cromagan) airson an lorgadh a dhèanamh
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Seo cumhaichean a' phuirt-dhilleadh aig an eadar-aghaidh:

- Ma tha an t-ionadachd falamh no làn fhalamhachd, thill `"skipped"`

- Mìnicheadh a h-uile nòd cho-ionann san òrdugh is gairm `@pg.PeerClient::connect` (a' ruith `SELECT version()`) no `@vk.PeerClient::connect` (a' ruith `@vk.ping`); nuair nach eil an ciad nòd ruigsinneach, ghluais e gu fèin-ghluasadach chun a' nòd a leanas

- Air soirbh, thill `"ok: <teacsa a thill an frithealaiche>"`; air dhol ceàrr, thill `"err: <meseann mearachd>"`

Tha barrachd pharamadairean ceangail (leithid TLS, crìoch-ùine is dearbhadh) air an ath-chleachdadh bho mhìneachadairean URI [pg](https://atomgit.com/anydb/api/tree/main/pg) is [vk](https://atomgit.com/anydb/api/tree/main/vk).
