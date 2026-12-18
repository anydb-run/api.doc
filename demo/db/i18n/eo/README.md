# demo/db

Adapta biblioteko por detekti datumbazojn kaj bufermemorojn trans la celoj `native`, `wasm` kaj `wasm-gc`, uzata por forigi la ripetitan konektan kodon inter la lokaj servoj de la komandlinio kaj la enirpunktoj de randaj funkcioj.

Ĝi registras la realigojn de samrangaj konektaj kaj detektaj mekanismoj por PostgreSQL kaj Valkey en [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), tiel ke la kora komerca pakaĵo restu sen ajna dependeco de datumbaza kliento.

## Uzo kaj interfaco

Post enkonduko en la `moon.pkg` de la enira pakaĵo de la gastiganto, sufiĉas registri ĝin unufoje dum la startfazo de la servo:

```moonbit
// Registru la kromhakilojn por detekti datumbazon kaj bufermemoron dum la inicialigo de la servo
@demo_db.register()

// Oni ankaŭ povas rekte transdoni konektan ĉenon (subtenante plurajn samrangajn nodadresojn apartigitajn per komoj) por plenumi la detekton
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

La konvencioj por la revenvaloroj de la interfaco estas jenaj:

- Se la enigaĵo estas malplena aŭ enhavas nur blankajn elementojn, la rezulto estas `"skipped"`

- Ĝi sinsekve analizas ĉiujn samrangajn nodojn kaj vokas `@pg.PeerClient::connect` (plenumante `SELECT version()`) aŭ `@vk.PeerClient::connect` (plenumante `@vk.ping`); se la unua nodo ne estas atingebla, ĝi aŭtomate transiras al la sekvaj nodoj

- Kiam la detekto sukcesas, la rezulto estas `"ok: <la teksto revenigita de la servilo>"`; kiam ĝi malsukcesas, `"err: <erara mesaĝo>"`

Pli da konektaj parametroj (kiel TLS, tempolimoj kaj aŭtentigo) estas repruzataj el la URI-analiziloj de [pg](https://atomgit.com/anydb/api/tree/main/pg) kaj [vk](https://atomgit.com/anydb/api/tree/main/vk).
