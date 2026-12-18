# demo/db

Librari përshtatëse e zbulimit të bazave të të dhënave dhe të keshës për objektivat `native`, `wasm` dhe `wasm-gc`, e krijuar për të eliminuar kodin e përsëritur të lidhjes midis shërbimeve lokale të komandës dhe pikave hyrëse të funksioneve skajore.

Ajo regjistron realizimet e lidhjes dhe zbulimit të node-ve të barabarta për PostgreSQL dhe Valkey në [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), duke e mbajtur paketën kryesore të biznesit pa asnjë varësi nga klientët e bazave të të dhënave.

## Përdorimi dhe ndërfaqet

Pas importimit në `moon.pkg` të paketës hyrëse pritëse, mjafton të regjistrohet një herë gjatë fazës së nisjes së shërbimit:

```moonbit
// Regjistroj krokët për zbulimin e bazës së të dhënave dhe të keshës gjatë inicializimit të shërbimit
@demo_db.register()

// Mund të jepet drejtpërdrejt edhe një varg lidhjeje (mbështet adresa të shumta të node-ve të barabarta të ndara me presje) për të kryer zbulimin
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Vlerat e kthyera nga ndërfaqja përcaktohen si më poshtë:

- Kur hyrja është bosh ose përmban vetëm elemente me hapësira, kthehet `"skipped"`

- Trajtohen me radhë të gjitha node-ve të barabarta dhe thirret `@pg.PeerClient::connect` (duke ekzekutuar `SELECT version()`) ose `@vk.PeerClient::connect` (duke ekzekutuar `@vk.ping`); nëse node-i i parë nuk arrihet, kalohet automatikisht te node pasues

- Në rast zbulimi të suksesshëm kthehet `"ok: <teksti i kthyer nga serveri>"`, ndërsa në dështim kthehet `"err: <mesazhi i gabimit>"`

Parametrat e tjerë të lidhjes (si TLS, koha e pritjes dhe autentifikimi) ripërdorin analizuesit e URI-ve të [pg](https://atomgit.com/anydb/api/tree/main/pg) dhe [vk](https://atomgit.com/anydb/api/tree/main/vk).
