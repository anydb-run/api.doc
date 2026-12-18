# demo/db

Pirtûkxaneya adaptasyona keşfkirina bingehdanan û keşan li ser armancên `native`, `wasm`, `wasm-gc`, ji bo rakirina kodê girêdanê yê dubare di navbera xizmetên herêmî yên xeta fermanê û xalên destpêkê yên fonksiyonên peravê de.

Ew çareserîyên girêdana hevalan û keşfkirinê ji bo PostgreSQL û Valkey di [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) de qeyd dike, da ku pakêta karûbarê sereke bêyî tu girêdayîbûna xerîkarê bingehdaniyê bimîne.

## Bikaranîn û navgîn

Piştî anîna di `moon.pkg` ya pakêta xala destpêkê ya host de, tenê carekê di qonaxa destpêkirina xizmetê de qeyd bike:

```moonbit
// Di destpêkirina xizmetê de hookên keşfkirina bingehdanan û keşan qeyd bike
@demo_db.register()

// Hûn dikarin rasterast rêça girêdanê jî bi derbasîkirinê (piştgiriya navnîşanên hevalên pirjimar ên bi koma veqetandî) keşfkirinê bimeşînin
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Peymanên nirxên vegerandina navgînê wiha ne:

- Dema têketin vala be an hemû hêman vala bin, `"skipped"` tê vegerandin

- Hemû heval bi rêzê tên şîrovekirin û `@pg.PeerClient::connect` (pêkanîna `SELECT version()`) an `@vk.PeerClient::connect` (pêkanîna `@vk.ping`) tên gazîkirin; dema hevalê yekem nebigihêje, bi xweber derbasî hevalên piştre dibe

- Serkeftina keşfkirinê `"ok: <nivîsa vegerandî ya xizmetkarê>"` vedigere, têkbûn jî `"err: <peyama çewtiyê>"` vedigere

Parametreyên din ên girêdanê (wek TLS, sînorê demê û nasandîn) ji şîrovekarên URI yên [pg](https://atomgit.com/anydb/api/tree/main/pg) û [vk](https://atomgit.com/anydb/api/tree/main/vk) tên dubare bikaranîn.
