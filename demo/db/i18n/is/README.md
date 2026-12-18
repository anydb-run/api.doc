# demo/db

Gagnagrunns- og geymslusköpunarfærslubók yfir `native`, `wasm` og `wasm-gc` markmið, sem fjarlægir endurtekna tengikóðu á milli staðbundinna skipanalínuþjónusta og innganga jaðarfalla.

Hún skráir jafningjakenndar tengingar og köpunarfærslur fyrir PostgreSQL og Valkey í [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), svo að meginviðskiptapakkinn haldist án gagnagrunnsforrita.

## Notkun og viðmót

Eftir að hafa innleitt pakkann í `moon.pkg` í aðalinnleiðslupakkanum skrástu hann einu sinni við ræsingu þjónustunnar:

```moonbit
// Skráðu gagnagrunns- og geymslusköpunargrípur við upphaf þjónustunnar
@demo_db.register()

// Einnig er hægt að senda tengingarstreng beint (fleirir jafningjastöðvar aðskildir með kommu eru studdir) til að framkvæma könun
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Samkomulag um afturköllunargildi viðmótsins er eftirfarandi:

- Ef inntakið er autt eða inniheldur aðeins autt atriði er `"skipped"` skilað

- Allir jafningjastöðvar eru greindir í röð og `@pg.PeerClient::connect` (sem framkvæmir `SELECT version()`) eða `@vk.PeerClient::connect` (sem framkvæmir `@vk.ping`) kallast; ef fyrsta staðurinn er ónægjanlegur er sjálfkrafa farið yfir á næsta

- Ef könunin tekst er `"ok: <text sem þjónninn skilar>"` skilað, en við mistök er `"err: <villuboð>"` skilað

Fleiri tengingareiginleikar (eins og TLS, biðtími og auðkenning) eru endurnýtaðir úr URI-greinarum [pg](https://atomgit.com/anydb/api/tree/main/pg) og [vk](https://atomgit.com/anydb/api/tree/main/vk).
