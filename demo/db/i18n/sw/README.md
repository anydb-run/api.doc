# demo/db

Kitengo cha uendeshaji wa kugundua hali ya hifadhidata na kichujio katika malengo ya `native`, `wasm` na `wasm-gc`, kinachotumiwa kuondoa msimbo marudio wa uunganishaji kati ya huduma za ndani za mstari wa amri na sehemu za kuingilia za vitendaji vya ukingoni.

Kitunga uundaji wa uunganishaji na uchunguzi wa pande sambamba za PostgreSQL na Valkey kwenye [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), ili kifurushi kikuu cha biashara kibaki bila utegemezi wowote wa wateja wa hifadhidata.

## Matumizi na Kiolesura

Baada ya kuingizwa katika `moon.pkg` ya kifurushi cha kuingilia cha mwenyeji, ni kutosha kukitunga mara moja wakati wa kuanzisha huduma:

```moonbit
// Tunga vinyunyizi vya kugundua hali ya hifadhidata na kichujio wakati wa uanzishaji wa huduma
@demo_db.register()

// Unaweza pia kuingiza moja kwa moja mfuatano wa uunganishaji (unaosaidia anwani nyingi za nodi sambamba zilizotenganishwa kwa koma) ili kufanya uchunguzi
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Maadili yanayorudishwa na kiolesura yanafuata kanuni hizi:

- Ukiingizo ni upuuzi au kila kipengele ni nafasi tupu, kurudishwa ni `"skipped"`

- Analiza nodi zote sambamba kwa mpangilio na kuita `@pg.PeerClient::connect` (hutekeleza `SELECT version()`) au `@vk.PeerClient::connect` (hutekeleza `@vk.ping`); ikiwa nodi ya kwanza haiwezi kufikiwa, inahama moja kwa moja hadi nodi inayofuata

- Uchunguzi ukiwa na mafanikio, kurudishwa ni `"ok: <maudhui yaliyorudishwa na seva>"`; ukiwa umeshindwa, kurudishwa ni `"err: <ujumbe wa hitilafu>"`

Parameta nyingine za uunganishaji (kama TLS, muda wa kusubiri na uthibitishaji) hutumia vilevile vichanganuzi vya URI vya [pg](https://atomgit.com/anydb/api/tree/main/pg) na [vk](https://atomgit.com/anydb/api/tree/main/vk).
