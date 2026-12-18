# demo/db

Knjižnica za prilagajanje zaznavanja podatkovnih baz in predpomnilnikov med cilji `native`, `wasm` in `wasm-gc`, namenjena odpravi podvojenega kode za povezovanje med lokalnimi CLI storitvami in vhodnimi točkami robnih funkcij.

Registrira implementacije vzpostavljanja povezav vrstnikov ter zaznavanja za PostgreSQL in Valkey v [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), da osrednji poslovni paket ostane brez odvisnosti od odjemalcev podatkovnih baz.

## Uporaba in vmesnik

Po uvozu v `moon.pkg` gostiteljskega vhodnega paketa ga je treba enkrat registrirati med zagonom storitve:

```moonbit
// Med inicializacijo storitve registrirajte kljuke za zaznavanje podatkovne baze in predpomnilnika
@demo_db.register()

// Za zaznavanje lahko neposredno posredujete tudi niz povezave (podpira naslove več vrstnikov, ločenih z vejico)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Vračalne vrednosti vmesnika so določene takole:

- Če je vhod prazen ali vsebuje samo prazne elemente, se vrne `"skipped"`

- Vsi vrstniki se analizirajo zaporedoma, nato se pokliče `@pg.PeerClient::connect` (izvede se `SELECT version()`) ali `@vk.PeerClient::connect` (izvede se `@vk.ping`). Če prvi vrstnik ni dosegljiv, se samodejno preide na naslednjega

- V primeru uspešnega zaznavanja se vrne `"ok: <besedilo, ki ga je vrnil strežnik>"`, v primeru neuspeha pa `"err: <sporočilo o napaki>"`

Dodatni parametri povezave (kot so TLS, časovne omejitve in preverjanje pristnostov) se ponovno uporabljajo iz razčlenjevalnikov URI knjižnic [pg](https://atomgit.com/anydb/api/tree/main/pg) in [vk](https://atomgit.com/anydb/api/tree/main/vk).
