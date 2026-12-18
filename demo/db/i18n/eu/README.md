# demo/db

`native`, `wasm` eta `wasm-gc` helburuetarako datu-base eta cache detektzio egokitzapen liburutegia, komando-lerroko zerbitzu tokikoak eta ertzeko funtzioen sarrerak arteko konexio-kode bikoitza ezabatzeko.

PostgreSQL eta Valkeyren pareko nodoetako konexio eta detekzio inplementazioak [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) direktorion erregistratzen ditu, negozioaren pakete nuklearra datu-baseko bezero-mendekotasunik gabe mantentzeko.

## Erabilera eta interfazea

Ostalariaren sarrera-paketearen `moon.pkg` inportatu ondoren, behin baino ez da erregistratu behar zerbitzua abiarazteko fasean:

```moonbit
// Erregistratu datu-base eta cache detekzio-atalaseak zerbitzua hasi denean
@demo_db.register()

// Edo zuzenean eman konexio-katea (komaz bereizitako pareko nodo anitzeko helbideak onartzen ditu) detekzioa egiteko
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Interfazearen itzulketen konbentzioak honako hauek dira:

- Sarrera hutsa edo elementu guztiak hutsunez osatuta badira, `"skipped"` itzultzen du

- Pareko nodo guztiak banan-banan analizatzen ditu eta `@pg.PeerClient::connect` deitzen du (`SELECT version()` exekutatuz) edo `@vk.PeerClient::connect` (`@vk.ping` exekutatuz); lehenengo nodoa ezin daitekeela helarazi, automatikoki hurrengo nodora aldatzen da

- Detekzioa arrakastatsua bada `"ok: <zerbitzariak itzulitako testua>"` itzultzen du, huts egiten badu, berriz, `"err: <errore-mezua>"` itzultzen du

Beste konexio-parametro batzuk (TLS, denbora-muga eta autentifikazioa, besteak beste) [pg](https://atomgit.com/anydb/api/tree/main/pg) eta [vk](https://atomgit.com/anydb/api/tree/main/vk) liburutegien URI analisatzaileetatik berrerabiltzen dira.
